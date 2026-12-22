<%*
const others = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Sesiones/") && f.path !== tp.file.path(true));
const last = Math.max(0, ...others.map(f => Number((f.basename.match(/^Sesión (\d+)/) ?? [])[1] ?? 0)));
const n = last + 1;
await tp.file.move(`/Sesiones/Sesión ${String(n).padStart(2, "0")}`);
-%>
---
session: <% n %>
date: <% tp.date.now("YYYY-MM-DD") %>
---

# Sesión <% n %>

<%* if (last) { tR += `Anterior: [[Sesión ${String(last).padStart(2, "0")}]]\n`; } -%>

<% tp.file.cursor() %>
