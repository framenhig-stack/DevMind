# Registro de Agentes, Skills y Commands

Regla: un componente solo pasa a estado `PROBADO` cuando tiene archivo real, permisos tecnicos verificados y prueba documentada.

| Tipo | Nombre | Archivo | Modo | Permisos clave | Fase | Estado |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| Agent | `orchestrator` | `opencode/agents/orchestrator.md` | `primary` | `edit=deny, shell=ask` | 2 | Configurado (pendiente test flujo) |
| Agent | `explorer` | `opencode/agents/explorer.md` | `subagent` | `edit=deny, shell=ask, external_directory=deny` | 2 | PROBADO (RO verificado v2.6.7) |
| Agent | `developer` | `opencode/agents/developer.md` | `all` | `edit=ask, shell=ask` | 2 | Configurado (pendiente test sandbox) |
| Agent | `auditor` | `opencode/agents/auditor.md` | `subagent` | `edit=deny, shell=ask, external_directory=deny` | 2 | Configurado (pendiente test repo) |
| Agent | `mentor` | `opencode/agents/mentor.md` | `primary` | `edit=deny, shell=ask, external_directory=deny` | 2 | Configurado (pendiente test estudio) |
| Integracion | OpenCode ACP hacia OpenBot | via `opencode acp` | protocolo | por definir | 5 | Detectado en CLI v2.6.7 (sin activar) |
| Integracion | OpenBot (`DevMind Scout`) | `openbot/README.md` | sandbox | solo `D:\dev\devmind-sandbox` | 0/5 | Aislado |