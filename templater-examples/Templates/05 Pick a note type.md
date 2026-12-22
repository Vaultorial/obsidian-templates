<%*
const type = await tp.system.suggester(["Project", "Person", "Book"], ["project", "person", "book"], true, "What kind of note is this?");
const folder = { project: "Projects", person: "People", book: "Books" }[type];
await tp.file.move(`/${folder}/${tp.file.title}`);
-%>
---
type: <% type %>
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
<%* if (type === "project") { -%>
status: active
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
