<%*
const author = await tp.system.prompt("Autor");
const genre = await tp.system.suggester(["Ficción", "Ensayo", "Historia", "Ciencia"], ["ficción", "ensayo", "historia", "ciencia"], false, "Género");
const why = await tp.system.prompt("¿Por qué quieres leerlo?", "", false, true);
-%>
---
author: "<% author ?? "" %>"
genre: <% genre ?? "" %>
status: por leer
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
---

# <% tp.file.title %>

**Por qué quiero leerlo:** <% why ?? "" %>

## Notas

<% tp.file.cursor() %>
