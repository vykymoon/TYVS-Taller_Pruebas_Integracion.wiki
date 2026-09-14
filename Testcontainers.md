# Bases de Datos Reales con Testcontainers

Clase: [`RegistryRepositoryPostgresIT.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java)

## Qué prueba

Levanta un contenedor Docker con **PostgreSQL real** (`postgres:16-alpine`)
al iniciar la clase de prueba, y lo destruye al terminar. El mismo código de
producción (`RegistryRepository`) que se prueba contra H2 en `RegistryIT` se
prueba aquí contra el motor de base de datos real que se usaría en
producción.

## Casos cubiertos (5 pruebas)

| Caso | Verifica |
|---|---|
| Persiste y rechaza duplicado | Mismo comportamiento que `RegistryIT`, contra PostgreSQL real |
| Round-trip del registro | Los datos leídos coinciden exactamente con los escritos |
| Nombre que excede la columna | `VARCHAR(100)` rechaza un nombre de 150 caracteres |
| **Divergencia H2 vs PostgreSQL** | Ver sección siguiente |
| Verificación del motor | Confirma que la conexión es realmente PostgreSQL, no H2 |

## Divergencia real documentada: identificadores entrecomillados

El estándar SQL no define a qué caja se pliegan los identificadores sin
comillas — cada motor lo decide distinto:

- **H2** pliega a MAYÚSCULAS → la columna internamente se llama `NAME`.
- **PostgreSQL** pliega a minúsculas → la columna se llama `name`.

Un identificador **entrecomillado**, en cambio, se toma literal. Por eso la
consulta:

```sql
SELECT "name" FROM registry WHERE id = 400
```

**resuelve correctamente en PostgreSQL** (columna `name` en minúsculas) pero
**falla en H2** con el error `Columna "name" no encontrada` — a pesar de que
el `CREATE TABLE` que generó ambos esquemas fue idéntico.

**Consecuencia práctica:** el mismo SQL no es portable entre ambos motores.
Una consulta validada únicamente contra H2 puede romperse en producción
(PostgreSQL), y viceversa. Esto es exactamente el riesgo que Testcontainers
permite detectar antes de desplegar.

## Incidencia técnica resuelta: Testcontainers no detectaba Docker

Durante el desarrollo, las 5 pruebas de esta clase se reportaban como
`Skipped` incluso con Docker Desktop corriendo, debido a una incompatibilidad
de versión de API entre `docker-java` (dependencia de Testcontainers 1.19.8)
y el Docker Engine incluido en Docker Desktop 4.90. Se resolvió fijando la
versión de API explícitamente en
`src/test/resources/docker-java.properties`:

```properties
api.version=1.44
```

Ver detalle completo en el [Defecto 02](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/defectos.md).

## Evidencia de ejecución

<img width="1692" height="329" alt="Screenshot 2026-09-13 204717" src="https://github.com/user-attachments/assets/52599985-9af4-40c4-a759-bd3276179def" />

<img width="1285" height="96" alt="Screenshot 2026-09-13 204828" src="https://github.com/user-attachments/assets/cccf2449-2f16-4bae-97e7-379a7059cff5" />

