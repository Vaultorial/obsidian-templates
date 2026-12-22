# Start Here

This vault is a working example of **Bases**, the core plugin that turns notes into database views. There is nothing to install: Bases ships with Obsidian 1.9 and later, and the kanban board needs Obsidian 1.14 or later. Every view reads the properties at the top of each note, so editing a cell in a table edits the note itself.

## What is inside

- `Bases/Library.base` reads the notes in `Books/`. Views: All books (a table with a pages total), Shelf (cards coloured by the `color` property), Reading now (a list) and Finished by genre (grouped, with the average days per book).
- `Bases/Projects.base` reads `Projects/`. Views: Board (a kanban grouped by `status`), Timeline (sorted by due date, with a days-left formula) and By area.
- `Bases/Tasks.base` reads `Tasks/`. Views: Open tasks (grouped by project, with the total estimate), Next 7 days, Overdue and Done.
- Every note in `Projects/` embeds a small base that lists only its own tasks. It uses `project == this`, so the same code block works in any project note.
- `Templates/` has a template for each kind of note, with the properties the bases expect.

## The project board

![[Projects.base#Board]]

## Reading now

![[Library.base#Reading now]]

## Adding your own notes

1. Turn on the core **Templates** plugin if it is off. The template folder is already set to `Templates`.
2. Create a note in `Books/`, `Projects/` or `Tasks/` and insert the matching template.
3. Fill in the properties. The note appears in the right views straight away.

The sample books, projects and tasks are invented. Delete them once your own notes are in. The sample dates run from early 2026 into 2027, so what the Overdue and Next 7 days views show depends on the day you open the vault.
