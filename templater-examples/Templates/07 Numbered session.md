<%*
const others = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Sessions/") && f.path !== tp.file.path(true));
const last = Math.max(0, ...others.map(f => Number((f.basename.match(/^Session (\d+)/) ?? [])[1] ?? 0)));
const n = last + 1;
await tp.file.move(`/Sessions/Session ${String(n).padStart(2, "0")}`);
-%>
---
session: <% n %>
date: <% tp.date.now("YYYY-MM-DD") %>
---

# Session <% n %>

<%* if (last) { tR += `Previous: [[Session ${String(last).padStart(2, "0")}]]\n`; } -%>

<% tp.file.cursor() %>
