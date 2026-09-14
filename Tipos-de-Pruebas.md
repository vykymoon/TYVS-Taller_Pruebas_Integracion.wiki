# Tipos de Pruebas Implementadas

| Tipo | Herramienta | ¿Contra qué corre? | Velocidad | Clase(s) |
|---|---|---|---|---|
| Unitaria (mock) | Mockito | Nada real, todo simulado | Milisegundos | `RegistryWithMockTest` |
| Integración | H2 (en memoria) | Base de datos real, pero en memoria | Rápida | `RegistryIT` |
| Integración (BD real) | Testcontainers | PostgreSQL real en Docker | Media (segundos) | `RegistryRepositoryPostgresIT` |
| Contract testing (consumidor) | Pact | Mock server generado del contrato | Rápida | `CertificadoServicePactTest` |
| Contract testing (proveedor) | Pact | Servidor Spring real + pacto grabado | Media | `RegistraduriaProviderPactIT` |
| Sistema (caja negra) | TestRestTemplate | Aplicación completa levantada en puerto aleatorio | Media | `RegistryControllerIT` |

## Por qué convive H2 con Testcontainers

H2 es rápido pero no es PostgreSQL: difiere en dialecto SQL, en cómo pliega
los identificadores sin comillas (mayúsculas vs. minúsculas) y en tipos de
datos. Una prueba en verde contra H2 no garantiza que el mismo código
funcione contra la base de datos real de producción. Por eso:

- **H2** se usa durante el desarrollo, para el ciclo rápido de pruebas.
- **Testcontainers con PostgreSQL real** se usa como verificación final antes
  de integrar, y es donde se documentó una divergencia real entre ambos
  motores (ver página [Testcontainers](../../wiki/Testcontainers)).

## Por qué *Test.java vs *IT.java

- `*Test.java` → pruebas unitarias, ejecutadas por **Surefire** en la fase
  `test` (`mvn test`).
- `*IT.java` → pruebas de integración y sistema, ejecutadas por **Failsafe**
  en la fase `verify` (`mvn verify`), después de empaquetar la aplicación.

Esta separación permite correr solo las pruebas rápidas durante el
desarrollo (`mvn test`) y reservar las más lentas (con Docker, HTTP real,
Pact) para la verificación completa antes de integrar cambios.
