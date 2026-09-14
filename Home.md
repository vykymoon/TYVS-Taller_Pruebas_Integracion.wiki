# Registraduría — Taller de Pruebas de Integración y Sistema

## Descripción del dominio

Este proyecto simula el sistema de registro de votantes de una Registraduría.
Recibe los datos de una persona (nombre, identificación, edad, género, estado
vital) y determina si puede registrarse como votante, aplicando las siguientes
reglas de negocio:

- La persona debe estar viva.
- La edad debe ser un valor posible (0–120 años); fuera de ese rango se
  considera un dato inválido, no una regla de negocio.
- La persona debe ser mayor de edad (≥18 años) para poder votar.
- No pueden existir dos registros con el mismo identificador (duplicados).

## Propósito del taller

El objetivo no es construir el sistema desde cero, sino **verificarlo con
distintos niveles de prueba**: unitarias con mocks, integración contra bases
de datos reales (H2 y PostgreSQL vía Testcontainers), contract testing entre
servicios (Pact) y pruebas de sistema de extremo a extremo por HTTP.

## Integrantes

- Victor Andres Luna 

## Enlaces rápidos

- [Repositorio en GitHub](https://github.com/TU-USUARIO/TYVS-Taller_Pruebas_Integracion)
- [Tipos de Pruebas](../../wiki/Tipos-de-Pruebas)
- [Arquitectura Limpia](../../wiki/Arquitectura-Limpia)
- [Pruebas de Integración](../../wiki/Pruebas-de-Integracion)
- [Pruebas con Mockito](../../wiki/Pruebas-con-Mockito)
- [Pruebas de Sistema (HTTP)](../../wiki/Pruebas-de-Sistema)
- [Testcontainers](../../wiki/Testcontainers)
- [Contract Testing (Pact)](../../wiki/Contract-Testing)
- [Resultados de Cobertura](../../wiki/Resultados)
- [Conclusiones Técnicas](../../wiki/Conclusiones)