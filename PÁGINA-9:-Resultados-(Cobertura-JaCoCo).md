# Resultados de Cobertura de Pruebas

## Metodología

Se generan tres reportes de JaCoCo:

- `target/site/jacoco/index.html` → solo pruebas unitarias (Surefire).
- `target/site/jacoco-it/index.html` → solo pruebas de integración (Failsafe).
- `target/site/jacoco-merged/index.html` → **reporte combinado real**,
  fusionando ambos archivos `.exec` mediante el goal `jacoco:merge`
  configurado en el `pom.xml`. Este es el que se compara contra el umbral
  exigido por la rúbrica.

## Cobertura global combinada

**91% de instrucciones cubiertas** (51 de 578 sin cubrir), **70% de ramas
cubiertas** (7 de 24 sin cubrir).

[PEGAR CAPTURA AQUÍ: tabla completa de jacoco-merged/index.html]

## Cobertura por paquete relevante para la rúbrica

| Paquete | Cobertura | Cumple ≥70% |
|---|---|---|
| `application.usecase` | 100% | ✅ |
| `delivery.rest` | 80% | ✅ |
| `certificados` | 100% | ✅ |
| `domain.model` | 96% | ✅ |
| `infrastructure.persistence` | 91% (instrucciones) / 12% (ramas) | ✅ instrucciones, ⚠️ ramas |
| `domain.model.rq` | 67% | — |
| `registry` (raíz) | 37% | — |
| `config` | 100% | ✅ |

## Clases con cobertura de ramas más baja: por qué

El paquete `infrastructure.persistence` tiene una cobertura de instrucciones
alta (91%) pero de **ramas** baja (12%). Esto corresponde principalmente a
rutas de manejo de excepciones SQL (fallos de conexión, violaciones de
constraint específicas del driver JDBC) que son difíciles de reproducir de
forma determinística con H2 o con un contenedor real de PostgreSQL en
pruebas automatizadas, sin recurrir a mockear directamente el driver JDBC
— algo que rompería el propósito de esas pruebas como pruebas de
integración reales.

La clase `RegistryApplication` (el punto de entrada `main`) no está
incluida en el análisis de cobertura de forma significativa porque es
código de arranque de Spring Boot, no lógica de negocio.

## Evidencia

<img width="1918" height="337" alt="image" src="https://github.com/user-attachments/assets/5cd601fc-e5a6-40a7-8e9f-17bf44930d02" />

<img width="1355" height="317" alt="image" src="https://github.com/user-attachments/assets/958e46ba-0ed8-401f-8ae7-fa246563f7d9" />


<img width="1916" height="335" alt="image" src="https://github.com/user-attachments/assets/15accff9-38ed-4838-b326-dbd3149e791a" />
