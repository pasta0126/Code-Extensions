# Changelog

## Unreleased

- New icon.
- License changed from the Unlicense to MIT.

## 0.7.0

- New optional `dateFormat` (default `yyyy-mm-dd`, e.g. `dd/mm/yyyy`) and `firstDayOfWeek` (default `monday`) keys in `kanban.json`. Dates on cards and in the task dialog use the format; the due date field now has its own calendar that starts the week on the chosen day. Dates are still stored as `yyyy-mm-dd`.

## 0.6.0

- New "Group by project" option in the toolbar: each column shows its cards in blocks per project (alphabetical, "No project" last, with the project color). It is view-only and combines with the project filter.

## 0.5.1

- The task dialog's project selector now labels the empty option "No project" (previously "—"), making it clear how to remove a task's project.

## 0.5.0

- Filter the board by project from the toolbar ("All projects", "No project" or a project); the filter is view-only and does not change `kanban.json`.
- Projects are always listed alphabetically in the UI (the order in the file is untouched).
- New tasks start with the filtered project preselected.
- Every webview dialog (column, project, task) closes when clicking outside it.

## 0.4.0

- New optional `projects` block in `kanban.json` and `project` field on tasks; cards show a colored stripe and the project name.
- 16 palette colors selectable from the UI; custom colors via a hex value (`#RRGGBB` / `#RGB`) written in the JSON.
- Create and edit projects from the task dialog.
- Dialogs close when clicking outside them (a drag that ends outside does not close them).
- Undefined projects and invalid colors no longer fail to load; a warning is shown.

## 0.3.0

- **BREAKING:** the default priority ids are now `high`, `medium` and `low` (previously `alta`, `media`, `baja`). Boards created with this version include a `priorities` block and are not valid in earlier versions.
- New optional `priorities` block in `kanban.json` to define your own priority levels (`id`, `name`, optional `color`); the order is the order of severity.
- Existing boards keep working: without a `priorities` block, `alta`/`media`/`baja` are read as `high`/`medium`/`low`.
- Tasks with an undefined priority no longer fail to load; they show the raw id and a warning.
- New boards are created with the default `priorities` block.

## 0.2.2

- Click a card to edit it (previously required a double-click).
- Pressing Enter in the task dialog no longer triggers Delete.

## 0.2.1

- Icon now has a transparent background.

## 0.2.0

- Removed the in-editor Raw tab; use **Open as text** to edit the JSON.
- Priority labels are shown in English (High, Medium, Low).

## 0.1.1

- Updated development dependencies (vitest 4.1.12) to fix security advisories in `tinypool` and `@vitest/mocker`. No runtime changes.

## 0.1.0

- All user-facing text (UI, messages, command titles, description, README) is now in English.

## 0.0.2

- An empty `kanban.json` no longer shows an error: the Kanban view offers to initialize the board with the Backlog, In Progress and Done columns.

## 0.0.1

- First release: Kanban editor for `kanban.json` with a switchable Raw view.
