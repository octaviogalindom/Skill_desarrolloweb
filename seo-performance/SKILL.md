---
name: seo-performance
description: Reglas de SEO técnico local, rendimiento móvil (Core Web Vitals), accesibilidad y seguridad básica OWASP para sitios HTML/CSS/JS.
---

# SEO, Rendimiento y Seguridad Básica

## SEO y Accesibilidad
- HTML5 semántico (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) y un único `<h1>` por página.
- Metadatos completos: `<html lang="es-CL">`, `<title>`, `<meta name="description">`, Open Graph básico.
- Incluir JSON-LD (`LocalBusiness`, `Restaurant`, etc.) con dirección, teléfono, horario y reseñas cuando corresponda.
- Imágenes con `alt` descriptivo, `aspect-ratio` o `width`/`height` explícitos (evitar CLS) y `loading="lazy"` fuera del *hero*.

## Rendimiento
- Cargar scripts externos (GSAP, Lenis, Swiper) desde CDN con `defer`.
- Evitar librerías pesadas si se puede resolver con CSS nativo o JavaScript vanilla.
- Optimizar tamaños de imagen (ideal `.webp` o parámetros de compresión en URLs).

## Seguridad básica (OWASP)
- No usar `innerHTML` con datos dinámicos sin sanitizar (preferir `textContent` y `createElement`).
- Enlaces externos con `target="_blank" rel="noopener noreferrer"`.
- No exponer claves API privadas ni tokens en archivos frontend.