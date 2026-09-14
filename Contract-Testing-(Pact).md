# Contract Testing con Pact

Consumidor: [`CertificadoServicePactTest.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java)
Proveedor: [`RegistraduriaProviderPactIT.java`](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java)

## Qué es y por qué se usa

En un sistema con dos servicios (aquí: `certificados`, que emite
certificados electorales, y `registraduria`, que gestiona el registro de
votantes), el contract testing dirigido por el consumidor evita tener que
levantar ambos servicios juntos para probar que se entienden.

El flujo es:

1. El **consumidor** (`certificados`) declara, en su propio test, qué
   peticiones espera enviar y qué respuestas espera recibir. Esto genera un
   archivo de contrato (`target/pacts/certificados-registraduria.json`).
2. El **proveedor** (`registraduria`) verifica, en su propio pipeline, que
   su implementación real sigue cumpliendo exactamente ese contrato.

Nunca hace falta levantar los dos servicios al mismo tiempo.

## Interacciones definidas en el contrato

| Estado (`given`) | Interacción | Respuesta esperada |
|---|---|---|
| `no hay ningún votante registrado con id 900` | Registro de votante válido | `200 OK`, body `"VALID"` |
| `ya existe un votante registrado con id 901` | Registro de votante repetido | `200 OK`, body `"DUPLICATED"` |

## Verificación de ruptura del contrato (demostración)

Para comprobar que Pact realmente detecta incompatibilidades, se realizó
esta prueba deliberada:

1. Con el contrato en verde (`mvn verify` exitoso), se modificó
   temporalmente `RegistryController` para que la respuesta cambiara de
   texto plano (`"VALID"`) a JSON (`{"resultado":"VALID"}`).
2. Se volvió a correr `mvn verify`.
3. **Resultado:** `RegistraduriaProviderPactIT` falló, porque el cuerpo de
   la respuesta ya no coincidía con lo pactado por el consumidor.
4. Se revirtió el cambio y se confirmó que el build volvía a verde.

<img width="1250" height="476" alt="Screenshot 2026-09-13 205127" src="https://github.com/user-attachments/assets/fa408c99-54a0-4f5d-90c7-62ecb879e2ab" />

<img width="1439" height="189" alt="Screenshot 2026-09-13 205725" src="https://github.com/user-attachments/assets/ddc55bc2-b312-4e40-a779-e81627f48d48" />


## Por qué esto importa

Esta prueba demuestra el valor real del contract testing: si el equipo de
`registraduria` cambiara el formato de su respuesta sin avisar al equipo de
`certificados`, el pipeline del proveedor fallaría **antes** de desplegar el
cambio, evitando romper al consumidor en producción — sin necesidad de que
ambos equipos coordinen pruebas de integración manuales.

## Evidencia de ejecución en verde
<img width="1833" height="95" alt="Screenshot 2026-09-13 204941" src="https://github.com/user-attachments/assets/2997a40a-8364-40c7-8286-7669c6e7e78a" />
