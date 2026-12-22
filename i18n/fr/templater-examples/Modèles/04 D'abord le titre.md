<%*
// le nom qu'Obsidian donne à une nouvelle note, en onze langues
const unnamed = /^(Untitled|Sin título|Unbenannt|Sans titre|Senza nome|Sem título|Naamloos|Bez nazwy|Başlıksız|Tanpa judul|無題)/;
let title = tp.file.title;
if (unnamed.test(title)) {
  title = await tp.system.prompt("Comment s'appelle cette note ?");
  if (!title) return;
  await tp.file.rename(title);
}
-%>
# <% title %>

Créée le <% tp.date.now("D MMMM YYYY") %>.

<% tp.file.cursor() %>
