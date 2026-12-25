# Registro de Agentes, Skills y Commands

Regla: un componente solo pasa a estado `PROBADO` cuando tiene archivo real, permisos tecnicos verificados y prueba documentada.

| Tipo | Nombre | Archivo | Modo | Fase | Estado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Agent | `orchestrator` | `opencode/agents/orchestrator.md` | `primary` | 2 | Creado (pendiente enlazar y probar en 2.6.7) |
| Agent | `explorer` | `opencode/agents/explorer.md` | `subagent` | 2 | Creado (pendiente enlazar y probar en 2.6.7) |
| Agent | `developer` | `opencode/agents/developer.md` | `all` | 2 | Creado (pendiente enlazar y probar en 2.6.7) |
| Agent | `auditor` | `opencode/agents/auditor.md` | `subagent` | 2 | Creado (pendiente enlazar y probar en 2.6.7) |
| Agent | `mentor` | `opencode/agents/mentor.md` | `primary` | 2 | Creado (pendiente enlazar y probar en 2.6.7) |
| Integracion | OpenCode ACP hacia OpenBot | via `opencode acp` | protocolo | 5 | Descubierto en `--help` 2.6.7 (sin activar) |
| Integracion | OpenBot (`DevMind Scout`) | `openbot/README.md` | sandbox | 0/5 | Aislado en `D:\dev\devmind-sandbox` |