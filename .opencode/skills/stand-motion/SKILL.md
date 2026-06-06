---
name: stand-motion
description: Use when adding animaciones, transiciones, microinteracciones, estados hover/focus o movimiento accesible al stand academico.
---

# Stand Motion

Usa esta skill para animaciones, transiciones y microinteracciones del stand.

## Principios

- El movimiento debe orientar el recorrido, reforzar jerarquia y dar feedback, no distraer del contenido academico.
- Preferir CSS nativo y Tailwind antes de agregar librerias.
- Mantener animaciones cortas, sobrias y consistentes con una presentacion academica.

## Accesibilidad

- Respetar `prefers-reduced-motion`.
- Evitar parpadeos, movimientos continuos innecesarios o efectos que dificulten lectura.
- No depender solo de movimiento para comunicar informacion importante.

## Patrones recomendados

- Transiciones suaves para hover/focus en botones y tarjetas.
- Apariciones sutiles por seccion si no afectan rendimiento ni accesibilidad.
- Feedback visual claro para elementos interactivos.

## Validacion

- Comprobar mobile y desktop.
- Confirmar que la experiencia sigue siendo usable sin animaciones.
- Ejecutar `npm run build` cuando se modifique codigo.
