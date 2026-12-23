---
name: media-carousels
description: Implementación de carruseles táctiles (Swiper / Embla / CSS Scroll Snap), galerías lightbox y videos de fondo o reels optimizados para móvil.
---

# Carruseles de Fotos, Videos y Galerías

## Opciones de carrusel (elegir según necesidad)
- **CSS Scroll Snap (`scroll-snap-type: x mandatory`):** ideal para galerías simples sin cargar librerías externas.
- **Swiper.js (CDN ligero):** ideal cuando se necesitan flechas, paginación, autoplay pausable, *coverflow* o drag táctil fluido en móvil y PC.

## Buenas prácticas para video
- Videos de fondo (*hero* o ambiente): `<video autoplay muted loop playsinline preload="metadata" poster="preview.jpg">`.
- Siempre incluir imagen `poster` para carga inmediata y fallback en móviles con ahorro de datos.
- En carruseles de video/reels: pausar automáticamente los videos que no estén visibles (usar `IntersectionObserver`).

## Galería Lightbox y UX
- Permitir cerrar con tecla `Esc` y clic fuera de la imagen.
- Mantener proporción fija (`aspect-ratio: 16/9`, `4/3` o `4/5`) con `object-fit: cover` para que no se deformen fotos ni salte el layout.
- Controles táctiles y botones con `aria-label` claro y tamaño mínimo de `44x44px` en móvil.