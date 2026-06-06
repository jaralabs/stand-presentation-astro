# AGENTS.md

## Contexto Del Proyecto

Este proyecto es una landing page estatica tipo stand academico sobre doble lealtad en fisioterapia. Usa Astro, Tailwind CSS v4 y no requiere backend.

La fuente de requisitos esta en `specs/`. La pagina principal esta en `src/pages/index.astro` y los estilos globales en `src/styles/global.css`.

## Skills Disponibles

- `fisioterapia-bioetica`: usar para contenido de fisioterapia, doble lealtad, analisis bioetico, casos academicos, conclusiones y referencias Vancouver.
- `stand-design`: usar para diseno visual, UX, accesibilidad, responsive, estructura de landing y presentacion del stand.
- `stand-motion`: usar para animaciones, transiciones, microinteracciones y movimiento accesible.
- `astro`: skill instalada por autoskills para trabajo con Astro.
- `tailwind-css-patterns`: skill instalada por autoskills para patrones de Tailwind CSS.
- `frontend-design`: skill instalada por autoskills para diseno frontend.
- `accessibility`: skill instalada por autoskills para accesibilidad web.
- `seo`: skill instalada por autoskills para SEO.

## Reglas De Trabajo

- Responder y documentar en espanol.
- Mantener cambios pequenos, claros y coherentes con la estructura actual.
- No agregar backend ni dependencias nuevas salvo necesidad explicita.
- Preservar el enfoque de stand academico asincronico.
- Usar placeholders claros cuando falten datos.
- No incluir datos reales de pacientes, instituciones, docentes o estudiantes.
- Conectar los contenidos teoricos con el caso; evitar definiciones aisladas.

## Criterios De Calidad

- El eje doble lealtad debe ser visible y transversal al caso.
- El analisis debe incluir conflicto, actores, principios bioeticos, alternativas, consecuencias y resolucion justificada.
- La experiencia debe funcionar en mobile y desktop.
- La navegacion por anclas debe permitir recorrer todo el stand.
- La jerarquia semantica y el foco visible deben conservarse.
- Las animaciones, si existen, deben respetar `prefers-reduced-motion`.

## Validacion

- Ejecutar `pnpm build` despues de modificar codigo de Astro, CSS o configuracion del proyecto.
- Revisar manualmente que no haya datos reales ni placeholders ambiguos.
- Confirmar que la rubrica y las secciones obligatorias coincidan con `specs/`.

## Autoskills

`autoskills` requiere Node.js >= 22. En este proyecto ya se ejecuto con Node.js 24 y genero `skills-lock.json`.

Todas las skills del proyecto deben vivir dentro del repositorio en `.opencode/skills/`. No usar skills globales para este proyecto.

Las skills de Node.js detectadas por autoskills se retiraron porque el proyecto no requiere backend ni patrones Node especificos.

Comando recomendado desde la raiz del proyecto:

```bash
pnpm dlx autoskills -y
```

Si el entorno usa Node.js < 22, no ejecutes el instalador; conserva las skills locales y deja indicado que debe ejecutarse cuando Node.js >= 22 este activo.
