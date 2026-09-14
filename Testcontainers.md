# Bases de datos reales con Testcontainers

**Clase:** [`RegistryRepositoryPostgresIT.java`](../blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java)
**Prerrequisito:** Docker corriendo (`docker version`). Sin Docker la clase completa se **omite** gracias a `@EnabledIf("hayDocker")`, no falla.

> **Compatibilidad con Docker Engine 29.** Con la configuración original del taller estas pruebas se omitían en silencio aunque Docker estuviera funcionando: el cliente que Testcontainers 1.19.8 lleva empaquetado negocia la API 1.32 de Docker, y Engine 29 exige como mínimo la 1.40. El `pom.xml` de esta entrega sube Testcontainers a 1.21.3, fija la propiedad de sistema `api.version` y desactiva Ryuk, de modo que `mvn clean verify` ejecuta las 6 pruebas sin que haya que exportar nada a mano. El caso completo, con las tres causas encadenadas y por qué el `@EnabledIf` las enmascaraba, está en el [Defecto 05](Gestion-de-defectos).

## Por qué no basta con H2

H2 es rápida, no requiere instalación y sirve para el ciclo de desarrollo. Pero no es PostgreSQL: difiere en dialecto, tipos, plegado de identificadores y transacciones. Una prueba verde contra H2 solo demuestra que el código funciona *contra H2*. Testcontainers levanta un PostgreSQL de verdad en un contenedor desde la propia prueba, lo usa y lo destruye. Mismo `RegistryRepository`, mismo `Registry`, motor de producción.

```java
static final String IMAGEN = System.getProperty("postgres.image", "postgres:16-alpine");

@Container
private static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>(IMAGEN)
        .withDatabaseName("registraduria").withUsername("tyvs").withPassword("tyvs");

@BeforeEach
void setUp() throws Exception {
    repo = new RegistryRepository(POSTGRES.getJdbcUrl(), POSTGRES.getUsername(), POSTGRES.getPassword());
    repo.initSchema();
    repo.deleteAll();
    registry = new Registry(repo);
}
```

Dos decisiones de diseño: el contenedor es **`static`** (se levanta una vez por clase, no una por prueba: arrancar PostgreSQL cuesta segundos) y la ausencia de Docker se maneja con `@EnabledIf`, no con `assumeTrue` en `@BeforeAll`, porque la extensión `@Testcontainers` arranca los contenedores *antes* de ese callback.

## Pruebas

| Prueba | Qué verifica |
|---|---|
| `shouldPersistAndRejectDuplicate` | inserción real y detección de duplicado por `PRIMARY KEY` en PostgreSQL |
| `shouldRoundTripRecord` | los datos se leen igual que se escribieron |
| `shouldNotPersistRejectedPersons` | UNDERAGE, DEAD e INVALID_AGE no dejan fila (agregada en la entrega) |
| `shouldRejectOversizedName` | `VARCHAR(100)` rechaza 150 caracteres (aquí H2 se comporta igual; se conserva como regla, no como divergencia) |
| `shouldResolveQuotedLowercaseIdentifier` | **la divergencia real**: `SELECT "name"` resuelve en PostgreSQL |
| `shouldBeRunningOnPostgres` | el motor es PostgreSQL y no H2 (diagnóstico) |

## Actividad 2: una consulta que funciona en un motor y falla en el otro

El estándar SQL dice que los identificadores **sin comillas** se pliegan a una caja, pero no dice a cuál. Cada motor eligió distinto; los identificadores **entrecomillados** se toman literales.

| Sentencia | H2 | PostgreSQL |
|---|---|---|
| `CREATE TABLE registry(... name VARCHAR(100) ...)` | crea la columna `NAME` | crea la columna `name` |
| `SELECT name FROM registry` | OK (se pliega a `NAME`) | OK (se pliega a `name`) |
| `SELECT "name" FROM registry` | **falla**: `Column "name" not found` (SQLState `42S22`) | OK |
| `SELECT "NAME" FROM registry` | OK | **falla**: `column "NAME" does not exist` |

Esto está probado desde los dos lados:

- En PostgreSQL: `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier` (`SELECT "name"` devuelve "Ana").
- En H2: `RegistryIT.shouldFailOnQuotedLowercaseIdentifierInH2` (la misma consulta lanza `SQLException` con estado `42S22`) y `RegistryIT.shouldResolveQuotedUppercaseIdentifierInH2` (`SELECT "NAME"` sí resuelve).

Consecuencia práctica: el código de producción de `RegistryRepository` **no usa comillas** en ningún identificador, y por eso corre igual en los dos motores. El día que alguien entrecomille una columna "para que quede claro", H2 seguirá en verde y PostgreSQL fallará en producción, o al revés. Solo Testcontainers lo ve.

## Actividad 1: cuánto cuesta la fidelidad

Medido en la ejecución real (`mvn clean verify` con Docker Desktop corriendo):

| Clase | Motor | Pruebas | Tiempo |
|---|---|---|---|
| `RegistryIT` | H2 en memoria | 13 | décimas de segundo |
| `RegistryRepositoryPostgresIT` | PostgreSQL 16 en Docker | 6 | **28,6 s** |

El desglose de esos 28,6 segundos es lo interesante, porque casi nada es la prueba en sí:

```text
Pull complete. 12 layers, pulled in 9s (downloaded 106 MB at 11 MB/s)
Creating container for image: postgres:16-alpine
Container postgres:16-alpine started in PT3.2101875S
Container is started (JDBC URL: jdbc:postgresql://localhost:52945/registraduria)
```

Nueve segundos de descarga de la imagen (solo la primera vez; después queda en caché local) y algo más de tres en arrancar el motor. Las seis pruebas, una vez que hay base de datos, tardan lo mismo que sus equivalentes en H2.

![Terminal: descarga de la imagen, arranque del contenedor y las 6 pruebas en verde](img/testcontainers-ejecucion.png)

En ejecuciones posteriores, con la imagen ya en caché local, la clase baja a **16,5 s**: se ahorra la descarga y solo queda el arranque del motor.

Eso es lo que cuesta la fidelidad, y explica la regla práctica: H2 para el ciclo rápido mientras se desarrolla —donde treinta segundos por cada cambio serían insoportables— y Testcontainers antes de integrar y en CI, donde nadie está esperando frente a la pantalla.

## Actividad 3: cambiar la versión del motor

La imagen se lee de la propiedad `postgres.image`, así que no hay que tocar código:

```bash
mvn clean verify -Dpostgres.image=postgres:13-alpine
```

Se espera que las seis pruebas sigan pasando: el SQL del proyecto es básico (`CREATE TABLE`, `INSERT`, `SELECT`, `DELETE`) y no depende de nada que haya cambiado entre PostgreSQL 13 y 16. Como la imagen no está en caché, la primera ejecución vuelve a descargar (~100 MB).

![Salida de mvn clean verify con -Dpostgres.image=postgres:13-alpine: BUILD SUCCESS, 38 pruebas en total, 6 de ellas contra el contenedor postgres:13-alpine](img/testcontainers-postgres13-alpine.png)

Que se pueda **fijar** la versión exacta es el punto: en producción hay una versión concreta de PostgreSQL, y con Testcontainers las pruebas corren contra esa misma versión, no contra "una base de datos parecida".

## En CI

El [workflow de GitHub Actions](../blob/main/.github/workflows/ci.yml) ejecuta `mvn clean verify` en `ubuntu-latest`, que trae Docker: allí las pruebas de Testcontainers **sí** corren, aunque en la máquina de un compañero sin Docker se omitan.
