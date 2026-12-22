<%*
// cómo llama Obsidian a una nota nueva, en once idiomas
const unnamed = /^(Untitled|Sin título|Unbenannt|Sans titre|Senza nome|Sem título|Naamloos|Bez nazwy|Başlıksız|Tanpa judul|無題)/;
let title = tp.file.title;
if (unnamed.test(title)) {
  title = await tp.system.prompt("¿Cómo se llama esta nota?");
  if (!title) return;
  await tp.file.rename(title);
}
-%>
# <% title %>

Creada el <% tp.date.now("D [de] MMMM [de] YYYY") %>.

<% tp.file.cursor() %>
