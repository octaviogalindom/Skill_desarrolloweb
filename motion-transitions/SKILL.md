---
name: motion-transitions
description: Efectos de transición entre secciones, scroll suave (Lenis), animaciones con GSAP ScrollTrigger, View Transitions y micro-interacciones accesibles.
---

# Motion, Transiciones y Micro-interacciones

## Stack recomendado (CDN con defer)
- **Lenis** para scroll suave natural (solo en desktop; ver reglas de rendimiento móvil abajo).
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

## Presupuesto de Rendimiento: Efectos Ligeros vs. Pesados

Antes de implementar cualquier animación, clasifícala y aplica la regla correspondiente:

### 1. Efectos Ligeros (Permitidos en móvil y desktop)
Propiedades baratas que la GPU compone sin recalcular el diseño (*layout*) ni repintar la pantalla (*paint*):
- `transform` (`translate3d`, `scale`, `rotate`) y `opacity`.
- **Revelaciones de entrada (*scroll reveal*)** con `IntersectionObserver` (se ejecutan una sola vez y dejan de observar).
- **Micro-interacciones táctiles:** feedback en `:active` (`scale(0.97)`), transiciones cortas de color/borde en botones y tarjetas.
- **Animaciones CSS nativas** con `animation`/`transition` y curvas suaves (`cubic-bezier(0.22, 1, 0.36, 1)`).
- **Cambios de fondo por sección:** transiciones suaves entre bloques sólidos o gradientes estáticos sin JS por cada píxel.

### 2. Efectos Pesados (Restringir o desactivar en móvil)
Operaciones que fuerzan *repaint/reflow* continuo o secuestran el hilo principal en celulares:
- **Smooth-scroll por JS (`Lenis`, `Locomotive`, etc.):** desactivar siempre cuando `(pointer: coarse)` o `max-width: 768px`; en móvil usar el scroll nativo del navegador.
- **Mutar variables CSS en `:root` durante el scroll:** prohibido actualizar colores o gradientes en `document.documentElement` en cada píxel; si un efecto dinámico es indispensable, acotarlo a un contenedor aislado (ej. `#sky`) y aplicar umbral/throttle.
- **Parallax continuo (`ScrollTrigger` con `scrub`):** envolver siempre dentro de `matchMedia("(min-width: 769px)")`.
- **Filtros costosos en movimiento:** evitar `backdrop-filter: blur(...)`, `filter: blur(...)` y `box-shadow` animados durante el scroll o en listas largas de tarjetas.
- **Tilt 3D / seguimiento de cursor:** habilitar solo en `(hover: hover) and (pointer: fine)`.

### 3. Fallback Obligatorio
- Con `prefers-reduced-motion: reduce`: desactivar todas las animaciones, parallax y transiciones continuas, dejando el contenido visible (`opacity: 1`) y una paleta estática equilibrada.