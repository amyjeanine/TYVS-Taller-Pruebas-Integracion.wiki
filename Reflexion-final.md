# Reflexión final

Escribo esto después de haber pasado por las cinco fronteras del taller (mock, H2, PostgreSQL en Docker, HTTP y Pact) y de haber roto varias cosas en el camino. Intento responder las cuatro preguntas del enunciado con lo que de verdad me pasó, no con lo que dice la teoría.

## ¿Qué capas fueron más difíciles de probar y por qué?

La de **entrega** (`delivery.rest`), y no por el código: `RegistryController` tiene tres líneas. Lo difícil es todo lo que hay alrededor. Para ejecutar esas tres líneas hay que levantar Spring completo, y resulta que los casos que más me interesaban (un JSON al que le falta un campo, un `age` que llega como texto, un `Content-Type` equivocado) ni siquiera llegan al controlador: los resuelve Jackson, o Bean Validation, o el `@RestControllerAdvice`. Es decir, el comportamiento que estoy probando está repartido entre el framework y mi código, y cuando algo falla el diagnóstico pasa por un stack trace de Spring de cuarenta líneas.

Ahí fue donde encontré los dos defectos que más me llamaron la atención: un JSON sin `gender` daba **500** y uno sin `name` daba **503**, como si la base de datos se hubiera caído. Ninguna prueba unitaria ni de H2 lo podía ver, porque en esas pruebas yo misma construía el `Person` con todos los campos. Solo apareció cuando la petición entró por HTTP incompleta.

La segunda más incómoda fue **infraestructura**, por una razón distinta: probarla bien exige Docker. La divergencia entre H2 y PostgreSQL con los identificadores entrecomillados (`SELECT "name"` funciona en uno y falla en el otro) es el tipo de cosa que uno no se cree hasta que la ve fallar.

El dominio y el caso de uso fueron los fáciles, y creo que no es casualidad: `Registry` recibe el puerto por constructor y no sabe qué es Spring ni JDBC. Eso es lo que la arquitectura limpia compra, y en este taller se nota.

## ¿Qué beneficios veo en usar mocks frente a H2 o una base real?

Al principio pensé que eran alternativas y que uno elegía una. No lo son; responden preguntas distintas.

Con el **mock** pude provocar cosas que con una base real no hay forma de provocar a voluntad: que `existsById` lance `SQLException`, o que la consulta funcione y el `save` falle justo después. También me dejó afirmar cosas sobre la *interacción* que ninguna base de datos confirma: que no se intentó guardar un duplicado, que rechazar a un menor de edad no costó ni una consulta, que se consultó *antes* de guardar (`InOrder`). Y corre en milisegundos.

**H2** me demostró que el SQL existe y que los datos quedan. Fue además la que destapó el defecto 03: cuando cambié la aserción de `existsById` por una relectura con `findById` para comparar campo a campo, me di cuenta de que no había con qué comparar el género, porque la tabla no tiene esa columna. Un mock jamás lo habría visto; el mock no tiene columnas.

**PostgreSQL con Testcontainers** demostró que lo anterior también es cierto con el motor real. Es la única que ve la divergencia de dialecto.

El error que quiero evitar de aquí en adelante es creer que los mocks reemplazan a la integración. Un mock responde lo que uno le dijo; si la base real hiciera otra cosa, el mock seguiría en verde y yo tan tranquila. El **fake** con `HashMap` me pareció un punto medio muy útil: sin infraestructura, pero con estado de verdad.

## ¿Cómo mejoraría el diseño de `RegistryController` y `RegistryRepository` para facilitar las pruebas?

Estas son las que anoté mientras trabajaba, más o menos en orden de cuánto me estorbaron:

1. **Sacar el mapeo DTO → dominio del controlador.** `Gender.valueOf(dto.getGender())` dentro del controlador me obligó a probar por HTTP algo que es lógica pura (un texto que no es un género). Un `PersonDTO.toDomain()` o un `PersonMapper` se probaría en milisegundos y el controlador quedaría solo delegando.
2. **Que el puerto reciba `Person`, no cuatro primitivos.** `save(int, String, int, boolean)` es frágil (dos `int` seguidos se pueden intercambiar sin que el compilador diga nada) y es la causa directa de que el género se pierda: no cabe en la firma. Con `save(Person)` sería imposible olvidar un campo.
3. **Corregir la dependencia que apunta hacia afuera.** `RegistryRepositoryPort` (aplicación) importa `RegistryRecord` (infraestructura). El puerto debería devolver `Person` o `RegistryRecord` debería vivir en `application`.
4. **Sacar `initSchema()` del puerto.** Solo tiene sentido en pruebas; en producción el esquema lo debería manejar una migración (Flyway o Liquibase). Mientras esté en la interfaz, el mock y el fake tienen que implementarlo aunque no les sirva.
5. **Inyectar un `DataSource` en vez de una URL.** `RegistryRepository` abre una conexión con `DriverManager` en cada método. Con un `DataSource` se podría usar un pool en producción y simular un fallo de conexión desde la prueba sin recurrir a `@MockBean`.
6. **Mover `PersonDTO` fuera de `domain.model.rq`.** Tiene anotaciones de Bean Validation, que son de la frontera HTTP; no debería estar en el paquete que se supone no conoce nada.

## ¿Qué aprendí sobre integración continua con Maven y JaCoCo?

Lo primero, y me costó una tarde: **`mvn test` no es "correr las pruebas"**. Corre solo `*Test.java`. Un `BUILD SUCCESS` de `mvn test` no dice nada sobre integración ni sobre HTTP; para eso está `mvn verify`. Y el caso de `junit-vintage-engine` me pareció especialmente traicionero: si alguien lo excluye, `mvn test` sigue en verde con `Tests run: 0`.

Lo segundo: **la cobertura tiene que ser combinada**. `delivery.rest` está en 0 % en el reporte de Surefire y en 100 % en el de Failsafe. Si no estuvieran las ejecuciones `prepare-agent-integration` y `report-integration` de JaCoCo, el 80 % global sería imposible aunque todo estuviera probado.

Lo tercero: **el pipeline es donde Testcontainers se paga solo**. En mi portátil sin Docker esas pruebas se omiten; en `ubuntu-latest` de GitHub Actions corren siempre. Dejé un [workflow](../blob/main/.github/workflows/ci.yml) que ejecuta `mvn clean verify` en cada push y guarda los reportes de JaCoCo, Surefire, Failsafe y el pacto como artefactos.

Y lo cuarto, que no esperaba: **Pact cambia lo que significa "verde"**. Con contract testing, el verde del proveedor incluye "sigo cumpliendo lo que mis consumidores esperan", y eso se verifica sin levantar al consumidor. Con más de un equipo, el siguiente paso sería un Pact Broker y `can-i-deploy` antes de cada despliegue.

## Limitaciones que reconozco

- Los tiempos H2 vs. Testcontainers y las capturas de JaCoCo dependen de la máquina; en esta Wiki dejo el procedimiento y los resultados que obtuve.
- El defecto 03 (`gender` no persistido) lo dejé abierto a propósito: corregirlo cambia el contrato del puerto y arrastra todas las pruebas con mock. Preferí documentarlo con su prueba asociada que hacerlo a medias.
- El pacto se lee de una carpeta local porque consumidor y proveedor comparten repositorio. En un escenario real no serviría.
