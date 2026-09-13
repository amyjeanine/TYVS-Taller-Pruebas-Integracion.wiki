# Resultados: cobertura con JaCoCo

## Cómo se genera

El `pom.xml` declara seis ejecuciones de JaCoCo. Las cuatro primeras miden por separado lo que cubre Surefire (`*Test.java`) y lo que cubre Failsafe (`*IT.java`); las dos últimas fusionan ambas mediciones en un único reporte global.

| Ejecución | Fase | Produce |
|---|---|---|
| `prepare-agent` | antes de `test` | `target/jacoco.exec` |
| `report` | después de `test` | `target/site/jacoco/index.html` (unitarias) |
| `prepare-agent-integration` | antes de `integration-test` | `target/jacoco-it.exec` |
| `report-integration` | después de `integration-test` | `target/site/jacoco-it/index.html` (integración + sistema) |
| `merge-exec` | `verify` | `target/jacoco-merged.exec` (une los dos anteriores) |
| `report-merged` | `verify` | **`target/site/jacoco-merged/index.html` (global)** |

### Por qué hicieron falta las dos últimas

El `pom.xml` original solo traía las cuatro primeras, y ninguno de esos dos reportes es "global":

- El de **Surefire** no ve `delivery.rest`: el controlador y el `@RestControllerAdvice` solo los ejercitan las pruebas de sistema, así que ese paquete aparece en **0 %** aunque esté completamente probado.
- El de **Failsafe** no ve `certificados`: ese paquete solo lo recorre el lado consumidor de Pact, que es una prueba unitaria.

Mirar cualquiera de los dos por separado subestima la cobertura real del proyecto. `merge` une los dos archivos `.exec` y genera sobre el resultado el reporte único que corresponde comparar contra el 80 % de la rúbrica.

```bash
cd registraduria
./mvnw clean verify          # en Windows: .\mvnw.cmd clean verify

# los tres reportes
# target/site/jacoco/index.html          -> solo unitarias
# target/site/jacoco-it/index.html       -> solo integración y sistema
# target/site/jacoco-merged/index.html   -> GLOBAL (el que cuenta)
```

## Resultados

Ejecución: `mvn clean verify` (sin Docker, por lo que las 6 pruebas de `RegistryRepositoryPostgresIT` quedaron omitidas).
Pruebas: **21** unitarias (Surefire) + **38** de integración y sistema (Failsafe), 0 fallos.

> Pendiente de adjuntar: capturas de los tres reportes y del detalle de `application.usecase` y `delivery.rest` en el reporte global.

### Cobertura de instrucciones por paquete

| Paquete | Unitarias (`jacoco`) | Integración + sistema (`jacoco-it`) | **Global (`jacoco-merged`)** |
|---|---|---|---|
| `registry.delivery.rest` | 0 % | 100 % | **100 %** |
| `registry.config` | 0 % | 100 % | **100 %** |
| `registry.application.usecase` | 100 % | 97 % | **100 %** |
| `certificados` | 100 % | 0 % | **100 %** |
| `registry.domain.model` | 96 % | 96 % | **96 %** |
| `registry.infrastructure.persistence` | 9 % | 89 % | **89 %** |
| `registry.domain.model.rq` (`PersonDTO`) | 0 % | 67 % | **67 %** |
| `registry` (`RegistryApplication`) | 0 % | 37 % | **37 %** |
| `registry.application.port.out` | (interfaz, sin instrucciones) | — | — |
| **TOTAL** | **45 %** | **76 %** | **92 %** (47 de 596 instrucciones sin cubrir) |

Cobertura de **ramas** en el reporte global: **70 %** (7 de 24 sin cubrir).

### Contra la rúbrica

| Requisito | Obtenido | |
|---|---|---|
| ≥ 80 % global | **92 %** | cumple |
| ≥ 70 % en `application` | **100 %** (ramas 100 %) | cumple |
| ≥ 70 % en `delivery` | **100 %** | cumple |

### Por qué el reporte global no es opcional

Las dos primeras columnas de la tabla son la demostración empírica de lo explicado arriba, y ninguna de las dos describe el proyecto:

- En el reporte de **unitarias**, `delivery.rest` y `config` salen en **0 %**. No es código sin probar: es código que solo ejecutan las pruebas de sistema, que corren en el ciclo de Failsafe.
- En el reporte de **integración**, `certificados` sale en **0 %**. Tampoco es código sin probar: es el consumidor del pacto, y sus pruebas son unitarias.

Leer cualquiera de los dos por su cuenta habría dado 45 % o 76 % y habría llevado a la conclusión equivocada de que falta cobertura. Al fusionar los dos archivos `.exec`, cada paquete queda medido por las pruebas que realmente lo ejercitan y el total sube a 92 %.

## Qué cubre cada frontera (análisis por clase)

| Clase | Quién la recorre | Cobertura esperada |
|---|---|---|
| `Registry` | todas las pruebas: mock, fake, H2, PostgreSQL, HTTP, Pact | 100 % — las seis ramas de `registerVoter` y el `catch` (por `shouldWrapPersistenceFailure*` y `RegistryControllerPersistenceFailureIT`) |
| `RegistryRepository` | `RegistryIT`, `RegistryRepositoryPostgresIT`, sistema y Pact | alta; la rama de `rollback` en `save` la ejercita `shouldRejectOversizedName` (solo con Docker) |
| `RegistryController` | `RegistryControllerIT`, `RegistraduriaProviderPactIT` | 100 % |
| `RegistryExceptionHandler` | `RegistryControllerIT` (400, 422) y `RegistryControllerPersistenceFailureIT` (503) | 100 % — cada `@ExceptionHandler` tiene su prueba |
| `PersonDTO` | Jackson (constructor vacío + setters) y las validaciones | parcial: el constructor de cinco argumentos no lo usa nadie (ver abajo) |
| `RegistryConfig` | cualquier `@SpringBootTest` | 100 % |
| `RegistraduriaClient`, `CertificadoService` | `CertificadoServicePactTest` (las tres interacciones) | 100 % (las dos ramas de `emitirCertificado`) |
| `RegistryRecord`, `Person`, `Gender`, `RegisterResult` | todas | 100 % de los getters usados; `Gender.values()`/`valueOf` son sintéticos |
| `RegistryApplication` | nadie | **0 %** |

## Qué no se cubre y por qué

Son 47 instrucciones de 596. Repartidas así:

- **`RegistryApplication` (37 %)** — el método `main` no lo llama ninguna prueba. `@SpringBootTest` arranca el contexto de Spring directamente, sin pasar por `main`; lo que sí queda cubierto es la clase anotada con `@SpringBootApplication`, que es lo que Spring lee. Cubrir `main` exigiría arrancar la aplicación "de verdad" en un puerto fijo, lo que no añade nada frente a las pruebas de sistema y puede chocar con un 8080 ocupado.
- **`PersonDTO` (67 %)** — lo que falta es el constructor de cinco argumentos, que el código de producción no usa: Jackson deserializa con el constructor vacío y los setters. Se conservó porque viene del enunciado, pero es candidato a eliminarse por el criterio de "código redundante" de la rúbrica.
- **`RegistryRecord`, en `domain.model` (96 %)** — un getter sin usar.
- **`RegistryRepository` (89 % de instrucciones, pero solo 12 % de ramas)** — el hueco importante, y tiene una causa concreta: las ramas de error (el `catch` con `rollback` en `save`, el `Optional.empty()` de `findById`) solo se recorren cuando el `INSERT` falla de verdad contra la base de datos. Esa prueba existe — `RegistryRepositoryPostgresIT.shouldRejectOversizedName` — pero **requiere Docker**, y en la ejecución de esta medición las 6 pruebas de Testcontainers quedaron omitidas. Ejecutando con Docker levantado, esa cobertura de ramas sube.

Es decir: el único hueco real de la medición no es código sin probar, sino **pruebas que existen y no se ejecutaron por falta de infraestructura**. En el pipeline de CI, donde los runners de GitHub sí traen Docker, esas seis pruebas corren siempre.

## Análisis

El dato que mejor resume el taller está en la columna de ramas: el caso de uso `Registry` llega al **100 % de ramas** (cada regla de negocio tiene su prueba, incluidos los valores límite), mientras que `RegistryRepository` se queda en **12 %**. La lógica de decisión está exhaustivamente probada; lo que falta son los caminos de error de la infraestructura, que son justamente los que no se pueden provocar sin una base de datos real. Es la misma frontera que el taller viene señalando desde el principio, ahora medida.
