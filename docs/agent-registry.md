# Registro de Agentes, Skills y Commands

Regla: un componente solo pasa a estado `PROBADO` cuando tiene archivo real, permisos tecnicos verificados y prueba documentada.

| Tipo | Nombre | Archivo | Modo / Alcance | Fase | Estado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Agent | `orchestrator` | `opencode/agents/orchestrator.md` | `primary` (`edit=deny, shell=ask`) | 2 | Configurado |
| Agent | `explorer` | `opencode/agents/explorer.md` | `subagent` (`edit=deny, shell=ask, external_directory=deny`) | 2 | PROBADO (RO v2.6.7) |
| Agent | `developer` | `opencode/agents/developer.md` | `all` (`edit=ask, shell=ask`) | 2 | Configurado |
| Agent | `auditor` | `opencode/agents/auditor.md` | `subagent` (`edit=deny, shell=ask, external_directory=deny`) | 2 | Configurado |
| Agent | `mentor` | `opencode/agents/mentor.md` | `primary` (`edit=deny, shell=ask, external_directory=deny`) | 2 | Configurado |
| Command | `/research` | `opencode/commands/research.md` | Tech Research (RO) | 3 | Creado (pendiente verificar carga v2.6.7) |
| Command | `/plan-project` | `opencode/commands/plan-project.md` | Project Planner (RO) | 3 | Creado (pendiente verificar carga v2.6.7) |
| Command | `/test` | `opencode/commands/test.md` | Testing Engineer | 3 | Creado (pendiente verificar carga v2.6.7) |
| Command | `/review-git` | `opencode/commands/review-git.md` | Git Workflow (RO, nunca push/commit) | 3 | Creado (pendiente verificar carga v2.6.7) |
| Command | `/docs` | `opencode/commands/docs.md` | Documentation Agent | 3 | Creado (pendiente verificar carga v2.6.7) |
| Skill | `frontend-design` | `opencode/skills/frontend-design/SKILL.md` | UI/UX, React/Vite/Tailwind, a11y | 3 | Creado (pendiente verificar carga v2.6.7) |
| Integracion | OpenCode ACP hacia OpenBot | via `opencode acp` | protocolo | 5 | Detectado en CLI v2.6.7 (sin activar) |
| Integracion | OpenBot (`DevMind Scout`) | `openbot/README.md` | sandbox (`D:\dev\devmind-sandbox`) | 0/5 | Aislado |