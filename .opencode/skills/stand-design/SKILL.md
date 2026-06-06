---
name: stand-design
description: Use when working on diseno visual, UI, UX, accesibilidad, responsive, estructura de landing o presentacion del stand academico.
---

# Stand Design

Usa esta skill para decisiones de diseno, estructura visual, UX y accesibilidad del stand academico.

## Objetivo visual

- La pagina debe sentirse como un recorrido de stand academico: entrada clara, indice navegable, secciones diferenciadas y llamadas a la accion.
- Priorizar claridad, jerarquia y lectura rapida para evaluacion asincronica.
- Mantener el lenguaje visual existente salvo que se solicite un rediseño completo.

## Reglas UI/UX

- Mobile primero: una columna, botones apilados y contenido escaneable.
- Desktop: usar grillas y composiciones de dos columnas cuando mejoren la lectura.
- Mantener navegacion por anclas y estructura semantica con `header`, `main`, `section`, `article`, `table` y `footer`.
- Los placeholders multimedia deben ser descriptivos y faciles de reemplazar.

## Accesibilidad

- Preservar contraste alto entre texto y fondo.
- Mantener foco visible y objetivos tactiles comodos.
- Usar encabezados en orden logico.
- Las tablas deben conservar scroll horizontal en mobile si son anchas.

## Tecnologia

- Usar Astro y Tailwind CSS v4.
- Evitar dependencias visuales nuevas salvo necesidad clara.
- Validar cambios con `npm run build` cuando se edite codigo.
