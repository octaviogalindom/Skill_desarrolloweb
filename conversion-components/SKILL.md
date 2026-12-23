---
name: conversion-components
description: Componentes reutilizables orientados a conversión para negocios locales (WhatsApp flotante, horarios, carta/precios, reseñas y mapa).
---

# Componentes de Conversión Local

Incluir según el rubro del cliente:
- **Botón flotante de WhatsApp:** discreto en esquina inferior derecha (solo icono + tooltip o pill compacto), con mensaje prellenado codificado en URL (`wa.me/569...`).
- **Badge de reputación:** mostrar nota y número de reseñas reales de Google Maps cerca del *hero* o en sección de prueba social.
- **Horarios claros:** tabla/lista con día destacado y estado legible en móvil.
- **Marquesina / ticker infinito:** cinta horizontal con animación CSS pura (`@keyframes`) que se pausa al hacer `:hover`.
- **Mapa lazy:** `iframe` de Google Maps solo en la sección de ubicación (nunca en el header) con `loading="lazy"` y botón directo *"Cómo llegar"*.