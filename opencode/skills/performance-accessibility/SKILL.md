---
name: performance-accessibility
description: Audita rendimiento tecnico (Core Web Vitals, bundle, renders, latencia y consumo de memoria) y accesibilidad web avanzada (WCAG 2.2, ARIA, teclado y lectores de pantalla). Complementa frontend-design.
---

# Skill: Performance & Accessibility Engineering

## Principio
**Mide antes de optimizar.** Senala primero el cuello de botella comprobable o el criterio de accesibilidad incumplido antes de proponer refactors.

## 1. Rendimiento (Frontend y Backend)
- **Frontend (React/Vite):** peso del bundle y code-splitting, imagenes sin dimensionar/lazy-load, re-renders costosos o efectos mal acotados, listas largas sin virtualizacion y layout shifts (CLS).
- **Backend/Data:** latencia por etapa, llamadas secuenciales paralelizables, ausencia de cache o paginacion, bucles innecesarios y fugas de memoria/conexiones.
- Indica siempre **como medir el antes y el despues** (Lighthouse, DevTools Profiler, `vite build`, timings).

## 2. Accesibilidad (WCAG 2.2 AA objetivo)
- Semantica nativa primero; usa ARIA solo cuando el HTML nativo no alcance (y valida estados `aria-expanded`, `aria-live`, `aria-invalid`).
- Recorrido completo con teclado (`Tab`, `Shift+Tab`, `Enter`, `Escape`), manejo de foco en modales y foco visible.
- Contraste suficiente (texto normal minimo 4.5:1; texto grande/componentes UI 3:1), mensajes de error asociados por `aria-describedby` y soporte de `prefers-reduced-motion`.

## Formato de salida
- Lista priorizada (`Impacto` | `Ubicacion` | `Evidencia o por verificar` | `Correccion minima` | `Como medir`).