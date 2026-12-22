<%*
const notes = app.vault.getMarkdownFiles().filter(f => !f.path.startsWith("Vorlagen/") && f.path !== tp.file.path(true));
const pick = notes[Math.floor(Math.random() * notes.length)];
-%>
Heute noch einmal lesen: [[<% pick.basename %>]] (zuletzt geändert <% moment(pick.stat.mtime).fromNow() %>)
