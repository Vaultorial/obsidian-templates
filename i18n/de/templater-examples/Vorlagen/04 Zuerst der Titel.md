<%*
// so nennt Obsidian eine neue Notiz, in elf Sprachen
const unnamed = /^(Untitled|Sin título|Unbenannt|Sans titre|Senza nome|Sem título|Naamloos|Bez nazwy|Başlıksız|Tanpa judul|無題)/;
let title = tp.file.title;
if (unnamed.test(title)) {
  title = await tp.system.prompt("Wie heißt diese Notiz?");
  if (!title) return;
  await tp.file.rename(title);
}
-%>
# <% title %>

Erstellt am <% tp.date.now("D. MMMM YYYY") %>.

<% tp.file.cursor() %>
