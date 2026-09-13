# Pruebas de integración con H2

**Clase:** [`RegistryIT.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)
**Qué integra:** `Registry` (caso de uso) + `RegistryRepository` (JDBC) + H2 en memoria. Sin mocks.

## Cómo se conectan las capas en la prueba

```java
@Before
public void setup() throws Exception {
    RegistryRepository repository = new RegistryRepository(JDBC_URL); // adaptador real
    repository.initSchema();   // CREATE TABLE IF NOT EXISTS registry(...)
    repository.deleteAll();    // estado limpio para cada prueba
    repo = repository;
    registry = new Registry(repo); // el caso de uso recibe el adaptador por el puerto
}
```

Tres decisiones que valen la pena explicar:

1. **La base tiene nombre propio** (`regdb_usecase_it`). H2 con `DB_CLOSE_DELAY=-1` vive mientras viva la JVM, y Surefire/Failsafe reutilizan la JVM entre clases. Si `RegistryIT` y `RegistryControllerIT` usaran el mismo nombre, un id insertado en una reaparecería en la otra como `DUPLICATED` falso.
2. **`deleteAll()` en el `@Before`, no en un `@After`.** Si una prueba falla a mitad, el `@After` puede no dejar la tabla limpia; limpiar *antes* garantiza el punto de partida sin importar cómo terminó la anterior.
3. **Cada prueba verifica el efecto en la tabla, no solo el `RegisterResult`.** Eso es lo que distingue esta clase de la versión con mock.

## Casos cubiertos

| Caso | Entrada | Resultado | Qué se verifica en H2 | Prueba |
|---|---|---|---|---|
| Persona válida | id=100, edad=30, viva | `VALID` | `existsById(100)` es `true` | `shouldRegisterValidPerson` |
| Todos los campos se guardan | id=200, "Luis", 45, viva | `VALID` | `findById` devuelve id, nombre, edad y `alive` iguales a los enviados | `shouldPersistAllFieldsOfValidPerson` |
| Duplicado | id=100 dos veces | `VALID`, luego `DUPLICATED` | la segunda no se inserta | `shouldPersistValidVoterAndRejectDuplicates` |
| El duplicado no sobrescribe | "Ana" y luego "AnaDos" con id=100 | `DUPLICATED` | la fila sigue siendo "Ana", 30 | `shouldKeepOriginalRecordWhenDuplicateIsRejected` |
| Valor límite inferior | edad=18 | `VALID` | fila existe | `shouldRegisterPersonWithExactMinimumAge` |
| Menor de edad | edad=17 | `UNDERAGE` | `existsById` es `false` | `shouldReturnUnderageAndNotPersistWhenAgeIsSeventeen` |
| Edad negativa | edad=-1 | `INVALID_AGE` | no hay fila | `shouldReturnInvalidAgeAndNotPersistWhenAgeIsNegative` |
| Edad > 120 | edad=121 | `INVALID_AGE` | no hay fila | `shouldReturnInvalidAgeAndNotPersistWhenAgeExceedsMaximum` |
| Fallecida | `alive=false` | `DEAD` | no hay fila | `shouldReturnDeadAndNotPersistWhenPersonIsNotAlive` |
| Id inválido | id=0 | `INVALID` | `COUNT(*) = 0` | `shouldReturnInvalidAndNotPersistWhenIdIsNotPositive` |
| Lote mixto | 1 válida + 3 rechazadas | — | `COUNT(*) = 1` y solo existe el id válido | `shouldPersistOnlyTheValidPersonOutOfMixedBatch` |
| Dialecto: `"name"` en H2 | `SELECT "name"` | `SQLException` 42S22 | H2 pliega a mayúsculas: la columna es `NAME` | `shouldFailOnQuotedLowercaseIdentifierInH2` |
| Dialecto: `"NAME"` en H2 | `SELECT "NAME"` | devuelve "Ana" | la versión que sí resuelve en H2 | `shouldResolveQuotedUppercaseIdentifierInH2` |

## Por qué `existsById` no basta

Las dos primeras pruebas del enunciado usan `existsById`. Al agregar `shouldPersistAllFieldsOfValidPerson`, que **relee** la fila con `findById`, apareció el [Defecto 03](Gestion-de-defectos): la tabla no tiene columna `gender` y el dato se descarta. Una aserción de existencia nunca lo habría visto. La lección: verificar que "algo quedó" no es verificar que "quedó lo correcto".

## La contraparte de la divergencia H2/PostgreSQL

`RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier` demuestra que `SELECT "name"` funciona en PostgreSQL. Aquí se agregó la prueba espejo: la misma consulta contra H2 lanza `SQLException` con estado `42S22` (columna no encontrada), y la versión en mayúsculas `SELECT "NAME"` es la que resuelve. Con las dos pruebas queda documentada la divergencia desde ambos lados, ejecutable, no solo descrita. Detalle completo en [Testcontainers](Testcontainers).

## Reto: simular error de conexión

Con H2 real es prácticamente imposible provocar una caída a voluntad. Ese escenario se cubre con un mock (`RegistryWithMockTest.shouldWrapPersistenceFailure` y `shouldWrapPersistenceFailureWhenSaveThrows`) y de punta a punta con `@MockBean` en `RegistryControllerPersistenceFailureIT`. Ver [Pruebas con Mockito](Pruebas-con-Mockito).
