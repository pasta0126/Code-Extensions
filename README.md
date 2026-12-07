<p align="center">
  <img src="assets/banner.png" alt="Code Extensions — small, focused extensions for Visual Studio Code" width="100%">
</p>

# Code Extensions

A collection of small, focused extensions for [Visual Studio Code](https://code.visualstudio.com/).

Each extension does one thing well and keeps your data in plain files inside your workspace: nothing to sign up for, no external services, and everything can be versioned in git along with your code.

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

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/pasta0126/Code-Extensions/issues). If an extension is useful to you, a rating on the Marketplace helps others find it.

## License

[MIT](LICENSE).
