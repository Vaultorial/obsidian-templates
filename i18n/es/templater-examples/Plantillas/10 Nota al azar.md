<%*
const notes = app.vault.getMarkdownFiles().filter(f => !f.path.startsWith("Plantillas/") && f.path !== tp.file.path(true));
const pick = notes[Math.floor(Math.random() * notes.length)];
-%>
Relee hoy: [[<% pick.basename %>]] (último cambio: <% moment(pick.stat.mtime).fromNow() %>)
