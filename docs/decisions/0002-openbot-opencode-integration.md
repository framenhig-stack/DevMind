# ADR-0002: Integracion OpenBot + OpenCode Desktop mediante Handoff Markdown

- **Fecha:** 2026-12-25
- **Estado:** Aceptado (Fase 5)

## Contexto
OpenCode Desktop v2.6.7 es la interfaz preferida para trabajar sobre repositorios con permisos diferenciados por agente (`edit=deny`, `shell=ask`). OpenBot (`openbot.run`) permite orquestar agentes y declara soporte para OpenCode/ACP, pero su propia FAQ advierte que los agentes pueden leer/editar archivos, ejecutar comandos y usar red/navegador sin preguntar cada vez.

## Decision
1. Adoptar **handoff estructurado por Markdown** (`templates/handoff-template.md`) como integracion principal v1 entre `DevMind Scout` (OpenBot, en `D:\dev\devmind-sandbox`) y OpenCode Desktop (repos reales).
2. Mantener **MCP bajo demanda**: solo conectar servidores verificados cuando exista una friccion real (ej. documentacion oficial actualizada), priorizando permisos de solo lectura.
3. Posponer la conexion directa OpenBot -> OpenCode (`acp`) hasta auditar su comportamiento de confirmacion de permisos en el sandbox.

## Consecuencias
- Cero riesgo de escritura concurrente ni perdida de control visual en Windows.
- Los planes y decisiones pasan por revision humana antes de entrar a un repo real (`CALIBRA`, `Argon4`, cursos).
- Trade-off: un paso manual corto (copiar el brief validado) a cambio de seguridad y trazabilidad total.