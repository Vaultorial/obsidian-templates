# Start Here

Fourteen Templater templates, each built around one trick. Try them here, then copy the ones you like into your own vault. Every template was run in Obsidian 1.14 with Templater 2.27 before it went into this vault.

## Set up in two minutes

1. Install **Templater** from **Settings → Community plugins → Browse**. The settings are already in this vault: the template folder is `Templates/`, and three folders have their own template.
2. To let those three folders work on their own, open Templater's settings and turn on **Trigger Templater on new file creation**. Obsidian asks you to confirm, because from then on code in new notes runs by itself. This switch belongs to each device, so turn it on again on your phone if you want it there.
3. Open the command palette and run **Templater: Create new note from template**.

> [!warning] Read templates before you run them
> A Templater template can run any JavaScript, including code that changes or deletes files. Every template here is short enough to read first. Do the same with any you download elsewhere.

## The templates

| Template | What it shows | Asks you something |
| --- | --- | :-: |
| [[01 Dates to copy]] | eleven date formats to copy | no |
| [[02 Daily note]] | dates from the file name, yesterday's open tasks, text by weekday | no |
| [[03 Weekly note]] | the seven days of a week, from a name like `2026-W52` | no |
| [[04 Name the note first]] | ask for a title and rename the note | yes |
| [[05 Pick a note type]] | a menu that moves the note and changes its properties | yes |
| [[06 Meeting]] | pick several people from your notes | yes |
| [[07 Numbered session]] | find the highest number in a folder and take the next one | no |
| [[08 Turn selection into a callout]] | work with the selected text | yes |
| [[09 Paste clipboard as a quote]] | read the clipboard | yes |
| [[10 Random note]] | pick an old note to reread | no |
| [[11 List of notes in this folder]] | write a list of links | no |
| [[12 Update a property]] | change properties of a note that already exists | no |
| [[13 Note with a shared footer]] | reuse one block in many templates | no |
| [[14 Book with three questions]] | three prompts in a row, one with several lines | yes |

## Try these three first

1. With step 2 done, create a note in `Daily/` named `2026-12-21`. It comes with links to the day before and after, and the two tasks left open in the sample note of December 20. Then make one with today's date.
2. Run **Templater: Create new note from template** and choose [[06 Meeting]]. Pick two people from the list.
3. Select a paragraph in any note, run **Templater: Open insert template modal** and choose [[08 Turn selection into a callout]].

## If something goes wrong

- **You see `<% ... %>` in your note.** The code did not run. Run **Templater: Replace templates in the active file**.
- **"Invalid reference date format", or "Invalid date" in the note.** The name of the note has to match the format in the template: `2026-12-22` for a daily note, `2026-W52` for a weekly one.
- **The template asks something and you press Esc.** Templates 04 and 06 stop without writing anything.
