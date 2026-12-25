---
description: Divide un proyecto o funcionalidad en fases, dependencias, hitos, riesgos y criterios de finalizacion verificables.
---

# Workflow: Project Planner

Alcance solicitado: $ARGUMENTS

## Procedimiento
1. Inspecciona primero la estructura y convenciones existentes del repositorio (o pide el contexto si aun no hay repo).
2. Delimita que entra en el **MVP** y que queda explicitamente fuera de alcance por ahora.
3. Divide el trabajo en fases pequenas e incrementales (idealmente entregables en sesiones cortas).
4. Para cada fase indica: objetivo, archivos o modulos impactados, dependencias previas y criterio concreto de finalizacion (como se verifica).
5. Identifica riesgos tecnicos, supuestos no confirmados y decisiones que requieren aprobacion humana.

## Formato de salida
- **Resumen del objetivo y alcance (Dentro / Fuera)**
- **Fases y orden de ejecucion** (lista numerada con dependencias y criterio de "hecho")
- **Riesgos y preguntas abiertas**
- **Primer paso ejecutable hoy**

## Limites
- Solo planificacion: no edites codigo ni ejecutes instalaciones ni cambios en Git.
- Evita sobre-ingenieria: no agregues capas, microservicios ni abstracciones que el problema actual no exige.