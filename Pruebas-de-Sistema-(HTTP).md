# Pruebas de Sistema (Caja Negra vía HTTP)

Clase: [`RegistryControllerIT.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)

## Qué prueba

Levanta la aplicación Spring Boot **completa** en un puerto aleatorio
(`RANDOM_PORT`) y la ejercita con peticiones HTTP reales usando
`TestRestTemplate`, exactamente como lo haría un cliente externo. No se
mockea nada: ni el controlador, ni el caso de uso, ni la base de datos.

## Casos cubiertos (7 pruebas)

| Caso | Petición | Respuesta esperada |
|---|---|---|
| Registro válido | JSON completo y correcto | `200 OK`, body `"VALID"` |
| Duplicado | mismo id registrado dos veces | `200 OK`, body `"DUPLICATED"` |
| Menor de edad | edad=17 | `200 OK`, body `"UNDERAGE"` |
| Persona fallecida | alive=false | `200 OK`, body `"DEAD"` |
| Género inválido | `gender: "X"` (no existe en el enum) | `400 Bad Request` |
| **Body incompleto** | falta el campo `age` | `400 Bad Request` |

## Validación de entrada con `@Valid`

Se agregaron anotaciones de validación (`@NotNull`, `@NotBlank`,
`@Positive`) en `PersonDTO`, y `@Valid` en la firma del controlador. Esto
requirió cambiar los campos `id` y `age` de `int` primitivo a `Integer`
(objeto): un `int` nunca puede ser `null`, así que un campo faltante en el
JSON se convertía silenciosamente en `0` en lugar de ser rechazado. Ver el
detalle completo en el [Defecto 01](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/defectos.md).

## Manejo centralizado de errores

`RegistryExceptionHandler` (`@RestControllerAdvice`) traduce excepciones a
códigos HTTP apropiados:

| Excepción | Código HTTP |
|---|---|
| `IllegalArgumentException` (género fuera del enum) | 400 |
| `HttpMessageNotReadableException` (JSON malformado) | 400 |
| `MethodArgumentNotValidException` (falla `@Valid`) | 400 |
| `RegistryPersistenceException` (fallo real de infraestructura) | 503 |

## Evidencia de ejecución


<img width="1224" height="102" alt="Screenshot 2026-09-13 204550" src="https://github.com/user-attachments/assets/d8847bb0-3c25-4472-939f-f982943e736f" />
