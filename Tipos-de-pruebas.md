# Tipos de pruebas

La diferencia entre unitaria, integración y sistema no está en la herramienta ni en el tamaño de la prueba, sino en **cuánto código de producción se ejecuta de verdad** y qué queda reemplazado por un doble.

| | Unitaria | Integración | Sistema |
|---|---|---|---|
| **Qué se ejecuta de verdad** | una clase (`Registry`) | dos o más componentes reales (`Registry` + `RegistryRepository` + H2/PostgreSQL) | la aplicación completa, arrancada con Spring, por HTTP |
| **Qué se reemplaza** | todos los colaboradores (mock o fake del puerto) | nada del camino que se está probando | nada (o, excepcionalmente, un doble en el límite externo) |
| **Qué pregunta responde** | ¿el caso de uso *decide* bien y *colabora* bien con su puerto? | ¿los datos *quedan* realmente guardados? ¿el SQL es correcto? | ¿un cliente real recibe el código y el cuerpo correctos? |
| **Qué defectos detecta** | lógica de negocio, orden de las reglas, llamadas de más o de menos | SQL mal escrito, esquema, tipos, dialecto, transacciones | serialización JSON, validación, códigos HTTP, cableado de Spring |
| **Qué no puede ver** | que el `INSERT` esté mal | que el JSON no se parsee | poco, pero es la más lenta y la más difícil de diagnosticar cuando falla |
| **Velocidad** | milisegundos | décimas de segundo (H2) / segundos (Docker) | segundos (arranca Spring) |
| **Sufijo y fase Maven** | `*Test.java` → Surefire, `mvn test` | `*IT.java` → Failsafe, `mvn verify` | `*IT.java` → Failsafe, `mvn verify` |
| **En este proyecto** | `RegistryWithMockTest`, `RegistryWithFakeRepositoryTest`, `CertificadoServicePactTest` | `RegistryIT` (H2), `RegistryRepositoryPostgresIT` (Testcontainers) | `RegistryControllerIT`, `RegistryControllerPersistenceFailureIT`, `RegistraduriaProviderPactIT` |

## Por qué la convención de nombres no es cosmética

`mvn test` ejecuta solo `*Test.java`. Si una prueba que abre una base de datos se llamara `RegistryTest`, entraría al ciclo rápido y lo haría lento y frágil; y al revés, si una unitaria se llamara `*IT`, no correría en `mvn test` y un error de lógica pasaría desapercibido hasta el `verify`. Por eso `RegistryIT` y `RegistryWithMockTest` prueban la misma clase con nombres distintos.

## Un matiz: la prueba con mock no es de integración

El enunciado la agrupa bajo "pruebas de integración con mocks", pero si todos los colaboradores están simulados no se está integrando nada. Es una prueba **unitaria** del caso de uso. Se mantiene el nombre del enunciado en la matriz (tipo *Mock*) pero conviene tener claro que responde una pregunta distinta a la de H2: verifica **comportamiento** (llamó a `save`, no lo llamó, lo llamó en este orden), no **estado** (la fila existe).

El [fake con `HashMap`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/FakeRegistryRepository.java) queda en un punto intermedio: sigue siendo unitaria (no hay infraestructura), pero como el fake guarda de verdad, las aserciones vuelven a ser de estado.

## Contract testing: el hueco que las tres anteriores dejan

Ninguna de las tres detecta que el **consumidor** de la Registraduría (el servicio de certificados) espera texto plano y el proveedor empezó a responder JSON. La prueba de sistema verifica al proveedor contra sí mismo. Pact cierra ese hueco con un pacto que el consumidor escribe y el proveedor verifica en su propio pipeline; se explica en [Contract testing con Pact](Contract-testing-Pact).
