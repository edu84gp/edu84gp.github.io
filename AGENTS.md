# Portfolio personal — instrucciones para agentes

Sitio estático de Eduardo García Prieto en https://edu84gp.github.io/. Una sola
página HTML, CSS y JavaScript sin build, publicada por GitHub Pages desde `main`.
El repositorio es `edu84gp/edu84gp.github.io`.

## Memoria

La memoria atómica vive en PostgreSQL y se expone con el MCP `nexus-memory` en el
scope `project:edu84gp-portfolio`. La documentación de Git sigue siendo la fuente
documental: la memoria guarda hechos, decisiones y punteros.

- Al empezar una sesión, llama a `memory_context`.
- Antes de cambiar el sistema visual, la publicación o el contenido, usa
  `memory_search` para recuperar decisiones previas.
- Guarda hechos atómicos y decisiones con `memory_remember` en el scope del
  proyecto. No dupliques documentos: apunta a `repo:archivo#sección`.
- `global` solo para decisiones transversales, con `confirmGlobal: true` e
  `importance >= 4`.
- Nunca guardes secretos, tokens ni valores de credenciales.

`opencode.json` con la configuración del MCP está ignorado por Git. La
documentación de trabajo vive en `docs/` y no se publica.

## Publicación

- GitHub Pages sirve `main` desde la raíz; `_config.yml` excluye `docs/`,
  `README.md` y `_working`.
- No hay paso de compilación. Desarrollo local: abrir `index.html` o
  `python -m http.server 8000`.
- No publiques la carpeta `_working/`: son originales e intermedios.

## Contenido

- No inventes métricas; cuando no haya medición, declara el alcance real.
- Aplika Jobs es autoría compartida y su código es privado.
- No se publica CV en PDF: el contacto lleva a LinkedIn y al email.
- Mantén el orden fijo de proyectos: Aplika Jobs, AI Job Search Copilot,
  Pokédex Web y El Juego de la Vida.

## Calidad

- Presupuesto: CSS < 15 KB, HTML < 30 KB, JS < 2 KB y total < 1 MB.
- Accesibilidad: salto al contenido, foco visible, un solo `h1`, HTML semántico
  y `prefers-reduced-motion`.
- Comprueba el HTML en el W3C y el CSS con stylelint antes de publicar.
