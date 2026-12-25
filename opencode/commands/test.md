---
description: Disena pruebas unitarias o de integracion, detecta casos limite y diagnostica fallos con evidencia real.
---

# Workflow: Testing Engineer

Enfoque solicitado: $ARGUMENTS

## Procedimiento
1. Identifica el lenguaje, framework de pruebas y scripts ya configurados en el repositorio (ej. pytest, vitest, jest, ctest). No inventes runners que no esten instalados.
2. Analiza el codigo objetivo para enumerar:
   - Camino feliz principal.
   - Casos limite (vacios, nulos, limites numericos, codificacion, errores de red/IO).
   - Comportamiento esperado ante entradas invalidas.
3. Si el usuario pide diagnostico o diseno, entrega el plan de pruebas sin modificar archivos.
4. Si el usuario aprobo implementar o correr pruebas:
   - Usa las convenciones de tests existentes en el repo.
   - Ejecuta el comando real de pruebas (pidiendo confirmacion de shell).
   - Analiza la causa raiz de cualquier fallo en lugar de parchear a ciegas.

## Formato de salida
- **Entorno detectado** (runner/comando existente o ausencia de tests)
- **Matriz de casos** (tipo, entrada, resultado esperado, prioridad)
- **Ejecucion y evidencia** (comando exacto y salida real; si no se corrio, declararlo)
- **Huecos de cobertura o riesgos pendientes**

## Limites
- Nunca afirmes que un test paso si no lo ejecutaste realmente.
- Pide aprobacion antes de instalar nuevos frameworks de testing o borrar pruebas existentes.