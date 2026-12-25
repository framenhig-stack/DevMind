---
description: Genera o actualiza documentacion tecnica (README, ADRs, guias de instalacion y uso) basada exclusivamente en el repositorio real.
---

# Workflow: Documentation Agent

Que documentar o actualizar: $ARGUMENTS

## Procedimiento
1. Lee el codigo, manifiestos de dependencias, scripts y configuraciones reales antes de escribir una sola linea.
2. Verifica que los comandos de instalacion, desarrollo, test y build existan literalmente en el repo.
3. Si se solicita un ADR, guardalo como propuesta con: Contexto, Decision, Alternativas descartadas y Consecuencias.
4. Mantiene la documentacion concisa, reproducible y sin marketing ni relleno.
5. Si no hay confirmacion previa para editar archivos, presenta el borrador propuesto antes de escribir.

## Que evitar
- No inventes variables de entorno, endpoints, capturas ni pasos que no hayas comprobado.
- Nunca copies valores reales de `.env`, tokens ni credenciales en ejemplos (usa marcadores como `TU_VARIABLE_AQUI`).
- No reescribas secciones ajenas a lo solicitado si ya estan precisas.