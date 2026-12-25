# DevMind

Ecosistema personal modular de agentes de IA para ingeniería de software, AI/ML y aprendizaje universitario (PUCP).

## Qué ES y qué NO ES este repositorio
- **SÍ es:** el *control plane* versionado (instrucciones globales, políticas de seguridad, plantillas, registro de agentes, ADRs y futura configuración de OpenCode).
- **NO es:** contenedor de código fuente de proyectos (`CALIBRA`, `Argon4` o cursos viven en sus propios repositorios independientes).

## Arquitectura v0.1
- **OpenCode:** motor principal de ingeniería dentro de cada repositorio.
- **OpenBot:** capa opcional de coordinación/workspace (aislada en `C:\dev\devmind-sandbox` durante pruebas).
- **Regla de oro:** un solo escritor activo por repositorio a la vez.

## Estado actual
- [x] Fase 1: Foundation (estructura, gobernanza y seguridad base)
- [ ] Fase 2: Core Agents en OpenCode (`orchestrator`, `explorer`, `developer`, `auditor`, `mentor`)
- [ ] Fase 3: Commands y Skills de productividad
- [ ] Fase 4: Skills de especialización (ML, AI Systems, Cloud, DB, API, UI/UX)
- [ ] Fase 5: Integración controlada OpenCode + OpenBot y MCP
