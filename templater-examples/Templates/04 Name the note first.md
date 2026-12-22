<%*
// how Obsidian names a new note, in eleven languages
const unnamed = /^(Untitled|Sin título|Unbenannt|Sans titre|Senza nome|Sem título|Naamloos|Bez nazwy|Başlıksız|Tanpa judul|無題)/;
let title = tp.file.title;
if (unnamed.test(title)) {
  title = await tp.system.prompt("What is this note called?");
  if (!title) return;
  await tp.file.rename(title);
}
-%>
# <% title %>

Created on <% tp.date.now("MMMM D, YYYY") %>.

<% tp.file.cursor() %>
