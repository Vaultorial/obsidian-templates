<%*
const type = await tp.system.suggester(["Projekt", "Person", "Buch"], ["projekt", "person", "buch"], true, "Was für eine Notiz ist das?");
const folder = { projekt: "Projekte", person: "Personen", buch: "Bücher" }[type];
await tp.file.move(`/${folder}/${tp.file.title}`);
-%>
---
type: <% type %>
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
<%* if (type === "projekt") { -%>
status: aktiv
due: <% tp.date.now("YYYY-MM-DD", 30) %>
<%* } else if (type === "person") { -%>
last_contact: <% tp.date.now("YYYY-MM-DD") %>
<%* } else { -%>
author:
rating:
<%* } -%>
---

# <% tp.file.title %>

<% tp.file.cursor() %>
