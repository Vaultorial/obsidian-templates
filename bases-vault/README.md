# Obsidian Bases Vault — Obsidian Template

A sample vault for Obsidian Bases: a reading library, a project board and a task list, each driven by a .base file with filters, formulas, groups and summaries. Open it and every view already has data to show.

## What is inside

- `Bases/Library.base` reads the notes in `Books/`. Views: All books (a table with a pages total), Shelf (cards coloured by the `color` property), Reading now (a list) and Finished by genre (grouped, with the average days per book).
- `Bases/Projects.base` reads `Projects/`. Views: Board (a kanban grouped by `status`), Timeline (sorted by due date, with a days-left formula) and By area.
- `Bases/Tasks.base` reads `Tasks/`. Views: Open tasks (grouped by project, with the total estimate), Next 7 days, Overdue and Done.
- Every note in `Projects/` embeds a small base that lists only its own tasks. It uses `project == this`, so the same code block works in any project note.
- `Templates/` has a template for each kind of note, with the properties the bases expect.


## Plugins

No community plugins. It uses the **Bases** core plugin (Obsidian 1.9 or later; the kanban view needs 1.14 or later) and the **Templates** core plugin, pointed at `Templates/`.

1. Unzip the download, then in Obsidian choose **Open folder as vault**.
2. Open **Start Here**.

## License

MIT. Use it, change it, share it. Attribution appreciated but not required.

Template by Vaultorial — https://vaultorial.com/obsidian-bases/
