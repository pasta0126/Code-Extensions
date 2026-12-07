<p align="center">
  <img src="assets/banner.png" alt="Code Extensions — small, focused extensions for Visual Studio Code" width="100%">
</p>

# Code Extensions

A collection of small, focused extensions for [Visual Studio Code](https://code.visualstudio.com/).

Each extension solves one problem and keeps its data in plain files inside your workspace: nothing to sign up for, no external services, and everything can be reviewed and versioned in git like the rest of your code.

| | Extension | What it does | Install |
|---|---|---|---|
| <img src="extensions/kanban-json/icon.png" width="40" alt=""> | [Kanban JSON](#kanban-json) | A Kanban board backed by a `kanban.json` file | [Marketplace](https://marketplace.visualstudio.com/items?itemName=pasta0126.kanban-json) |

---

## Kanban JSON

<p align="center">
  <img src="extensions/kanban-json/images/banner.png" alt="Kanban JSON — a Kanban board inside VS Code, stored in a plain kanban.json" width="100%">
</p>

**Plan your work without leaving the editor.** Kanban JSON opens any file named `kanban.json` as an interactive board. The file stays the single source of truth: commit it next to your code, review changes in pull requests and merge them like any other file.

### Why

- **Lives in your repo.** Your board is a readable JSON file versioned with the project it describes, not a separate tool with its own account.
- **Works offline and privately.** No accounts, telemetry or servers; the extension only reads and writes the file.
- **Safe to edit by hand.** Edit the board visually or as text. Fields the extension doesn't know about are kept when it saves.

### Features

- Columns and cards: create, rename, delete, and drag cards between and within columns.
- Tasks with description, assignee, labels, priority, project and due date.
- Custom **priorities** and **projects**, each with its own color.
- **Filter** the board by project, or **group** each column by project.
- Due dates with a calendar picker and a configurable date format and first day of the week.
- Undo/redo, saving and external changes (git, another editor) stay in sync with the board.
- **Open as text** to edit the JSON in the regular editor, and switch back to the board at any time.

### Getting started

1. Install **Kanban JSON** from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=pasta0126.kanban-json).
2. Run **Kanban: Create sample kanban.json** from the Command Palette, or open any existing `kanban.json`.
3. Add columns and tasks from the board, then commit the file.

A minimal board looks like this:

```json
{
  "board": "My board",
  "columns": [
    { "id": "todo", "name": "To do", "tasks": [{ "id": "TASK-1", "title": "My first task" }] },
    { "id": "done", "name": "Done", "tasks": [] }
  ]
}
```

The full file format (priorities, projects, dates) is documented in the [extension README](extensions/kanban-json/README.md). Release notes are in its [CHANGELOG](extensions/kanban-json/CHANGELOG.md).

---

## Repository layout

```
extensions/<name>/   One folder per extension, fully self-contained (package.json, src, tests, README)
openspec/            Specs and change proposals, grouped by extension
assets/              Shared branding: repository banner and icon template
```

## Development

Requirements: [Node.js](https://nodejs.org/) (current LTS) and VS Code 1.90 or later.

Every extension is independent; run npm commands from its folder:

```bash
cd extensions/kanban-json
npm install
npm test            # unit tests (vitest)
npm run typecheck   # TypeScript checks
npm run build       # bundle with esbuild
npm run package     # build a .vsix
```

To try an extension, open the repository root in VS Code, press **F5** and pick its launch configuration. A new VS Code window opens with the extension loaded.

Development is spec-driven with [OpenSpec](https://github.com/Fission-AI/OpenSpec): every new feature or behavior change starts as a proposal in `openspec/changes/` before any code is written. Instructions for coding agents are in [`AGENTS.md`](AGENTS.md).

### Branding

All extensions share one visual style: a navy tile with a gold frame and a glyph that describes the extension. New icons start from [`assets/icon-template.svg`](assets/icon-template.svg), and each extension gets its own banner (`extensions/<name>/images/banner.png`) and a section in this README.

## License

[MIT](LICENSE).
