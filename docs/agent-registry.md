# Registro de Agentes, Skills y Commands

Regla: un componente solo pasa a estado `PROBADO` cuando tiene archivo real, permisos verificados y prueba documentada.

| Tipo | Nombre | Fase | Estado | Permisos |
| :--- | :--- | :---: | :---: | :--- |
| Agent | `orchestrator` | 2 | Pendiente | Coordinación |
| Agent | `explorer` | 2 | Pendiente | Solo lectura |
| Agent | `developer` | 2 | Pendiente | Lectura/escritura controlada |
| Agent | `auditor` | 2 | Pendiente | Solo lectura crítica |
| Agent | `mentor` | 2 | Pendiente | Solo lectura (Learning Mode) |
| Integración | OpenBot (sandbox) | 5 | En evaluación | Aislado en `C:\dev\devmind-sandbox` |
