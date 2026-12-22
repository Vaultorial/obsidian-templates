<%*
const author = await tp.system.prompt("Auteur");
const genre = await tp.system.suggester(["Fiction", "Essai", "Histoire", "Science"], ["fiction", "essai", "histoire", "science"], false, "Genre");
const why = await tp.system.prompt("Pourquoi voulez-vous le lire ?", "", false, true);
-%>
---
author: "<% author ?? "" %>"
genre: <% genre ?? "" %>
status: à lire
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
---

# <% tp.file.title %>

**Pourquoi je veux le lire :** <% why ?? "" %>

## Notes

<% tp.file.cursor() %>
