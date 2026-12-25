# ADR-0001: Arquitectura de 5 Core Agents en lugar de 19 agentes

- **Fecha:** 2026-12-25
- **Estado:** Aceptado (Fase 2)

## Contexto
El catalogo objetivo de DevMind contempla 19 especialidades. Crear 19 agentes separados desde el inicio aumenta el costo de tokens, degrada el enrutamiento del orquestador y duplica instrucciones de seguridad.

## Decision
Implementar unicamente **5 Core Agents** definidos por frontera de permisos y modo de ejecucion:
1. `orchestrator` (`primary`): coordinacion y delegacion.
2. `explorer` (`subagent`, RO): comprension de repositorios.
3. `developer` (`all`, RW controlado): implementacion y pruebas.
4. `auditor` (`subagent`, RO): auditoria con evidencias.
5. `mentor` (`primary`, RO): Learning Mode e integridad academica.

Los 14 roles restantes se modelaran en Fases 3 y 4 como **Skills** y **Commands**.

## Consecuencias
- Menor friccion y menos errores de enrutamiento desde el dia 1.
- Frontera clara entre agentes que leen y agentes que escriben.
- Mas facil auditar permisos reales cuando se genere `opencode.json` para OpenCode v2.6.7.