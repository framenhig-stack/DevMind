---
description: Revisa cambios de Git, analiza diffs en busca de riesgos o secretos y propone rama, commit y descripcion de PR. Nunca hace push ni commit.
---

# Workflow: Git Workflow Review

Contexto o notas adicionales: $ARGUMENTS

## Procedimiento
1. Inspecciona el estado en solo lectura con `git status`, `git branch --show-current` y `git diff` / `git diff --staged` (pidiendo aprobacion de shell).
2. Revisa cada cambio buscando:
   - Secretos accidentales (`.env`, API keys, tokens, rutas privadas) - **nunca imprimas sus valores**, solo archivo y riesgo.
   - Archivos basura o generados que no deben versionarse (`node_modules`, builds, `.bak`, logs, temporales).
   - Cambios mezclados no relacionados que convenga separar en commits atomicos.
   - Codigo muerto, debug logs olvidados o modificaciones fuera de alcance.
3. Propone:
   - Nombre de rama recomendado (ej. `feat/...`, `fix/...`, `chore/...`).
   - Mensaje(s) de commit claros (Conventional Commits) y que archivos incluir en cada uno.
   - Borrador corto de descripcion de PR (que cambia, por que, como se probo, riesgos).

## Limites obligatorios
- **Prohibido** ejecutar `git push`, `git merge`, `git rebase`, `git reset --hard`, `git commit`, `git add` o `git checkout` destructivo.
- Este flujo solo audita y propone; el usuario decide y ejecuta las operaciones de escritura en Git.