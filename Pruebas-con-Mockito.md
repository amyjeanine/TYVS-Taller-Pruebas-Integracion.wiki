# Pruebas con Mockito

**Clase:** [`RegistryWithMockTest.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)
**Reto (fake sin Mockito):** [`FakeRegistryRepository.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/FakeRegistryRepository.java) + [`RegistryWithFakeRepositoryTest.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithFakeRepositoryTest.java)

## Qué se simula

El único colaborador de `Registry` es `RegistryRepositoryPort`. Se reemplaza por un mock y se le programa lo que debe responder; el caso de uso no nota la diferencia porque depende de la interfaz, no de `RegistryRepository`.

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);
    registry = new Registry(repo);
}
```

## `when(...)`: programar la respuesta

```java
when(repo.existsById(7)).thenReturn(true);    // "el id 7 ya existe"
when(repo.existsById(8)).thenReturn(false);   // "el id 8 está libre"
when(repo.existsById(9)).thenThrow(new SQLException("conexion perdida"));  // "la BD se cayó"
```

Un mock siempre responde lo que se le dijo. Por eso sirve para provocar lo que con una base real es casi imposible (una caída) y por eso **no** sirve para saber si el SQL está bien escrito.

## `verify(...)`, `times(...)`, `never()`: comprobar la interacción

```java
verify(repo, times(1)).save(8, "Luis", 30, true);             // se guardó, una vez, con estos datos
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean()); // NO se guardó
verifyNoInteractions(repo);                                    // ni siquiera se consultó
```

La aserción de estado ("la fila existe") no es posible con un mock. Lo que sí se puede afirmar es **comportamiento**: qué llamó el caso de uso, cuántas veces y con qué argumentos. Las dos preguntas son distintas y se necesitan ambas.

## El caso `save` que lanza excepción y la sintaxis para métodos `void`

El enunciado pide `when(repo.save(...)).thenThrow(...)`. Eso **no compila**: `save` es `void` y `when` necesita un valor de retorno. La forma equivalente de Mockito para métodos void es:

```java
doThrow(new SQLException("disco lleno")).when(repo).save(16, "Eva", 30, true);
```

La prueba `shouldWrapPersistenceFailureWhenSaveThrows` además verifica con `InOrder` que el caso de uso consultó **antes** de intentar guardar, y con `verifyNoMoreInteractions` que no hizo nada más:

```java
InOrder orden = inOrder(repo);
orden.verify(repo).existsById(16);
orden.verify(repo).save(16, "Eva", 30, true);
verifyNoMoreInteractions(repo);
```

Está registrado como Defecto 04 (nota metodológica) en [`defectos.md`](../blob/main/defectos.md).

## Casos cubiertos

| Prueba | `when` | Resultado | `verify` |
|---|---|---|---|
| `shouldReturnDuplicatedWhenRepoSaysExists` | `existsById(7) → true` | `DUPLICATED` | `never().save(...)` |
| `shouldSaveWhenPersonIsValid` | `existsById(8) → false` | `VALID` | `times(1).save(8, "Luis", 30, true)` |
| `shouldQueryOnceAndSaveOnceWithPersonData` | `existsById(17) → false` | `VALID` | exactamente 1 consulta y 1 `save`; `never()` en `findById` y `deleteAll` |
| `shouldWrapPersistenceFailure` | `existsById(9)` lanza `SQLException` | `RegistryPersistenceException` con la causa original | — |
| `shouldWrapPersistenceFailureWhenSaveThrows` | `doThrow` en `save(16,…)` | `RegistryPersistenceException("disco lleno")` | `InOrder`: `existsById` → `save`; nada más |
| `shouldRejectUnderageWithoutTouchingRepository` | — | `UNDERAGE` | `verifyNoInteractions` |
| `shouldNeverQueryNorSaveWhenPersonIsDead` | — | `DEAD` | `never().existsById`, `never().save` |
| `shouldReturnInvalidWhenPersonIsNull` / `…WhenIdIsNotPositive` | — | `INVALID` | `verifyNoInteractions` |
| `shouldReturnInvalidAgeWhenAgeIsNegative` / `…ExceedsMaximum` | — | `INVALID_AGE` | `verifyNoInteractions` |
| `shouldReturnUnderageWhenAgeIsZero` (valor límite) | — | `UNDERAGE` | `verifyNoInteractions` |
| `shouldAcceptTheMaximumAge` (valor límite) | `existsById(15) → false` | `VALID` | `save(15, "Centenaria", 120, true)` |

## Reto: `FakeRegistryRepository` con `HashMap`

Un **fake** no es un mock: es una implementación real pero simplificada del puerto. Guarda en un `HashMap`, detecta duplicados por sí mismo (misma regla que la `PRIMARY KEY`) y permite pedir un fallo con `fallarEn("save")`. Con él las aserciones vuelven a ser de estado (`repo.size()`, `findById`), pero sin JDBC.

| Prueba | Qué verifica |
|---|---|
| `shouldStoreValidPersonInFake` | la persona queda en el mapa con todos sus campos |
| `shouldDetectDuplicateUsingFakeState` | el duplicado lo detecta el fake, nadie lo programó; la original no se sobrescribe |
| `shouldNotStoreRejectedPersons` | UNDERAGE, DEAD, INVALID_AGE e INVALID dejan el mapa vacío |
| `shouldWrapFailureSimulatedByFake` | el fallo simulado en `save` sale como `RegistryPersistenceException` y no queda nada guardado |

Cuándo conviene cada doble: el **mock** cuando lo que importa es la interacción (¿llamó? ¿cuántas veces? ¿en qué orden?); el **fake** cuando lo que importa es el flujo completo con estado y no se quiere levantar infraestructura.
