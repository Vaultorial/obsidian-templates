<%*
const notes = app.vault.getMarkdownFiles().filter(f => !f.path.startsWith("Modèles/") && f.path !== tp.file.path(true));
const pick = notes[Math.floor(Math.random() * notes.length)];
-%>
À relire aujourd'hui : [[<% pick.basename %>]] (dernière modification <% moment(pick.stat.mtime).fromNow() %>)
