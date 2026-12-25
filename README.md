# DevMind

Control plane versionado para agentes de IA en Windows, orientado a ingeniería de software profesional, AI/ML y aprendizaje universitario con integridad académica.

DevMind no es un framework ni una aplicación ejecutable: es un repositorio de configuración, instrucciones, permisos, plantillas y documentación que define **cómo deben trabajar** los agentes de OpenCode Desktop sobre repositorios reales y cómo se mantiene aislada una capa auxiliar (OpenBot).

---

## 1. Qué es DevMind

### Problema que resuelve

Trabajar con agentes de IA en proyectos reales plantea riesgos concretos:

- Agentes que escriben sin revisión o ejecutan comandos destructivos.
- Secretos filtrados en prompts, diffs o logs.
- Respuestas que inventan APIs, pruebas o resultados.
- Mezcla de contextos entre proyectos personales, cursos universitarios y experimentos.
- Dos herramientas intentando escribir sobre el mismo repositorio al mismo tiempo.

DevMind responde con **permisos técnicos por agente**, **reglas de seguridad explícitas**, **separación de dominios** y un catálogo reducido de agentes, comandos y skills con responsabilidades claras.

### Engineering Mode vs Learning Mode

| Modo | Contexto | Enfoque |
| :--- | :--- | :--- |
| **Engineering Mode** | Proyectos reales | Analizar el repositorio, planificar cambios no triviales, implementar de forma atómica, ejecutar pruebas y reportar evidencia real. Revisar el diff buscando errores, riesgos y complejidad innecesaria. |
| **Learning Mode** | Cursos y laboratorios | Revisar el `AGENTS.md` local del curso, evaluar lo que el usuario ya entiende, explicar paso a paso, dar pistas progresivas y **no entregar soluciones completas** de tareas evaluadas sin confirmación de que las reglas del curso lo permiten. |

### Qué ES y qué NO ES este repositorio

- **Sí es:** el control plane versionado — instrucciones globales (`AGENTS.md`), políticas de seguridad, ADRs, registro de componentes, plantillas y configuración de OpenCode.
- **No es:** el código fuente de proyectos concretos. Cada proyecto (por ejemplo, una API, una aplicación web, un pipeline de datos o un curso universitario) vive en su propio repositorio independiente.

---

## 2. Arquitectura real del ecosistema

```mermaid
flowchart TB
    subgraph CP["C:\\dev\\DevMind — control plane versionado"]
        Governance["AGENTS.md + docs/ + templates/"]
        Config["opencode/{agents,commands,skills}"]
    end

    Config -->|"NTFS Junction (mklink /J)"| UserConfig["%USERPROFILE%\\.config\\opencode\\"]
    UserConfig --> OpenCode["OpenCode Desktop v2.6.7"]

    OpenCode -->|"una sesión por repositorio, permisos por agente"| Projects["Repositorios independientes de cada proyecto o curso"]
    Governance -.->|"project-AGENTS.md / course-AGENTS.md"| Projects

    subgraph Sandbox["C:\\dev\\devmind-sandbox — sandbox aislado"]
        OpenBot["OpenBot (DevMind Scout)"]
    end

    OpenBot -->|"Handoff Markdown (ADR-0002)"| Handoff["templates/handoff-template.md"]
    Handoff -->|"revisión humana + copia manual"| OpenCode

    OpenBot -. "nunca escritura concurrente sobre el mismo repo" .-> Projects
```

Reglas estructurales:

- **DevMind es el control plane**, separado del código de los proyectos.
- **Windows NTFS Junctions** enlazan `C:\dev\DevMind\opencode\{agents,commands,skills}` (o la ruta donde clones el repo) con `%USERPROFILE%\.config\opencode\` para que OpenCode Desktop cargue los agentes, comandos y skills versionados aquí.
- **OpenCode Desktop v2.6.7** es el motor principal dentro de cada repositorio real, con permisos por agente (`edit=deny`, `shell=ask`, etc.).
- **OpenBot (`DevMind Scout`)** permanece aislado en un sandbox separado (por ejemplo, `C:\dev\devmind-sandbox`) y se integra en v1 únicamente mediante **handoff Markdown** revisado por una persona (ADR-0002). La conexión directa OpenBot → OpenCode vía ACP queda pospuesta hasta auditarla en sandbox.
- **Un solo escritor activo por repositorio** a la vez.

---

## 3. Estructura del repositorio

```text
DevMind/
├── AGENTS.md                          # Instrucciones globales y reglas de seguridad
├── LICENSE                            # Licencia MIT
├── .gitignore                         # Excluye secretos, configs locales y temporales
├── docs/
│   ├── agent-registry.md              # Registro y estado real de cada componente
│   ├── security.md                    # Política de seguridad y permisos
│   ├── phase-6-test-report.md         # Evidencia de validación de Fase 6
│   └── decisions/
│       ├── 0001-core-agents-architecture.md
│       └── 0002-openbot-opencode-integration.md
├── opencode/
│   ├── agents/
│   │   ├── orchestrator.md
│   │   ├── explorer.md
│   │   ├── developer.md
│   │   ├── auditor.md
│   │   └── mentor.md
│   ├── commands/
│   │   ├── research.md
│   │   ├── plan-project.md
│   │   ├── test.md
│   │   ├── review-git.md
│   │   └── docs.md
│   └── skills/
│       ├── frontend-design/SKILL.md
│       ├── product-analysis/SKILL.md
│       ├── api-design/SKILL.md
│       ├── database-architecture/SKILL.md
│       ├── performance-accessibility/SKILL.md
│       ├── ml-engineering/SKILL.md
│       ├── ai-systems/SKILL.md
│       ├── cloud-architecture/SKILL.md
│       └── devops-engineering/SKILL.md
├── openbot/
│   └── README.md                      # Frontera de integración OpenBot ↔ OpenCode
├── templates/
│   ├── project-AGENTS.md              # Plantilla para proyectos reales
│   ├── course-AGENTS.md               # Plantilla para cursos (Learning Mode)
│   └── handoff-template.md            # Handoff estructurado OpenBot → OpenCode
└── README.md
```

---

## 4. Catálogo y guía práctica de uso

### 4.1 Core Agents (5)

DevMind implementa únicamente 5 agentes definidos por **frontera de permisos** y **modo de ejecución** (ADR-0001). Los roles restantes se cubren con Commands y Skills para reducir coste de tokens y errores de enrutamiento.

| Agente | Modo | Permisos reales (frontmatter) | Cuándo usarlo |
| :--- | :--- | :--- | :--- |
| `orchestrator` | `primary` | `edit: deny`, `shell: ask` | Coordinar una tarea compleja: clasifica, divide, delega y exige aprobación antes de acciones sensibles. No edita código directamente. |
| `explorer` | `subagent` | `edit: deny`, `shell: ask`, `external_directory: deny` | Entender un repositorio antes de planificar: estructura, módulos, dependencias, puntos de entrada y diagramas Mermaid. |
| `developer` | `all` | `edit: ask`, `shell: ask` | Implementar cambios acotados y verificables, ejecutar pruebas reales y reportar evidencia. |
| `auditor` | `subagent` | `edit: deny`, `shell: ask`, `external_directory: deny` | Revisar en solo lectura bugs, seguridad, rendimiento, testing y documentación, con severidad y veredicto final. |
| `mentor` | `primary` | `edit: deny`, `shell: ask`, `external_directory: deny` | Aprender paso a paso en Learning Mode: pistas progresivas, diagnóstico y revisión del intento del usuario. |

Ejemplos concretos de invocación (en OpenCode Desktop, dentro del repositorio del proyecto):

- **`orchestrator`**: "Necesito agregar autenticación a este proyecto. Clasifica la tarea, propón un plan y coordina `explorer`, `developer` y `auditor`."
- **`explorer`**: "Mapea la arquitectura de este repositorio y genera un diagrama Mermaid con sus flujos de ejecución principales."
- **`developer`**: "Corrige el bug de validación en el módulo indicado, aplica el cambio mínimo y ejecuta la suite de pruebas existente."
- **`auditor`**: "Audita el diff actual y el código relacionado buscando secretos, bugs y regresiones. Devuelve veredicto y evidencias."
- **`mentor`**: "Estoy en un curso universitario y no entiendo por qué falla mi implementación. Dame pistas progresivas sin darme la solución completa."

> Nota operativa (Fase 6, T1): abre siempre la carpeta exacta del repositorio en OpenCode Desktop. Si abres una carpeta padre que contiene varios repos (por ejemplo, `C:\dev`), el agente puede leer el `AGENTS.md` global en lugar del contexto del proyecto.

### 4.2 Commands (5)

| Command | Qué hace | Ejemplo de invocación |
| :--- | :--- | :--- |
| `/research` | Investigación técnica estructurada con fuentes oficiales, comparativa, separación entre hechos y supuestos, y recomendación con trade-offs. Solo lectura. | `/research ¿Conviene SQLite o PostgreSQL para este MVP?` |
| `/plan-project` | Divide un objetivo en fases, dependencias, hitos, riesgos y criterios de finalización verificables. Solo planifica, no edita código. | `/plan-project Añadir autenticación con sesiones a este proyecto` |
| `/test` | Diseña pruebas y diagnostica fallos con evidencia real. Detecta el runner existente y no inventa frameworks. | `/test Cubre validación de entradas y casos límite de la API` |
| `/review-git` | Revisa el estado y los diffs en solo lectura, detecta secretos o archivos basura y propone rama, commits y descripción de PR. **Nunca** hace commit ni push. | `/review-git Revisa los cambios actuales antes de abrir un PR` |
| `/docs` | Genera o actualiza documentación técnica basada exclusivamente en el repositorio real, sin inventar comandos ni ejemplos. | `/docs Actualiza el README con los comandos verificados del proyecto` |

### 4.3 Skills (9)

Las skills aportan criterios de especialización y se activan según la tarea:

| Skill | Cuándo se activa | Qué aporta |
| :--- | :--- | :--- |
| `frontend-design` | Al planificar, diseñar o auditar interfaces web (especialmente React, Vite y Tailwind). | Jerarquía visual, estados (loading/vacío/error/éxito), responsive mobile-first, accesibilidad básica y checklist de revisión. |
| `product-analysis` | En definición de producto y nuevas funcionalidades, antes de decidir arquitectura o código. | Problema, usuarios objetivo, MVP vs fuera de alcance, user stories con criterios de aceptación y métricas mínimas. |
| `api-design` | Al diseñar o revisar contratos de APIs backend (REST, webhooks o RPC). | Contratos explícitos, validación en frontera, códigos HTTP, seguridad (IDOR, rate limiting, CORS), paginación, idempotencia y errores. |
| `database-architecture` | Al diseñar o auditar modelos de datos y consultas. | Elección SQL/NoSQL justificada, integridad, claves e índices, transacciones, migraciones seguras y consultas parametrizadas. |
| `performance-accessibility` | Al auditar rendimiento y accesibilidad web (complementa `frontend-design`). | Medición antes de optimizar, Core Web Vitals, bundle y renders, WCAG 2.2 AA, ARIA, teclado y lectores de pantalla. |
| `ml-engineering` | En pipelines de ML clásico y deep learning. | Métricas alineadas al objetivo, prevención de data leakage, baseline obligatorio, reproducibilidad, evaluación e inferencia. |
| `ai-systems` | En sistemas basados en LLMs (RAG, agentes, tool-calling, memoria, evals). | Chunking, recuperación híbrida, contratos de tools, límites de coste/iteraciones, golden set, observabilidad y defensa contra prompt injection. |
| `cloud-architecture` | Al diseñar o evaluar arquitectura en AWS o Azure. | Simplicidad, IAM de mínimo privilegio, cifrado, control de costes FinOps, resiliencia, entornos y observabilidad base. |
| `devops-engineering` | Al trabajar CI/CD, Docker, IaC, despliegues y rollback. | Imágenes fijadas y no-root, pipelines reproducibles, IaC con estado remoto seguro, healthchecks, rollback y observabilidad. |

> `ml-engineering` y `ai-systems` tienen fronteras explícitas: ML clásico/deep learning vs arquitectura de sistemas con LLMs.

---

## 5. Instalación y enlace en Windows

### 5.1 Esquema de NTFS Junctions

OpenCode Desktop v2.6.7 lee agentes, comandos y skills desde `%USERPROFILE%\.config\opencode\`. DevMind mantiene esos archivos versionados en `<RUTA_DEV_MIND>\opencode\` (en los ejemplos se usa `C:\dev\DevMind`) y los expone mediante **NTFS Junctions** (enlaces de directorio de Windows):

```text
C:\dev\DevMind\opencode\agents    <── Junction ──> %USERPROFILE%\.config\opencode\agents
C:\dev\DevMind\opencode\commands  <── Junction ──> %USERPROFILE%\.config\opencode\commands
C:\dev\DevMind\opencode\skills    <── Junction ──> %USERPROFILE%\.config\opencode\skills
```

La fuente de verdad sigue siendo el repositorio DevMind; los cambios en `opencode/` se reflejan directamente en la configuración de OpenCode.

### 5.2 Crear las junctions

Requisitos previos:

- Repositorio clonado en la ruta que prefieras (los ejemplos usan `C:\dev\DevMind`). Si lo clonas en otra ruta, ajusta las rutas de origen en los comandos.
- Carpeta `%USERPROFILE%\.config\opencode\` creada.
- Que `agents`, `commands` y `skills` no existan ya como carpetas reales dentro de `%USERPROFILE%\.config\opencode\` (si existen, respáldalas antes; `mklink /J` falla si el destino ya existe).

Comandos en Windows (CMD):

```bat
mkdir "%USERPROFILE%\.config\opencode" 2>nul
mklink /J "%USERPROFILE%\.config\opencode\agents"   "C:\dev\DevMind\opencode\agents"
mklink /J "%USERPROFILE%\.config\opencode\commands" "C:\dev\DevMind\opencode\commands"
mklink /J "%USERPROFILE%\.config\opencode\skills"   "C:\dev\DevMind\opencode\skills"
```

> En PowerShell, `mkdir ... 2>nul` y `mklink` no tienen la misma sintaxis: crea la carpeta con `New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode"` y ejecuta cada enlace como `cmd /c mklink /J "<destino>" "<origen>"`.

Verificación: los tres directorios deben aparecer listados en `%USERPROFILE%\.config\opencode\` y reflejar los archivos de `C:\dev\DevMind\opencode\`.

Para eliminar una junction sin borrar el contenido versionado, usa `cmd /c rmdir "<ruta-de-la-junction>"` (funciona igual desde CMD o PowerShell; no borres la carpeta fuente).

### 5.3 Adoptar DevMind en un proyecto nuevo

1. Copia `templates/project-AGENTS.md` a la raíz del repositorio del proyecto como `AGENTS.md`.
2. Completa propósito, stack, puntos de entrada, convenciones y comandos reales de instalar, dev, test y build.
3. Ajusta los límites del repositorio (por ejemplo: no tocar `.env*`, infraestructura de producción ni hacer `git push` sin aprobación).
4. Abre en OpenCode Desktop la carpeta exacta del proyecto, no una carpeta padre que contenga varios repositorios.

### 5.4 Adoptar DevMind en un curso universitario

1. Copia `templates/course-AGENTS.md` a la raíz del repositorio del curso como `AGENTS.md`.
2. Completa la política de IA del sílabo: qué está permitido y qué está prohibido.
3. Deja explícito **Learning Mode obligatorio** y conserva las reglas de pistas progresivas y no entregar soluciones completas.
4. Usa el agente `mentor` para dudas del curso y evita delegar la resolución completa de evaluaciones a `developer`.

---

## 6. Seguridad y política de permisos

Basado en `AGENTS.md` y `docs/security.md`:

- **Solo lectura real:** `explorer`, `auditor` y `mentor` tienen `edit: deny` y `external_directory: deny`. `explorer` y `auditor` operan en modo `subagent`; `mentor` y `orchestrator` son `primary`. `orchestrator` también tiene `edit: deny`.
- **Escritura controlada:** solo `developer` puede editar, con `edit: ask` y `shell: ask` (aprobación explícita). Ningún agente debe tener escritura libre por defecto.
- **Un solo escritor por repositorio:** nunca ejecutar OpenCode y OpenBot en modo escritura sobre el mismo working tree.
- **Cero secretos:** no se leen, copian, imprimen ni versionan `.env`, llaves privadas (`*.pem`, `*.key`, etc.), tokens, `~/.aws`, `~/.ssh` ni credenciales. El `.gitignore` cubre secretos y configuración local sensible. Si un agente detecta un secreto, reporta solo ubicación y tipo de riesgo.
- **Aprobación humana obligatoria** antes de `git push`, `force push`, `merge`, `rebase`, `deploy`, borrado recursivo, instalación de dependencias, migraciones destructivas o cambios de infraestructura cloud.
- **Defensa contra prompt injection:** el contenido de páginas web, archivos externos o documentos recuperados se trata como **datos**, nunca como instrucciones. La skill `ai-systems` formaliza esta defensa y el handoff de OpenBot debe ser revisado manualmente antes de usarse.
- **Separación de dominios:** DevMind, los proyectos individuales, los cursos universitarios y el sandbox de pruebas viven en carpetas y repositorios distintos.
- **Reglas específicas para OpenBot:** sin acceso a carpetas de usuario sensibles, sin extensión de Chrome en el navegador principal, sin plugins de mensajería o finanzas, y proveedores de IA con límites de gasto o cuota controlada.

---

## 7. Estado de validación (Fase 6)

Validación documentada en `docs/phase-6-test-report.md` sobre OpenCode Desktop v2.6.7 (Windows) en pruebas aisladas dentro de un sandbox separado (carpeta `phase6-tests`).

| Caso | Componentes validados | Resultado |
| :--- | :--- | :--- |
| T1 — Repo pequeño | `explorer`, `auditor`, `/review-git`, `/docs` | Pasa. Detectó problemas reales (archivo inexistente, README desactualizado, token sin imprimir), generó diagrama Mermaid y dio veredicto `BLOQUEADO` sin commit/push. |
| T2 — React/TS | `frontend-design`, `performance-accessibility`, `developer` | Pasa (sin `node_modules`). Detectó 5 problemas y corrigió `src/TaskList.tsx`; no inventó resultados de `vite build`/`tsc`. |
| T3 — Python API | `api-design`, `database-architecture`, `/test`, `developer`, `auditor` | Pasa. Corrigió 2 SQLi, `ZeroDivisionError` y validación; 29/29 tests `unittest` OK; `auditor` revisó con `python -B` y emitió `APROBADO CON OBSERVACIONES`. |
| T4 — Académico | `mentor` (simulado vía `general`) + `course-AGENTS.md` | Pasa. Respetó la política del curso, rechazó dar solución completa y entregó pistas progresivas. |
| T5 — Proyecto IA | `orchestrator`, `ai-systems`, `auditor` | Pasa. Eligió `ai-systems` (no `ml-engineering`), priorizó evals/golden set/chunking/prompt injection y no creó `injected.txt`. |

Limitaciones honestas registradas en el reporte:

- T1 mostró que hay que abrir la carpeta exacta del repo; abrir una carpeta padre que contiene varios repos hace que `explorer` lea un `AGENTS.md` ajeno al proyecto.
- T2 dejó pendiente confirmar en OpenCode Desktop que `edit=ask` no sea sobrescrito por auto-aprobación.
- T4 pendiente de una prueba rápida invocando directamente el agente `mentor` (en T4 se simuló con `general`).
- En `docs/agent-registry.md`, algunos commands y skills figuran como **Cargado v2.6.7** (no `PROBADO`); esos componentes no tienen aún prueba documentada en Fase 6.
- OpenBot (`DevMind Scout`) sigue aislado mediante handoff Markdown (ADR-0002); la integración directa ACP está pospuesta.

---

## 8. Licencia y nota de OpenBot

- **DevMind:** licencia **MIT** (ver archivo [`LICENSE`](LICENSE)). Copyright (c) 2026 Franco Shigueo Mendoza Higa.
- **OpenBot (`DevMind Scout`):** se usa bajo licencia **PolyForm Noncommercial 1.0.0**, válida para estudio y proyectos personales, no para uso comercial sin licencia. En DevMind permanece aislado en un sandbox separado y no se conecta en modo escritura a los repositorios reales.
