# DevMind — Política de Seguridad y Permisos (v0.1)

## 1. Principios
1. **Mínimo privilegio técnico:** no basta pedir restricciones en Markdown; se aplican mediante permisos de herramienta y aislamiento de carpetas.
2. **Un solo escritor por repositorio:** nunca ejecutar OpenCode y OpenBot simultáneamente en modo escritura sobre el mismo working tree.
3. **Separación de dominios:** `DevMind`, proyectos personales (`CALIBRA`, `Argon4`), cursos universitarios y el sandbox de pruebas viven en carpetas/repositorios distintos.
4. **Control humano en acciones irreversibles:** aprobación explícita obligatoria para `git push`, `force push`, `merge`, `rebase`, borrado recursivo, migraciones destructivas, instalaciones de paquetes, cambios de infraestructura cloud y despliegues.

## 2. Permisos objetivo por rol (Core Agents)
| Agente | Lectura repo | Escritura repo | Shell | Red / MCP |
| :--- | :---: | :---: | :---: | :---: |
| `orchestrator` | Sí | No (delega) | No | Solo bajo demanda |
| `explorer` | Sí | No | Solo comandos RO seguros | No |
| `auditor` | Sí | No | Solo lint/test RO | No |
| `mentor` | Sí | No por defecto | No | No |
| `developer` | Sí | Sí (con revisión) | Build/test; confirmación para install/git remoto | No por defecto |

## 3. Reglas específicas para OpenBot
- No conceder acceso a `C:\Users\TU_USUARIO`, Escritorio, Descargas ni carpetas sincronizadas con OneDrive.
- No instalar la extensión de Chrome en el navegador principal con sesiones activas.
- No habilitar plugins con acceso a mensajería, cuentas de terceros ni operaciones financieras (ej. crypto/wallets) dentro del flujo de desarrollo.
- Solo vincular proveedores de IA con límites de gasto o cuota controlada, debido al fallback automático entre proveedores.
- Tener en cuenta la licencia **PolyForm Noncommercial 1.0.0** de OpenBot: válida para estudio y proyectos personales, no para uso comercial sin licencia.

## 4. Gestión de secretos
- Ninguna API key se guarda en `DevMind/` ni en archivos versionados.
- Variables sensibles viven en el entorno del sistema o almacén local de credenciales fuera de Git.
- Cualquier archivo `.env`, `*.pem`, `*.key` o carpeta `~/.aws` / `~/.ssh` está estrictamente fuera del alcance de los agentes.
