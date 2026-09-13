# Gestión de defectos

El registro completo, con el formato de `defectos_template.md` (narrativa + tabla), está en [`defectos.md`](../blob/main/defectos.md). El ejemplo resuelto del profesor se conservó aparte en [`defectos_ejemplo_profesor.md`](../blob/main/defectos_ejemplo_profesor.md).

## Resumen

| ID | Defecto | Cómo se encontró | Capa | Estado |
|---|---|---|---|---|
| 01 | JSON sin `gender` → `500` (`NullPointerException` en `Enum.valueOf`) | prueba de sistema con JSON incompleto | Delivery | Resuelto: `@NotNull` + `@Valid` + handler 422 |
| 02 | `name` ausente → `503 PERSISTENCE_ERROR`; `name` en blanco → `200 VALID` con fila vacía | prueba de sistema + relectura en H2 | Delivery (síntoma en Infraestructura) | Resuelto: `@NotBlank` |
| 03 | `gender` se recibe y valida pero la tabla no tiene esa columna: el dato se descarta | aserción de relectura (`findById`) en H2 | Infraestructura / puerto | **Abierto** (cambia el contrato del puerto) |
| 04 | `when(repo.save(...)).thenThrow(...)` no compila para un método `void` | al implementar la actividad de Mockito | pruebas | Resuelto: `doThrow(...).when(repo).save(...)` |
| 05 | Las pruebas con Testcontainers se omitían en silencio con Docker 29 (`Skipped: 6` + `BUILD SUCCESS`) | ejecutar `mvn clean verify` con Docker funcionando | configuración / arnés de pruebas | Resuelto: Testcontainers 1.21.3 + `api.version` + Ryuk desactivado |

## Qué frontera vio cada defecto

Los dos defectos de mayor prioridad (01 y 02) eran **invisibles** para las pruebas unitarias y para las de integración con H2: `Registry` nunca recibe un `null` porque `Person` se construye en el controlador, y `RegistryIT` construye personas completas. Solo aparecen cuando la petición entra por HTTP con un JSON incompleto. Es la justificación más concreta de que las pruebas de sistema no son redundantes con las demás.

El defecto 03 lo reveló cambiar una aserción de **existencia** (`existsById`) por una de **relectura** (`findById` y comparar campo a campo). Verificar que "algo quedó" no es lo mismo que verificar que "quedó lo correcto".

El defecto 05 no lo vio ninguna prueba: lo vio **leer el reporte**. El build decía `BUILD SUCCESS` y las seis pruebas contra PostgreSQL aparecían como `Skipped` con un tiempo de 0,006 s, mientras `docker version` funcionaba sin problema en la misma terminal. Es el hallazgo más incómodo de los cinco, porque el fallo no estaba en el código sino en el mecanismo pensado para protegernos: el `@EnabledIf` que omite la clase cuando no hay Docker convierte cualquier error —un socket que no se encuentra, un cliente con la API obsoleta, un contenedor auxiliar que no arranca— en el mismo mensaje inocuo. Detrás había tres causas encadenadas, y ninguna era "no hay Docker".

## Por qué el 03 se deja abierto

Corregirlo exige tocar la firma de `RegistryRepositoryPort.save`, el `CREATE TABLE`, `RegistryRecord`, `FakeRegistryRepository` y todas las pruebas con mock que verifican `save(...)` con cuatro argumentos. Es un cambio de contrato del puerto y, dentro del alcance del taller, se prefirió documentarlo como deuda con su prueba asociada (`RegistryIT.shouldPersistAllFieldsOfValidPerson`) que hacerlo a medias. Cuando se resuelva, esa prueba es la que debe ampliarse para comparar también el género.
