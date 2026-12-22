<%*
const type = await tp.system.suggester(["Projet", "Personne", "Livre"], ["projet", "personne", "livre"], true, "Quel type de note est-ce ?");
const folder = { projet: "Projets", personne: "Personnes", livre: "Livres" }[type];
await tp.file.move(`/${folder}/${tp.file.title}`);
-%>
---
type: <% type %>
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
<%* if (type === "projet") { -%>
status: en cours
due: <% tp.date.now("YYYY-MM-DD", 30) %>
<%* } else if (type === "personne") { -%>
last_contact: <% tp.date.now("YYYY-MM-DD") %>
<%* } else { -%>
author:
rating:
<%* } -%>
---

# <% tp.file.title %>

<% tp.file.cursor() %>
