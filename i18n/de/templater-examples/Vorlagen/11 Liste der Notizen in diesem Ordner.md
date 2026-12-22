## In diesem Ordner

<%*
const folder = tp.file.folder(true);
const files = app.vault.getMarkdownFiles().filter(f => f.parent.path === folder && f.path !== tp.file.path(true)).sort((a, b) => a.basename.localeCompare(b.basename));
tR += files.map(f => `- [[${f.basename}]]`).join("\n");
%>
