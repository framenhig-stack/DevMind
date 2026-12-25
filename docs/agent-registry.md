# Registro de Agentes, Skills y Commands

Regla: un componente solo pasa a estado `PROBADO` cuando tiene archivo real, permisos tecnicos verificados y prueba documentada.

| Tipo | Nombre | Archivo | Modo / Alcance | Fase | Estado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Agent | `orchestrator` | `opencode/agents/orchestrator.md` | `primary` (`edit=deny, shell=ask`) | 2 | PROBADO (Fase 6 T5) |
| Agent | `explorer` | `opencode/agents/explorer.md` | `subagent` (`edit=deny, shell=ask, external_directory=deny`) | 2 | PROBADO (Fase 2 + T1) |
| Agent | `developer` | `opencode/agents/developer.md` | `all` (`edit=ask, shell=ask`) | 2 | PROBADO (Fase 6 T2/T3) |
| Agent | `auditor` | `opencode/agents/auditor.md` | `subagent` (`edit=deny, shell=ask, external_directory=deny`) | 2 | PROBADO (Fase 6 T1/T3) |
| Agent | `mentor` | `opencode/agents/mentor.md` | `primary` (`edit=deny, shell=ask, external_directory=deny`) | 2 | Configurado (T4 probado via `general`) |
| Command | `/research` | `opencode/commands/research.md` | Tech Research (RO) | 3 | Cargado v2.6.7 |
| Command | `/plan-project` | `opencode/commands/plan-project.md` | Project Planner (RO) | 3 | Cargado v2.6.7 |
| Command | `/test` | `opencode/commands/test.md` | Testing Engineer | 3 | PROBADO (Fase 6 T3) |
| Command | `/review-git` | `opencode/commands/review-git.md` | Git Workflow (RO, nunca push/commit) | 3 | PROBADO (Fase 6 T1) |
| Command | `/docs` | `opencode/commands/docs.md` | Documentation Agent | 3 | PROBADO (Fase 6 T1) |
| Skill | `frontend-design` | `opencode/skills/frontend-design/SKILL.md` | UI/UX, React/Vite/Tailwind, a11y | 3 | PROBADO (Fase 6 T2) |
| Skill | `product-analysis` | `opencode/skills/product-analysis/SKILL.md` | Producto, MVP, user stories | 4 | Cargado v2.6.7 |
| Skill | `api-design` | `opencode/skills/api-design/SKILL.md` | Contratos API, validacion, seguridad | 4 | PROBADO (Fase 6 T3) |
| Skill | `database-architecture` | `opencode/skills/database-architecture/SKILL.md` | SQL/NoSQL, indices, migraciones | 4 | PROBADO (Fase 6 T3) |
| Skill | `performance-accessibility` | `opencode/skills/performance-accessibility/SKILL.md` | Rendimiento y WCAG 2.2 | 4 | PROBADO (Fase 6 T2) |
| Skill | `ml-engineering` | `opencode/skills/ml-engineering/SKILL.md` | Pipelines ML, splits, baselines | 4 | Cargado v2.6.7 |
| Skill | `ai-systems` | `opencode/skills/ai-systems/SKILL.md` | RAG, agentes, evals, prompt injection | 4 | PROBADO (Fase 6 T5) |
| Skill | `cloud-architecture` | `opencode/skills/cloud-architecture/SKILL.md` | AWS/Azure, IAM, costes | 4 | Cargado v2.6.7 |
| Skill | `devops-engineering` | `opencode/skills/devops-engineering/SKILL.md` | CI/CD, Docker, IaC, observabilidad | 4 | Cargado v2.6.7 |
| Integracion | OpenBot (`DevMind Scout`) | `openbot/README.md` | sandbox (`D:\dev\devmind-sandbox`) | 5 | Aislado (handoff Markdown ADR-0002) |