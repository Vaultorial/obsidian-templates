<%*
const type = await tp.system.suggester(["Proyecto", "Persona", "Libro"], ["proyecto", "persona", "libro"], true, "¿Qué tipo de nota es?");
const folder = { proyecto: "Proyectos", persona: "Personas", libro: "Libros" }[type];
await tp.file.move(`/${folder}/${tp.file.title}`);
-%>
---
type: <% type %>
created: <% tp.date.now("YYYY-MM-DDTHH:mm") %>
<%* if (type === "proyecto") { -%>
status: activo
due: <% tp.date.now("YYYY-MM-DD", 30) %>
<%* } else if (type === "persona") { -%>
last_contact: <% tp.date.now("YYYY-MM-DD") %>
<%* } else { -%>
author:
rating:
<%* } -%>
---

# <% tp.file.title %>

<% tp.file.cursor() %>
