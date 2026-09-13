# Taller de Pruebas de Integración y Sistema — Registraduría

**Curso:** Testing y Validación de Software · Maestría en Ingeniería de Software · Universidad de La Sabana
**Integrantes:** Amy Jeanine Nossa Ramírez — amynora@unisabana.edu.co

## El dominio

El sistema es una **Registraduría** mínima: recibe los datos de una persona (`name`, `id`, `age`, `gender`, `alive`) por `POST /register` y decide si puede quedar inscrita como votante. La respuesta es una de seis:

| Resultado | Cuándo |
|---|---|
| `VALID` | viva, mayor de edad, id positivo y no registrada antes → **se guarda** |
| `DUPLICATED` | el id ya estaba en la tabla |
| `UNDERAGE` | edad entre 0 y 17 |
| `INVALID_AGE` | edad negativa o mayor a 120 (dato imposible, no persona menor) |
| `DEAD` | `alive = false` |
| `INVALID` | persona nula o id ≤ 0 |

Solo `VALID` produce una fila en la tabla `registry`. Un segundo servicio, **certificados**, consume ese endpoint y emite un certificado electoral únicamente cuando la respuesta es `VALID`; es el consumidor del contrato que se verifica con Pact.

## Propósito del taller

Probar el mismo caso de uso desde cinco fronteras distintas y entender qué ve cada una:

1. **Unitaria con mock** (`RegistryWithMockTest`) — la lógica del caso de uso, sin base de datos.
2. **Integración con H2** (`RegistryIT`) — caso de uso + repositorio JDBC real, en memoria.
3. **Integración con PostgreSQL real** (`RegistryRepositoryPostgresIT`) — mismo código, motor de producción en Docker.
4. **Sistema por HTTP** (`RegistryControllerIT`) — la aplicación completa, como la ve un cliente.
5. **Contrato** (`CertificadoServicePactTest` / `RegistraduriaProviderPactIT`) — lo que el consumidor espera del proveedor.

## Cómo ejecutar

El proyecto incluye **Maven Wrapper**, así que no hace falta tener Maven instalado: la primera ejecución lo descarga sola. El único requisito es un **JDK 17** (Spring Boot 2.7.18 y Mockito 5.12 no son compatibles con versiones más nuevas de Java).

```bash
cd registraduria

./mvnw test           # solo unitarias (*Test.java) — rápido, sin Docker
./mvnw clean verify   # todo: unitarias + integración + sistema + Pact + JaCoCo
./mvnw clean verify -Dpostgres.image=postgres:13-alpine   # actividad 3 de Testcontainers
```

En Windows (PowerShell) los comandos son `.\mvnw.cmd test`, `.\mvnw.cmd clean verify`, etc. Si ya se tiene Maven en el PATH, `mvn` funciona igual.

Docker solo hace falta para `RegistryRepositoryPostgresIT`; sin Docker esa clase se **omite** (no falla).

## Páginas de esta Wiki

- [Tipos de pruebas](Tipos-de-pruebas)
- [Arquitectura limpia](Arquitectura-limpia)
- [Pruebas de integración (H2)](Pruebas-de-integracion-H2)
- [Pruebas con Mockito](Pruebas-con-Mockito)
- [Pruebas de sistema (HTTP)](Pruebas-de-sistema-HTTP)
- [Bases de datos reales con Testcontainers](Testcontainers)
- [Contract testing con Pact](Contract-testing-Pact)
- [Resultados: cobertura JaCoCo](Resultados-JaCoCo)
- [Matriz de pruebas](Matriz-de-pruebas)
- [Gestión de defectos](Gestion-de-defectos)
- [Reflexión final](Reflexion-final)

## Código principal

- [`Registry.java`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java) — caso de uso
- [`RegistryRepository.java`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java) — adaptador JDBC
- [`RegistryController.java`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java) — adaptador HTTP
- [`RegistryExceptionHandler.java`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryExceptionHandler.java) — traducción de excepciones a códigos HTTP
- [`defectos.md`](../blob/main/defectos.md) — registro de defectos
