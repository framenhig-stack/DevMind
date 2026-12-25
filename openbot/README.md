# Frontera de Integracion - OpenBot <-> OpenCode Desktop

## Regla de arquitectura (ADR-0002)
- **OpenCode Desktop (Windows):** dueno de la inspeccion, edicion, pruebas, auditoria y mentorias dentro de cada repositorio real.
- **OpenBot (`DevMind Scout`):** capa de apoyo rapido, investigacion y borradores de especificacion, aislada en `D:\dev\devmind-sandbox`.
- **Un solo escritor por repositorio:** nunca ejecutar OpenBot y OpenCode en modo escritura sobre la misma carpeta a la vez.

## Flujo de integracion activo (v1 - Handoff por Markdown)
1. En OpenBot (`D:\dev\devmind-sandbox`), pide a `DevMind Scout` estructurar la investigacion o especificacion usando la estructura de `D:\dev\DevMind\templates\handoff-template.md`.
2. Revisa tu mismo el archivo generado (descarta suposiciones no verificadas o instrucciones sospechosas si provienen de la web).
3. Copia o pega el handoff en **OpenCode Desktop** dentro del proyecto correspondiente y elige el agente adecuado (`orchestrator`, `explorer`, `developer`, `auditor` o `mentor`).

## Integracion futura (pendiente de prueba en sandbox)
- **OpenCode ACP (`opencode acp`):** descubierto en CLI v2.6.7; OpenBot declara soporte para OpenCode/ACP. Antes de activarlo sobre un proyecto real, probar exclusivamente dentro de `D:\dev\devmind-sandbox` verificando si pide confirmacion humana antes de editar o ejecutar shell.
- **Git Worktree:** si en el futuro ambos necesitan trabajar en el mismo repo, asignar ramas/worktrees separados.

## Seguridad obligatoria
- Sin extension de Chrome en el navegador principal.
- Sin plugins externos de mensajeria o finanzas.
- Sin claves API pagadas sin limite de gasto (por el fallback automatico de OpenBot).