# Conclusiones y Reflexión Final

## 1. ¿Cuáles capas fueron más difíciles de probar y por qué?

La capa de **infraestructura de persistencia** fue la más difícil, no por
las pruebas en sí, sino por dos razones distintas:

- Alcanzar cobertura de **ramas** en el manejo de excepciones SQL: las
  rutas de error (fallos de conexión, violaciones de constraint) son
  fáciles de simular con un mock, pero un mock no prueba nada sobre el
  driver JDBC real — y provocarlas con una base de datos real (H2 o
  PostgreSQL) de forma confiable y repetible es mucho más difícil.
- La configuración de **Testcontainers** en sí misma resultó más compleja
  de lo esperado por un problema de entorno (incompatibilidad de versión
  de API de Docker), no por la lógica de las pruebas — ver Defecto 02 en
  `defectos.md`.

## 2. Mocks vs. bases de datos reales (H2): ¿qué reveló cada uno?

Los **mocks** (Mockito) permitieron probar reglas de negocio puras de forma
instantánea y aislada, y sobre todo simular escenarios **imposibles** de
reproducir con una base de datos real, como una `SQLException` a mitad de
una consulta (`shouldWrapPersistenceFailure`). Ningún test contra H2 o
PostgreSQL podría forzar ese fallo de forma confiable.

**H2**, en cambio, reveló algo que ningún mock puede: que la unicidad de
`id` (rechazo de duplicados) realmente depende de una consulta a la base de
datos (`existsById`), no de una simple bandera en memoria. Un mock que
simplemente devuelve `true`/`false` no prueba que esa consulta esté bien
escrita.

**PostgreSQL real (Testcontainers)** reveló algo que ni H2 ni los mocks
podían mostrar: la divergencia en el manejo de identificadores
entrecomillados entre motores SQL (ver página Testcontainers). Ese defecto
es literalmente invisible mientras se pruebe solo contra H2.

## 3. ¿Qué mejorarían del diseño actual?

- Cambiar los campos numéricos de `PersonDTO` de tipos primitivos a tipos
  envolventes desde el inicio (como se tuvo que corregir en el Defecto 01),
  ya que es un patrón que previene una clase entera de bugs de validación.
- Separar más claramente las excepciones de "dato de entrada inválido" (que
  deberían mapear siempre a 4xx) de las excepciones de "infraestructura
  falló" (que deberían mapear a 5xx/503) desde el diseño del dominio, en
  vez de depender únicamente del `@RestControllerAdvice` para hacer esa
  traducción al final.
- Añadir pruebas de mutación (por ejemplo con PIT) para confirmar
  objetivamente que los valores límite (edad 0, edad máxima) realmente
  matan mutantes, en vez de asumir que la sola presencia de la prueba basta.

## 4. Aprendizajes sobre integración continua y automatización

- Un build en verde (`BUILD SUCCESS`) **no garantiza** que todas las
  pruebas se hayan ejecutado — `Skipped` no es lo mismo que `Passed`, y ese
  matiz casi pasa desapercibido con Testcontainers hasta que se investigó
  el porqué del salto silencioso (Defecto 02).
- La separación entre `mvn test` (rápido, para el ciclo de desarrollo) y
  `mvn verify` (completo, con Docker y HTTP real) es valiosa en la
  práctica: permite iterar rápido sin sacrificar la verificación completa
  antes de integrar.
- Fusionar los reportes de cobertura de Surefire y Failsafe
  (`jacoco:merge`) fue necesario para obtener una cifra de cobertura
  honesta — mirar los reportes por separado subestima gravemente la
  cobertura real de paquetes que solo ejercitan las pruebas `*IT`.
