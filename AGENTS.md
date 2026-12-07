# AGENTS.md

Repositorio con varias extensiones de VS Code. Cada extensión vive en su propia carpeta dentro de `extensions/` y es autocontenida (su `package.json`, build y tests). Las instrucciones específicas de cada una están en `extensions/<extensión>/AGENTS.md`.

## Extensiones

| Carpeta | Descripción |
|---|---|
| [`extensions/kanban-json/`](extensions/kanban-json/) | Tablero Kanban alimentado por un `kanban.json`, con vista Raw para editar el JSON. |

## Metodología: SDD con OpenSpec

Desarrollo dirigido por especificaciones. Antes de escribir código para una funcionalidad nueva o un cambio de comportamiento, define el cambio en `openspec/changes/<nombre>/` (`proposal.md`, `specs/<extensión>/<capability>/spec.md`, `design.md`, `tasks.md`). El código implementa las specs, no al revés.

- OpenSpec (`openspec/`) y las skills de Claude Code (`.claude/`) son **compartidos** por todo el repo.
- Los specs se agrupan por extensión: `specs/kanban-json/board-model/spec.md`, `specs/<otra-extension>/...`.
- Flujo con Claude Code: `/opsx:propose` → `/opsx:apply` → `/opsx:archive`.
- Valida siempre con `npx @fission-ai/openspec validate <cambio>` (ejecútalo en `openspec/` o en la raíz).
- Los requisitos usan `SHALL` y cada uno lleva al menos un `#### Scenario:` con `WHEN`/`THEN`.
- Si la implementación se desvía de la spec o el diseño, actualiza los artefactos del cambio (`/opsx:update`) en lugar de dejarlos desfasados.
- Marca las tareas en `tasks.md` (`- [x]`) a medida que se completan.
- Cambios activos: `promote-kanban-json` (ficha del Marketplace, publicación en Open VSX y plan de difusión de `kanban-json`; pendiente de aplicar).

## Añadir una extensión nueva

1. Crea la carpeta `extensions/<nombre>/` con su propio `package.json`, `tsconfig.json`, `esbuild.mjs`, `src/`, `test/` y `README.md`.
2. Añade `extensions/<nombre>/AGENTS.md` (y `extensions/<nombre>/CLAUDE.md` con `@AGENTS.md`).
3. Añade su configuración de F5 en `.vscode/launch.json` y `.vscode/tasks.json` (con `--extensionDevelopmentPath=${workspaceFolder}/extensions/<nombre>`).
4. Dale su propio estilo visual (icono y gama de colores) y crea su banner `extensions/<nombre>/images/banner.html` → `banner.png` (ver «Imágenes»).
5. Regístrala en la tabla de arriba y en el `README.md` raíz: fila en la tabla y sección propia, orientada a usuarios, con su banner.
6. Crea su cambio inicial con `/opsx:propose`, con los specs bajo `specs/<nombre>/`.

## Imágenes

Cada pieza tiene su propio estilo:

- **Repo (Code Extensions)**: banner genérico, solo título, sin referencias a extensiones concretas. Fondo pizarra `#151B2E`→`#0A0D17`, acento azul-violeta `#7C9CFF`→`#A78BFA`, texto `#E8ECF8`.
- **Cada extensión**: su icono y su gama de colores, usados en su banner. Kanban JSON usa los del icono del infinito: azul marino `#06112E`/`#1F253B`, pizarra `#434D6B`, dorado `#CE9A61`→`#F8D69B`, crema `#FDEFC8`.

Los PNG se generan desde sus fuentes HTML con Chrome headless (ejecutar en la raíz):

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
# Banner de una extensión (1280×560)
"$CHROME" --headless=new --hide-scrollbars --allow-file-access-from-files --window-size=1280,560 \
  --screenshot="$PWD/extensions/<nombre>/images/banner.png" "file://$PWD/extensions/<nombre>/images/banner.html"
# Banner del repo (1280×640, sirve también como social preview de GitHub)
"$CHROME" --headless=new --hide-scrollbars --window-size=1280,640 \
  --screenshot="$PWD/assets/banner.png" "file://$PWD/assets/banner.html"
```

## Convenciones del repo

- Specs y documentación interna en español; textos de cara al usuario (UI, README y CHANGELOG de cada extensión) en inglés; código, identificadores y nombres de ficheros en inglés.
- Los comandos npm se ejecutan dentro de la carpeta de la extensión (`cd extensions/kanban-json && npm test`); no hay `package.json` en la raíz.
- Ficheros locales (como `sessions.txt`) y artefactos de build están en `.gitignore`.
- No hagas commit salvo que se pida explícitamente.
