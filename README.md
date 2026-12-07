<p align="center">
  <img src="assets/banner.png" alt="Code Extensions — small, focused extensions for Visual Studio Code" width="100%">
</p>

# Code Extensions

A collection of small, focused extensions for [Visual Studio Code](https://code.visualstudio.com/). Each one lives in its own folder under [`extensions/`](extensions/), is self-contained and is built spec-first with [OpenSpec](https://github.com/Fission-AI/OpenSpec).

## Extensions

| | Extension | Description |
|---|---|---|
| <img src="extensions/kanban-json/icon.png" width="48" alt=""> | [**Kanban JSON**](extensions/kanban-json/) | A Kanban board inside VS Code, backed by a plain `kanban.json` file you can version in git. No accounts, no services. |

More extensions will be added over time.

## Development

Each extension is self-contained: install and run commands from its folder.

```bash
cd extensions/kanban-json
npm install
npm test
```

To try an extension, open the repository root in VS Code and press **F5**, then pick its launch configuration.

Specs and changes live in [`openspec/`](openspec/), grouped by extension. Instructions for coding agents are in [`AGENTS.md`](AGENTS.md).

### Icons

All extensions share the same icon style: a navy tile with a gold frame, with a glyph that describes the extension. Start from [`assets/icon-template.svg`](assets/icon-template.svg) and keep the SVG source next to the extension's `icon.png`.

## License

[MIT](LICENSE).
