---
name: motion-transitions
description: Efectos de transición entre secciones, scroll suave (Lenis), animaciones con GSAP ScrollTrigger, View Transitions y micro-interacciones accesibles.
---

# Motion, Transiciones y Micro-interacciones

## Stack recomendado (CDN con defer)
- **Lenis** para scroll suave natural (solo desktop o sin bloquear gestos táctiles).
- **GSAP + ScrollTrigger** para entradas escalonadas (*stagger*), revelaciones al hacer scroll y parallax sutil.
- **View Transitions API** (progresivo) o transiciones CSS (`transform`, `opacity`, `clip-path`) para cambios de filtro/pestaña.

## Efectos clave a priorizar
- **Entrada del Hero:** *stagger* rápido (0.5–0.8s, ease `power3.out`) sin ocultar el contenido inicial si falla JS.
- **Scroll Reveal:** fade + desplazamiento vertical corto (`y: 24`, duración `0.6s`).
- **Parallax ligero:** mover suavemente fondos, SVGs decorativos o badges flotantes solo en `transform`.
- **Micro-interacciones:** hover con elevación sutil en botones/tarjetas y transiciones de color limpias.

## Reglas de oro
- Animar únicamente propiedades aceleradas por GPU (`transform`, `opacity`, `clip-path`).
- Envolver animaciones en `gsap.matchMedia()` respetando `(prefers-reduced-motion: no-preference)`.
- Si el usuario prefiere reducir movimiento, todo el contenido debe permanecer visible al 100% de opacidad.