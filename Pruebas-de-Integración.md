# Pruebas de Integración (H2)

Clase: [`RegistryIT.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)

## Qué prueba

Ejercita el caso de uso `Registry` inyectándole una implementación **real**
del repositorio (`RegistryRepository`) contra una base de datos H2 en
memoria. A diferencia de las pruebas con Mockito, aquí se verifica el efecto
real en la base de datos, no solo que se llamó a un método.

## Casos cubiertos (6 pruebas)

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Registro válido | id=100, edad=30, viva | `VALID`, persistida |
| Duplicado | mismo id registrado dos veces | `VALID` luego `DUPLICATED` |
| Menor de edad | edad=17 | `UNDERAGE`, no persiste |
| Edad negativa | edad=-1 | `INVALID_AGE`, no persiste |
| Edad excesiva | edad=121 | `INVALID_AGE` |
| Persona fallecida | alive=false | `DEAD`, no persiste |

## Detalle técnico: aislamiento entre pruebas

Cada clase de prueba usa su **propia base de datos H2** con un nombre único
(`regdb_usecase_it`), distinto al que usa `RegistryControllerIT`
(`regdb_ctrl_it`). Esto es necesario porque H2 con `DB_CLOSE_DELAY=-1`
<img width="1163" height="40" alt="Screenshot 2026-09-13 203807" src="https://github.com/user-attachments/assets/222e4f86-c761-469d-9464-6056e28c459d" />

sobrevive mientras viva la JVM, y Surefire/Failsafe reutilizan la JVM entre
clases de prueba — sin nombres distintos, un id insertado en una clase
reaparecería en otra.

## Evidencia de ejecución

<img width="1163" height="40" alt="Screenshot 2026-09-13 203807" src="https://github.com/user-attachments/assets/97729ec6-eb2d-443d-8a5a-9d8020dda08a" />
