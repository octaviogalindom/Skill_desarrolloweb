---
name: ui-portfolio
description: Estándares de dirección de arte UI/UX, tipografía editorial y diseño responsivo con personalidad para sitios web locales y portafolios.
---

# UI & Dirección de Arte (Anti-Genérico)

## Principios
- Evitar estética genérica de plantilla (gradientes morados/neón sin propósito, tarjetas idénticas planas, fuentes por defecto como Arial/Roboto sin jerarquía).
- Cada proyecto define una paleta propia (1 color de fondo editorial, 1 dominante, 1–2 acentos con contraste mínimo WCAG AA) y un emparejamiento tipográfico con personalidad (Google Fonts: display expresiva + cuerpo legible en móvil).
- Layout con ritmo visual: alternar bloques asimétricos, espacios en blanco generosos, jerarquía clara y separadores orgánicos acordes al rubro.

## Estructura base
- Header sticky limpio (logo, máximo 4–5 enlaces, 1 CTA principal). En móvil, menú hamburguesa accesible.
- Hero *above the fold* con titular fuerte, subtítulo breve y máximo 2 botones (primario + secundario).
- Componentes consistentes usando variables CSS en `:root` (`--bg`, `--surface`, `--primary`, `--accent`, `--text`, `--radius`, `--shadow`).
- Mobile-first: probar mentalmente anchos de 360px, 768px y 1440px sin scroll horizontal.