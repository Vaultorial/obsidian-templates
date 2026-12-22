<%*
const notes = app.vault.getMarkdownFiles().filter(f => !f.path.startsWith("Templates/") && f.path !== tp.file.path(true));
const pick = notes[Math.floor(Math.random() * notes.length)];
-%>
Reread today: [[<% pick.basename %>]] (last changed <% moment(pick.stat.mtime).fromNow() %>)
