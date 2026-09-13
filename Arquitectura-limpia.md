# Arquitectura limpia

El proyecto está organizado en cuatro capas. La regla que lo sostiene es una sola: **las dependencias apuntan hacia adentro**. El dominio no conoce a nadie; el caso de uso conoce el dominio y un *puerto* (una interfaz); la infraestructura y la entrega son adaptadores que implementan o usan ese puerto. Spring solo aparece en el borde.

```mermaid
flowchart LR
    subgraph delivery["delivery/rest (adaptador de entrada)"]
        C[RegistryController]
        H[RegistryExceptionHandler]
        DTO["PersonDTO + @Valid"]
    end

    subgraph application["application"]
        R[Registry<br/>caso de uso]
        P[[RegistryRepositoryPort<br/>interfaz]]
        E[RegistryPersistenceException]
    end

    subgraph domain["domain/model"]
        Person
        Gender
        RegisterResult
    end

    subgraph infra["infrastructure/persistence (adaptador de salida)"]
        Repo[RegistryRepository<br/>JDBC]
        Rec[RegistryRecord]
    end

    subgraph config["config (composition root)"]
        Cfg[RegistryConfig]
    end

    DB[(H2 en memoria<br/>o PostgreSQL)]

    C --> DTO
    C --> R
    H -. traduce .-> E
    R --> P
    R --> Person
    R --> RegisterResult
    Repo -. implementa .-> P
    Repo --> Rec
    Repo --> DB
    Cfg -. crea e inyecta .-> Repo
    Cfg -. crea e inyecta .-> R
```

## Qué hay en cada capa

| Capa | Paquete | Contenido | Conoce a |
|---|---|---|---|
| **Dominio** | `domain.model` | `Person`, `Gender`, `RegisterResult` | nadie |
| **Aplicación** | `application.usecase`, `application.port.out` | `Registry` (reglas y orquestación), `RegistryRepositoryPort` (contrato de persistencia), `RegistryPersistenceException` | dominio |
| **Infraestructura** | `infrastructure.persistence` | `RegistryRepository` (JDBC puro, implementa el puerto), `RegistryRecord` | aplicación (implementa su puerto) |
| **Entrega** | `delivery.rest`, `domain.model.rq` | `RegistryController`, `RegistryExceptionHandler`, `PersonDTO` | aplicación |
| **Configuración** | `config` | `RegistryConfig`: decide qué implementación del puerto se inyecta y de dónde sale la URL JDBC | todas (es el único lugar que las ensambla) |

## Por qué esta estructura hace posible el taller

Cada frontera de prueba corresponde a una costura de la arquitectura:

- `Registry` recibe el puerto **por constructor**. Por eso se puede probar con un mock (`RegistryWithMockTest`), con un fake (`RegistryWithFakeRepositoryTest`), con H2 (`RegistryIT`) o con PostgreSQL (`RegistryRepositoryPostgresIT`) **sin cambiar una línea del caso de uso**.
- `RegistryRepository` recibe la URL JDBC por constructor. La misma clase corre contra `jdbc:h2:mem:...` y contra el `getJdbcUrl()` del contenedor de Testcontainers.
- `RegistryConfig` lee `registry.jdbc-url` de una propiedad. Cada prueba de sistema declara la suya (`regdb_ctrl_it`, `regdb_pact`) y así no comparten estado aunque la JVM se reutilice.
- `RegistryPersistenceException` es la traducción de `SQLException` a algo que la capa de entrega entiende. Gracias a ella el `@RestControllerAdvice` decide el código HTTP (503) sin saber qué es JDBC.

## Un detalle que no es limpio del todo

`RegistryRepositoryPort` (capa de aplicación) importa `RegistryRecord` (capa de infraestructura). Es una dependencia que apunta **hacia afuera**, en contra de la regla. Funciona, pero acopla el puerto a un detalle del adaptador; lo correcto sería que `findById` devolviera un objeto del dominio (`Person`) o que `RegistryRecord` viviera en `application`. Se comenta en la [reflexión final](Reflexion-final) como mejora de diseño.
