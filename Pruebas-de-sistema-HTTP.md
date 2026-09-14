# Pruebas de sistema (HTTP)

**Clases:** [`RegistryControllerIT.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) y [`RegistryControllerPersistenceFailureIT.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerPersistenceFailureIT.java)
**Código probado:** [`RegistryController`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java), [`RegistryExceptionHandler`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryExceptionHandler.java), [`PersonDTO`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/rq/PersonDTO.java)

## Cómo está montada

`@SpringBootTest(webEnvironment = RANDOM_PORT)` arranca la aplicación **completa** (controlador, handler, `RegistryConfig`, repositorio JDBC, H2) en un puerto libre y `TestRestTemplate` le hace peticiones reales. La prueba no importa `Registry` ni `Person`: solo sabe que existe `POST /register` y qué debe responder. Es caja negra.

Dos detalles de diseño:

- **No define beans propios.** Si redefiniera `Registry` o el puerto, estaría probando su propio cableado y no el de producción.
- **Base de datos propia** (`registry.jdbc-url=jdbc:h2:mem:regdb_ctrl_it`), por la misma razón que en [H2](Pruebas-de-integracion-H2): no compartir estado entre clases.

## Mapa de códigos HTTP que expone la Registraduría

| Código | Cuándo | Cuerpo |
|---|---|---|
| `200 OK` | la petición se procesó; el resultado va en el cuerpo | `VALID`, `DUPLICATED`, `UNDERAGE`, `INVALID_AGE`, `DEAD`, `INVALID` |
| `400 Bad Request` | el JSON no se puede interpretar | `MALFORMED_JSON` (sintaxis rota, tipo incorrecto) / `INVALID_INPUT` (género fuera del enum) |
| `422 Unprocessable Entity` | el JSON se entiende pero le faltan campos obligatorios | `VALIDATION_ERROR: <campos>` |
| `415 Unsupported Media Type` | el cuerpo no es `application/json` | — |
| `503 Service Unavailable` | la base de datos falló | `PERSISTENCE_ERROR` |

Los resultados de negocio van con **200** y no con 4xx porque ese es el contrato que espera el consumidor (`certificados`): un `DUPLICATED` es una respuesta válida de la Registraduría, no un error del cliente. Cambiarlo a `409 Conflict` sería un cambio de contrato y lo detectaría Pact (ver [Contract testing](Contract-testing-Pact)).

## Escenarios

### 200: los seis resultados de negocio

| Prueba | JSON | Respuesta |
|---|---|---|
| `shouldRegisterValidPerson` | `{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}` | `200 VALID` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | id=101 dos veces | `200 VALID`, luego `200 DUPLICATED` |
| `shouldReturnUnderageWhenPersonIsMinor` | `age: 17` | `200 UNDERAGE` |
| `shouldReturnDeadWhenPersonIsNotAlive` | `alive: false` | `200 DEAD` |
| `shouldReturnInvalidAgeWhenAgeIsNegative` | `age: -1` | `200 INVALID_AGE` |
| `shouldReturnInvalidAgeWhenAgeExceedsMaximum` | `age: 121` | `200 INVALID_AGE` |
| `shouldReturnInvalidWhenIdIsNotPositive` | `id: 0` | `200 INVALID` |
| `shouldRespondWithPlainText` | válido | `Content-Type: text/plain` |

### 4xx: pruebas negativas

| Prueba | JSON | Respuesta |
|---|---|---|
| `shouldReturnBadRequestWhenGenderIsNotValid` | `"gender":"X"` | `400 INVALID_INPUT` |
| `shouldReturnBadRequestWhenJsonIsMalformed` | `{"name":"Ana","id":108,"age":30,` | `400 MALFORMED_JSON` |
| `shouldReturnBadRequestWhenAgeHasWrongType` | `"age":"treinta"` | `400 MALFORMED_JSON` |
| `shouldReturnUnprocessableWhenGenderIsMissing` | sin `gender` | `422 VALIDATION_ERROR: gender` |
| `shouldReturnUnprocessableWhenNameIsBlank` | `"name":"   "` | `422 VALIDATION_ERROR: name` |
| `shouldListAllInvalidFieldsWhenSeveralAreMissing` | sin `name` ni `gender` | `422 VALIDATION_ERROR: gender, name` |
| `shouldReturnUnsupportedMediaTypeWhenBodyIsNotJson` | `Content-Type: text/plain` | `415` |

### 503: fallo de infraestructura de punta a punta

`RegistryControllerPersistenceFailureIT` levanta la aplicación completa pero reemplaza el puerto con `@MockBean` para que `existsById` lance `SQLException`. Es la única forma de recorrer por HTTP el camino `SQLException → RegistryPersistenceException → 503 PERSISTENCE_ERROR`. Va en una clase aparte porque `@MockBean` cambia el contexto de Spring.

## Reto: `@Valid` en `PersonDTO`

Se agregaron `@NotBlank` a `name` y `@NotNull` a `gender`, `@Valid` en el parámetro del controlador y un manejador de `MethodArgumentNotValidException` que responde 422 con la lista ordenada de campos inválidos. Las dos restricciones no son decorativas: cada una cierra un defecto real encontrado con estas pruebas ([Defectos 01 y 02](Gestion-de-defectos)): sin `gender` el servidor respondía **500**, y sin `name` respondía **503** por un error que era del cliente.

Las reglas de `id` y `age` se dejaron a propósito en el dominio (`Registry`) y no en el DTO: si se movieran a `@Positive`/`@Min`/`@Max`, `INVALID` e `INVALID_AGE` pasarían a ser 422 y se rompería el contrato con `certificados`.

## Evidencias de ejecución

![Salida de mvn clean verify: contenedor de PostgreSQL arriba y 38 pruebas de integración y sistema en verde](img/build-completo.png)

Ejecución completa de `mvn clean verify`: las 16 pruebas de esta página corren dentro de esas 38, junto a las de H2, Testcontainers y el pacto.

Respuestas obtenidas con `curl` contra la aplicación en ejecución:

![curl VALID, luego DUPLICATED, luego 422 VALIDATION_ERROR: gender](img/curl-valid-duplicated-422.png)

![curl con gender inválido: 400 INVALID_INPUT](img/curl-400-invalid-input.png)

Comandos usados:

```bash
# arrancar la aplicación
cd registraduria && mvn spring-boot:run

# 200 VALID
curl -i -X POST localhost:8080/register -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}'

# 200 DUPLICATED (repetir el anterior)

# 400 INVALID_INPUT
curl -i -X POST localhost:8080/register -H "Content-Type: application/json" \
  -d '{"name":"Eva","id":104,"age":30,"gender":"X","alive":true}'

# 422 VALIDATION_ERROR: gender
curl -i -X POST localhost:8080/register -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":110,"age":30,"alive":true}'

# 400 MALFORMED_JSON
curl -i -X POST localhost:8080/register -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":108,'
```

Respuestas esperadas (extracto):

```text
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
VALID

HTTP/1.1 422
VALIDATION_ERROR: gender

HTTP/1.1 400
MALFORMED_JSON
```
