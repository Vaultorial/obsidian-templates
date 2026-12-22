<%*
const author = await tp.system.prompt("Autor oder Autorin");
const genre = await tp.system.suggester(["Roman", "Essay", "Geschichte", "Wissenschaft"], ["Roman", "Essay", "Geschichte", "Wissenschaft"], false, "Genre");
const why = await tp.system.prompt("Warum willst du es lesen?", "", false, true);
-%>
---
author: "<% author ?? "" %>"
genre: <% genre ?? "" %>
status: ungelesen
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
---

# <% tp.file.title %>

**Warum ich es lesen will:** <% why ?? "" %>

## Notizen

<% tp.file.cursor() %>
