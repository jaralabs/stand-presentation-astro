# Technical Architecture

## Stack

- Astro para sitio estatico.
- Tailwind CSS v4 mediante plugin Vite `@tailwindcss/vite`.
- CSS global en `src/styles/global.css`.
- Pagina principal en `src/pages/index.astro`.

## Decisiones

- Se usa una landing estatica porque el stand no requiere backend.
- Los enlaces multimedia se dejan como placeholders editables.
- La tabla de rubrica se renderiza desde un arreglo para mantener el contenido centralizado.
- El diseno evita dependencias visuales adicionales para mantener el proyecto simple.

## Estructura

- `src/pages/index.astro`: landing completa.
- `src/styles/global.css`: Tailwind v4, tokens de tema y estilos base.
- `specs/`: especificaciones del producto y validacion.
- `.opencode/skills/`: skills locales del proyecto.
- `.opencode/agent/`: agente local del proyecto.
