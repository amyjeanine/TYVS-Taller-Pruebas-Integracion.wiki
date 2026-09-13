# Matriz de pruebas de integración y sistema

Tipos: **H2** = integración con base en memoria · **Mock** = unitaria con Mockito · **Fake** = unitaria con `HashMap` · **HTTP** = sistema con `TestRestTemplate` · **TC** = Testcontainers (PostgreSQL) · **Pact** = contrato.

## Reglas de negocio

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Persona válida | id=100, edad=30, viva | `VALID` + fila existe | H2 | `RegistryIT.shouldRegisterValidPerson()` |
| Persona válida, relectura completa | id=200, "Luis", 45, vivo | `VALID` + `findById` devuelve los mismos datos | H2 | `RegistryIT.shouldPersistAllFieldsOfValidPerson()` |
| Persona válida | `existsById → false` | `VALID` + `save` llamado 1 vez | Mock | `RegistryWithMockTest.shouldSaveWhenPersonIsValid()` |
| Persona válida, sin llamadas de más | `existsById → false` | 1 consulta, 1 `save`, nada más | Mock | `RegistryWithMockTest.shouldQueryOnceAndSaveOnceWithPersonData()` |
| Persona válida | id=1 | `VALID` + queda en el mapa | Fake | `RegistryWithFakeRepositoryTest.shouldStoreValidPersonInFake()` |
| Persona válida | JSON válido | `200 VALID` | HTTP | `RegistryControllerIT.shouldRegisterValidPerson()` |
| Persona válida | id=100 | `VALID` + fila en PostgreSQL | TC | `RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate()` |
| Persona válida (contrato) | id=900 | `200 VALID` → `CERT-900` | Pact | `CertificadoServicePactTest.emiteCertificadoCuandoElVotanteEsValido()` / `RegistraduriaProviderPactIT.verificarPacto()` |
| Persona duplicada | id=100 registrado dos veces | `VALID`, luego `DUPLICATED` | H2 | `RegistryIT.shouldPersistValidVoterAndRejectDuplicates()` |
| Duplicado no sobrescribe | "Ana" y "AnaDos" con id=100 | la fila sigue siendo "Ana" | H2 | `RegistryIT.shouldKeepOriginalRecordWhenDuplicateIsRejected()` |
| Duplicado sin base de datos | `existsById → true` | `DUPLICATED` + `never().save` | Mock | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists()` |
| Duplicado detectado por el fake | id=2 dos veces | `DUPLICATED`, mapa con 1 entrada | Fake | `RegistryWithFakeRepositoryTest.shouldDetectDuplicateUsingFakeState()` |
| Duplicado por HTTP | id=101 dos veces | `200 DUPLICATED` | HTTP | `RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered()` |
| Duplicado en PostgreSQL | id=100 dos veces | `DUPLICATED` | TC | `RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate()` |
| Duplicado (contrato) | id=901 ya registrado | `200 DUPLICATED` → sin certificado | Pact | `CertificadoServicePactTest.noEmiteCertificadoCuandoElVotanteEstaDuplicado()` |
| Menor de edad | edad=17 | `UNDERAGE` + no hay fila | H2 | `RegistryIT.shouldReturnUnderageAndNotPersistWhenAgeIsSeventeen()` |
| Menor de edad | edad=17 | `UNDERAGE` + `verifyNoInteractions` | Mock | `RegistryWithMockTest.shouldRejectUnderageWithoutTouchingRepository()` |
| Menor de edad | edad=17 | `200 UNDERAGE` | HTTP | `RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor()` |
| Menor de edad (contrato) | id=902, edad=17 | `200 UNDERAGE` → sin certificado | Pact | `CertificadoServicePactTest.noEmiteCertificadoCuandoElVotanteEsMenorDeEdad()` |
| Valor límite edad mínima | edad=18 | `VALID` + fila existe | H2 | `RegistryIT.shouldRegisterPersonWithExactMinimumAge()` |
| Valor límite entre UNDERAGE e INVALID_AGE | edad=0 | `UNDERAGE` | Mock | `RegistryWithMockTest.shouldReturnUnderageWhenAgeIsZero()` |
| Valor límite edad máxima | edad=120 | `VALID` + `save(…, 120, …)` | Mock | `RegistryWithMockTest.shouldAcceptTheMaximumAge()` |
| Edad negativa | edad=-1 | `INVALID_AGE` + no hay fila | H2 | `RegistryIT.shouldReturnInvalidAgeAndNotPersistWhenAgeIsNegative()` |
| Edad negativa | edad=-1 | `INVALID_AGE` | Mock | `RegistryWithMockTest.shouldReturnInvalidAgeWhenAgeIsNegative()` |
| Edad negativa | edad=-1 | `200 INVALID_AGE` | HTTP | `RegistryControllerIT.shouldReturnInvalidAgeWhenAgeIsNegative()` |
| Edad imposible por exceso | edad=121 | `INVALID_AGE` + no hay fila | H2 | `RegistryIT.shouldReturnInvalidAgeAndNotPersistWhenAgeExceedsMaximum()` |
| Edad imposible por exceso | edad=121 | `INVALID_AGE` | Mock | `RegistryWithMockTest.shouldReturnInvalidAgeWhenAgeExceedsMaximum()` |
| Edad imposible por exceso | edad=121 | `200 INVALID_AGE` | HTTP | `RegistryControllerIT.shouldReturnInvalidAgeWhenAgeExceedsMaximum()` |
| Persona fallecida | `alive=false` | `DEAD` + no hay fila | H2 | `RegistryIT.shouldReturnDeadAndNotPersistWhenPersonIsNotAlive()` |
| Persona fallecida | `alive=false` | `DEAD` + `never()` en `existsById` y `save` | Mock | `RegistryWithMockTest.shouldNeverQueryNorSaveWhenPersonIsDead()` |
| Persona fallecida | `alive=false` | `200 DEAD` | HTTP | `RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive()` |
| Id inválido | id=0 | `INVALID` + `COUNT(*)=0` | H2 | `RegistryIT.shouldReturnInvalidAndNotPersistWhenIdIsNotPositive()` |
| Id inválido / persona nula | id=0 / `null` | `INVALID` | Mock | `RegistryWithMockTest.shouldReturnInvalidWhenIdIsNotPositive()` / `shouldReturnInvalidWhenPersonIsNull()` |
| Id inválido | id=0 | `200 INVALID` | HTTP | `RegistryControllerIT.shouldReturnInvalidWhenIdIsNotPositive()` |
| Lote mixto | 1 válida + 3 rechazadas | `COUNT(*)=1` | H2 | `RegistryIT.shouldPersistOnlyTheValidPersonOutOfMixedBatch()` |
| Rechazadas no persisten | UNDERAGE, DEAD, INVALID_AGE | mapa vacío | Fake | `RegistryWithFakeRepositoryTest.shouldNotStoreRejectedPersons()` |
| Rechazadas no persisten | UNDERAGE, DEAD, INVALID_AGE | sin filas en PostgreSQL | TC | `RegistryRepositoryPostgresIT.shouldNotPersistRejectedPersons()` |

## Fallos de infraestructura

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Fallo al consultar | `existsById` lanza `SQLException` | `RegistryPersistenceException` con la causa | Mock | `RegistryWithMockTest.shouldWrapPersistenceFailure()` |
| Fallo al guardar | `doThrow` en `save` | `RegistryPersistenceException`; `existsById` antes que `save` (`InOrder`) | Mock | `RegistryWithMockTest.shouldWrapPersistenceFailureWhenSaveThrows()` |
| Fallo simulado por el fake | `fallarEn("save")` | `RegistryPersistenceException`, nada guardado | Fake | `RegistryWithFakeRepositoryTest.shouldWrapFailureSimulatedByFake()` |
| Fallo de BD de punta a punta | `@MockBean` lanza `SQLException` | `503 PERSISTENCE_ERROR` | HTTP | `RegistryControllerPersistenceFailureIT.shouldReturnServiceUnavailableWhenDatabaseFails()` |
| Nombre más largo que la columna | 150 caracteres en `VARCHAR(100)` | excepción envuelta | TC | `RegistryRepositoryPostgresIT.shouldRejectOversizedName()` |

## Validación de entrada (HTTP)

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Género inválido | `gender="X"` | `400 INVALID_INPUT` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid()` |
| JSON malformado | `{"name":"Ana","id":108,` | `400 MALFORMED_JSON` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenJsonIsMalformed()` |
| Tipo incorrecto | `age="treinta"` | `400 MALFORMED_JSON` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenAgeHasWrongType()` |
| Falta `gender` | sin campo | `422 VALIDATION_ERROR: gender` | HTTP | `RegistryControllerIT.shouldReturnUnprocessableWhenGenderIsMissing()` |
| `name` en blanco | `"   "` | `422 VALIDATION_ERROR: name` | HTTP | `RegistryControllerIT.shouldReturnUnprocessableWhenNameIsBlank()` |
| Varios campos faltantes | sin `name` ni `gender` | `422 VALIDATION_ERROR: gender, name` | HTTP | `RegistryControllerIT.shouldListAllInvalidFieldsWhenSeveralAreMissing()` |
| Content-Type incorrecto | `text/plain` | `415` | HTTP | `RegistryControllerIT.shouldReturnUnsupportedMediaTypeWhenBodyIsNotJson()` |
| Respuesta en texto plano | JSON válido | `Content-Type: text/plain` | HTTP | `RegistryControllerIT.shouldRespondWithPlainText()` |

## Dialecto SQL y motor real

| Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|---|---|---|---|
| Identificador entrecomillado en minúsculas | `SELECT "name"` | resuelve en PostgreSQL | TC | `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()` |
| Misma consulta en H2 | `SELECT "name"` | `SQLException` 42S22 | H2 | `RegistryIT.shouldFailOnQuotedLowercaseIdentifierInH2()` |
| Identificador en mayúsculas en H2 | `SELECT "NAME"` | resuelve en H2 | H2 | `RegistryIT.shouldResolveQuotedUppercaseIdentifierInH2()` |
| Datos se leen como se escribieron | id=200 | `findById` coincide | TC | `RegistryRepositoryPostgresIT.shouldRoundTripRecord()` |
| El motor es PostgreSQL | — | `getDatabaseProductName() == "PostgreSQL"` | TC | `RegistryRepositoryPostgresIT.shouldBeRunningOnPostgres()` |

## Resumen por tipo

| Tipo | Clase | Pruebas |
|---|---|---|
| Mock | `RegistryWithMockTest` | 14 |
| Fake | `RegistryWithFakeRepositoryTest` | 4 |
| Pact (consumidor) | `CertificadoServicePactTest` | 3 |
| H2 | `RegistryIT` | 13 |
| TC | `RegistryRepositoryPostgresIT` | 6 |
| HTTP | `RegistryControllerIT` + `RegistryControllerPersistenceFailureIT` | 15 + 1 |
| Pact (proveedor) | `RegistraduriaProviderPactIT` | 3 interacciones |
