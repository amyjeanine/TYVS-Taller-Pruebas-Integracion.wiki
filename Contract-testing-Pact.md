# Contract testing con Pact

**Consumidor:** [`CertificadoServicePactTest.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java) (unitaria, `mvn test`; genera `target/pacts/certificados-registraduria.json`)
**Proveedor:** [`RegistraduriaProviderPactIT.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java) (`mvn verify`; lee el pacto y lo reproduce contra la aplicación real)
**Código del consumidor:** [`RegistraduriaClient`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/certificados/RegistraduriaClient.java), [`CertificadoService`](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/certificados/CertificadoService.java)

## El problema que resuelve

Si la Registraduría dejara de responder `VALID` en texto plano y respondiera `{"resultado":"VALID"}`:

- el mock del consumidor seguiría verde (responde lo que se le programó),
- `RegistryIT` no pasa por HTTP,
- `RegistryControllerIT` seguiría verde si quien cambió el código también actualizó su aserción (verifica al proveedor contra sí mismo).

El consumidor se enteraría en producción. Con Pact, el **consumidor escribe el contrato** (qué petición envía, qué respuesta espera, en qué estado debe estar el proveedor) y el **proveedor lo verifica en su propio pipeline**. Los dos servicios nunca se levantan a la vez.

## Las tres interacciones del pacto

| # | `given` (estado del proveedor) | Petición | Respuesta esperada | Consumidor entonces |
|---|---|---|---|---|
| 1 | no hay ningún votante registrado con id 900 | `POST /register` {Ana, 900, 30, FEMALE, viva} | `200 VALID` | emite `CERT-900` |
| 2 | ya existe un votante registrado con id 901 | `POST /register` {Luis, 901, 40, MALE, vivo} | `200 DUPLICATED` | no emite (`null`) |
| 3 *(agregada)* | no hay ningún votante registrado con id 902 | `POST /register` {Sara, 902, 17, FEMALE, viva} | `200 UNDERAGE` | no emite (`null`) |

Para el consumidor, `DUPLICATED` y `UNDERAGE` producen el mismo efecto (no hay certificado), pero para el **contrato** son dos compromisos distintos del proveedor. Si la Registraduría decidiera responder 422 a los menores en vez de `200 UNDERAGE`, la interacción 3 lo detectaría.

## `@State`: el consumidor nombra, el proveedor monta

El consumidor no sabe que hay una tabla; solo dice "ya existe un votante con id 901". Es el proveedor quien sabe qué hacer con eso:

```java
@State("ya existe un votante registrado con id 901")
void conVotante901() {
    registry.registerVoter(new Person("Luis", 901, 40, Gender.MALE, true));
}

@State("no hay ningun votante registrado con id 902")
void sinVotante902() throws Exception {
    repo.deleteAll();
}
```

## Demostración de que detecta una ruptura

El experimento es el que propone el enunciado: hacer que la Registraduría devuelva JSON en vez de texto plano, sin tocar nada más.

1. `mvn clean verify` → todo verde, 59 pruebas, las 3 interacciones del pacto verificadas.
2. En `RegistryController.register`, cambiar `return r.name();` por:

```java
return "{\"resultado\":\"" + r.name() + "\"}";
```

3. `mvn verify` de nuevo.

### Resultado

`Tests run: 38, Failures: 10, Errors: 0` — y esos 10 fallos no son todos iguales.

**Las 3 interacciones del pacto fallan:**

```text
[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante valido
1) Verifying a pact between certificados and registraduria - un registro de votante valido has a matching body
   1.1) body: / Expected body 'VALID' to match '{"resultado":"VALID"}' using equality but did not match

[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante menor de edad
   1.1) body: / Expected body 'UNDERAGE' to match '{"resultado":"UNDERAGE"}' using equality but did not match

[ERROR] RegistraduriaProviderPactIT.verificarPacto:67 certificados - Upon un registro de votante repetido
   1.1) body: / Expected body 'DUPLICATED' to match '{"resultado":"DUPLICATED"}' using equality but did not match
```

**Y 7 pruebas de sistema también:**

```text
[ERROR] RegistryControllerIT.shouldRegisterValidPerson:74 expected:<[VALID]> but was:<[{"resultado":"VALID"}]>
[ERROR] RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive:107 expected:<[DEAD]> but was:<[{"resultado":"DEAD"}]>
[ERROR] RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered:81 ...
[ERROR] RegistryControllerIT.shouldReturnInvalidAgeWhenAgeExceedsMaximum:125 ...
[ERROR] RegistryControllerIT.shouldReturnInvalidAgeWhenAgeIsNegative:116 ...
[ERROR] RegistryControllerIT.shouldReturnInvalidWhenIdIsNotPositive:134 ...
[ERROR] RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor:98 ...
```

![Salida de Maven con los 10 fallos: 3 del pacto y 7 de las pruebas de sistema](img/pact-ruptura.png)

4. Revertir el cambio y `mvn verify` → vuelve a verde.

![Salida de Maven tras revertir: 38 pruebas, 0 fallos, 0 omitidas, BUILD SUCCESS](img/pact-verde.png)

### Lo que realmente demuestra el experimento

A primera vista los 10 fallos parecen decir lo mismo, y la conclusión fácil sería que las pruebas de sistema ya bastaban. No es así, y la diferencia está en **quién puede hacer callar cada fallo**.

Las 7 de `RegistryControllerIT` las escribió el mismo equipo que acaba de cambiar el controlador. Volverlas verdes cuesta dos minutos: se actualizan las aserciones para que esperen `{"resultado":"VALID"}` y listo. Es lo natural, además — al cambiar deliberadamente el formato, actualizar las pruebas propias se siente como parte del trabajo. Hecho eso, **el build vuelve a verde con el contrato roto**, y el servicio de certificados se entera en producción.

Las 3 del pacto no se pueden arreglar así. Esas expectativas las escribió el **consumidor**, viven en `target/pacts/certificados-registraduria.json` y describen lo que otro equipo necesita recibir. El desarrollador del proveedor no tiene ninguna forma legítima de silenciarlas: o negocia el cambio con el consumidor y este publica un pacto nuevo, o el pipeline sigue en rojo.

Esa es toda la diferencia entre una prueba que verifica al proveedor **contra sí mismo** y una que lo verifica **contra lo que otros esperan de él**.

## Actividad 2: renombrar `id` → `documento` solo en el consumidor

Si `RegistraduriaClient` empieza a enviar `"documento":900` y la interacción del pacto se actualiza igual, `CertificadoServicePactTest` **sigue pasando** (el consumidor es coherente consigo mismo y el servidor simulado responde lo que el pacto dice). El pacto generado cambia, y es `RegistraduriaProviderPactIT`, **del lado del proveedor**, quien falla: la Registraduría recibe un JSON sin `id`, Jackson lo deja en `0`, `Registry` responde `INVALID` y el pacto esperaba `VALID`.

Es la situación simétrica a la anterior: cuando cambia el consumidor, el pacto avisa al proveedor de que alguien espera algo que él no da. En un equipo separado, esa señal llega antes de que el consumidor despliegue.

## Actividad 3: por qué una carpeta local no sirve entre equipos

En este taller el proveedor lee el pacto con `@PactFolder("target/pacts")`, y funciona porque consumidor y proveedor comparten repositorio y build. En un proyecto real:

- El consumidor vive en **otro repositorio**, con otro pipeline. Su `target/pacts` no existe en la máquina del proveedor.
- Hay **varias versiones** del consumidor (la de `main`, la de una rama, la que está en producción) y cada una tiene su pacto.
- El proveedor necesita saber **qué versiones del consumidor** ya verificó y cuáles no antes de desplegar.

Un **Pact Broker** es el servicio que resuelve eso: el consumidor publica su pacto (con versión y rama) desde su pipeline; el proveedor lo descarga por URL, lo verifica y **publica el resultado de la verificación** de vuelta al broker. Con esa información el broker responde la pregunta clave de ambos equipos, `can-i-deploy`: "¿la versión X del proveedor es compatible con todas las versiones del consumidor que están en producción?". Además dibuja la matriz consumidor × proveedor × resultado y permite disparar la verificación del proveedor cuando un consumidor publica un pacto nuevo (webhooks). Nada de eso es posible con un archivo en una carpeta.
