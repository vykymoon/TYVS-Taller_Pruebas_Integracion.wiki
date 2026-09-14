# Arquitectura del Proyecto

El proyecto sigue una arquitectura por capas inspirada en Clean
Architecture / Hexagonal, separando las reglas de negocio de los detalles
técnicos (base de datos, HTTP).

## Capas

domain.model → Entidades puras (Person, Gender, RegisterResult). Sin dependencias externas.

application.usecase → Casos de uso (Registry). Contiene las reglas de negocio (edad mínima/máxima, persona viva, duplicados). Depende de una interfaz (puerto), no de una implementación concreta.

application.port.out → Interfaces (RegistryRepositoryPort) que el caso de uso necesita, sin saber cómo se implementan.

infrastructure.persistence → Implementación real del puerto (RegistryRepository), usando JDBC contra H2 o PostgreSQL.

delivery.rest → Adaptador de entrada HTTP (RegistryController), traduce peticiones REST a llamadas al caso de uso.


## Por qué esto permite probar en varios niveles

Como `Registry` (el caso de uso) depende de la **interfaz**
`RegistryRepositoryPort` y no de `RegistryRepository` directamente, se puede:

1. Inyectarle un **mock** de esa interfaz → prueba unitaria pura, sin tocar
   ninguna base de datos (`RegistryWithMockTest`).
2. Inyectarle la implementación real contra **H2** → prueba de integración
   rápida (`RegistryIT`).
3. Inyectarle la misma implementación real contra **PostgreSQL** en Docker →
   prueba de integración contra el motor real de producción
   (`RegistryRepositoryPostgresIT`).

El código de producción (`Registry.java`) es exactamente el mismo en los
tres casos — lo único que cambia es qué implementación del puerto se le
entrega en cada prueba.

## Diagrama

┌─────────────────┐ ┌───────────────────────┐ ┌──────────────────────┐ │ delivery.rest │──────▶│ application.usecase │──────▶│ application.port.out │ │ RegistryController │ │ Registry │ │ RegistryRepositoryPort│ └─────────────────┘ └───────────────────────┘ └──────────┬───────────┘ │ implementado por │ ┌────────────▼─────────────┐ │ infrastructure.persistence │ │ RegistryRepository │ │ (H2 o PostgreSQL real) │ └────────────────────────────┘