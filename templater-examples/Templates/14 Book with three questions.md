<%*
const author = await tp.system.prompt("Author");
const genre = await tp.system.suggester(["Fiction", "Essay", "History", "Science"], ["fiction", "essay", "history", "science"], false, "Genre");
const why = await tp.system.prompt("Why do you want to read it?", "", false, true);
-%>
---
author: "<% author ?? "" %>"
genre: <% genre ?? "" %>
status: to read
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
---

# <% tp.file.title %>

**Why I want to read it:** <% why ?? "" %>

## Notes

<% tp.file.cursor() %>
