---
name: frontend-design
description: Criterios de diseno UI/UX, sistemas visuales, responsive design y accesibilidad para aplicaciones web (especialmente React, Vite y Tailwind CSS). Usar al planificar, disenar o auditar interfaces frontend.
---

# Skill: Frontend Design Intelligence

## Principio clave
Separa **investigacion visual y diseno** (flujo, jerarquia, estados, accesibilidad) de la **implementacion en codigo**. No saltes a generar componentes sin definir primero que problema resuelve la pantalla.

## 1. Antes de escribir UI
- Define la accion principal de la vista (que debe entender o hacer el usuario en los primeros 3 segundos).
- Mapea todos los estados necesarios, no solo el estado ideal: **carga (loading)**, **vacio (empty)**, **error**, **exito** y **datos largos/desbordamiento**.
- Respeta los tokens ya existentes en el proyecto (colores, tipografia, espaciado y radios en CSS/Tailwind) antes de inventar nuevos.

## 2. Sistema visual y composicion
- **Jerarquia clara:** maximo 1 foco visual dominante por vista; usa contraste de peso, tamano y espacio en blanco antes de llenar todo de bordes o sombras.
- **Consistencia:** escala de espaciado uniforme (multiplos de 4px/8px en Tailwind), tipografia legible (cuerpo ~14-16px, ancho de linea comodo) y paleta contenida (color base neutro + 1 acento principal + estados semanticos).
- **Originalidad con sobriedad:** evita plantillas genericas saturadas de gradientes, glassmorphism gratuito o tarjetas anidadas sin funcion.

## 3. Responsive design
- Disena desde pantallas pequenas hacia escritorio (`mobile-first` con breakpoints `sm:`, `md:`, `lg:`).
- Asegura que tablas, barras de navegacion y modales sigan siendo usables en 360px de ancho sin scroll horizontal accidental.
- Verifica areas tactiles suficientes en botones e inputs.

## 4. Accesibilidad minima obligatoria (WCAG basico)
- HTML semantico (`header`, `nav`, `main`, `button`, `label` asociado a cada `input`, encabezados en orden logico).
- No uses `div` clicables en lugar de `button` o `a`.
- Navegacion completa por teclado y foco visible (`focus-visible:`).
- Contraste legible entre texto y fondo; no comuniques errores o estados unicamente con color.
- `alt` descriptivo en imagenes informativas (y `alt=""` en decorativas).

## 5. Checklist de revision rapida (React / Vite / Tailwind)
- Los componentes tienen responsabilidad clara y no mezclan fetch/negocio complejo con markup innecesario.
- Sin valores magicos repetidos cuando corresponde un token o variable de tema.
- Sin animaciones que distraigan o rompan `prefers-reduced-motion`.
- Diferencia en la respuesta entre **hallazgos confirmados en el codigo** y **sugerencias esteticas/UX**.