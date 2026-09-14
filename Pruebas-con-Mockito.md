# Pruebas Unitarias con Mockito

Clase: [`RegistryWithMockTest.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)

## Qué prueba

Aísla completamente el caso de uso `Registry` de cualquier infraestructura,
usando un **mock** de `RegistryRepositoryPort`. Permite simular escenarios
imposibles o muy difíciles de reproducir con una base de datos real, como un
fallo de conexión a mitad de una operación.

## Casos cubiertos (11 pruebas)

| Caso | Verifica |
|---|---|
| Duplicado según el mock | `DUPLICATED`, `save()` nunca invocado |
| Persona válida | `VALID`, `save(...)` invocado exactamente 1 vez con los datos correctos |
| Fallo de persistencia (`SQLException` simulada) | Se traduce a `RegistryPersistenceException` |
| Menor de edad | `UNDERAGE`, **cero interacciones** con el repositorio |
| Persona nula | `INVALID`, cero interacciones |
| ID no positivo | `INVALID`, cero interacciones |
| Persona no viva | `DEAD`, cero interacciones |
| Edad negativa | `INVALID_AGE`, cero interacciones |
| Edad sobre el máximo | `INVALID_AGE`, cero interacciones |
| **Valor límite:** edad = 0 | `UNDERAGE` (frontera exacta con `INVALID_AGE`) |
| **Valor límite:** edad = MAX_AGE | `VALID`, sí persiste |

## Por qué importan los valores límite

La prueba de `edad = 0` existe específicamente para fijar la frontera entre
"edad imposible" (`INVALID_AGE`) y "menor de edad" (`UNDERAGE`). Sin esa
prueba, cambiar la condición `age < 0` por `age <= 0` en el código no
rompería ninguna prueba existente — la mutación "sobreviviría" sin ser
detectada.

## Diferencia clave con `RegistryIT`

Aquí se hacen **aserciones de comportamiento** (`verify(repo).save(...)`,
`verifyNoInteractions(repo)`), no de estado. Un mock no puede decirnos si el
dato "realmente quedó guardado" — solo puede confirmar que el caso de uso
colaboró correctamente con su dependencia.

## Evidencia de ejecución


<img width="1823" height="130" alt="Screenshot 2026-09-13 204409" src="https://github.com/user-attachments/assets/ed42069c-c9f4-4a95-bf6a-21005290e2bf" />
