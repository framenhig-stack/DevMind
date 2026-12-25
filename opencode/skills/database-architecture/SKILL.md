---
name: database-architecture
description: Disena y audita modelos de datos, eleccion entre SQL y NoSQL, normalizacion, relaciones, claves, indices, rendimiento de consultas, transacciones y migraciones seguras.
---

# Skill: Database Architecture

## Checklist de diseno y revision
1. **Eleccion del motor:** justifica SQL (relaciones fuertes, transacciones ACID, consultas ad-hoc) vs NoSQL (patrones de acceso conocidos, esquema flexible o escala especifica). No elijas NoSQL por moda.
2. **Integridad del modelo:** claves primarias/foraneas, restricciones `NOT NULL`, `UNIQUE`, `CHECK` y manejo explicito de zonas horarias (UTC).
3. **Consultas e indices:** revisa patrones de lectura/escritura reales; detecta consultas N+1, `SELECT *` innecesarios, filtros sin indice y orden correcto en indices compuestos.
4. **Transacciones y concurrencia:** protege operaciones multi-tabla e invariantes de negocio contra condiciones de carrera.
5. **Migraciones y evolucion:** prefiere cambios aditivos y reversibles (expand-and-contract); nunca propongas borrar columnas/tablas ni reseteos destructivos sin respaldo y aprobacion explicita.
6. **Seguridad:** exclusivamente consultas parametrizadas (prevencion de inyeccion SQL) y separacion de credenciales por entorno.

## Limites
- No ejecutes migraciones ni comandos destructivos (`DROP`, `TRUNCATE`, `DELETE` masivo) sin aprobacion humana explicita.
- No afirmes ganancias de rendimiento sin `EXPLAIN` o mediciones reales.