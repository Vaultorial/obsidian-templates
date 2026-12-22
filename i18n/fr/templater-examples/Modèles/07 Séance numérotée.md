<%*
const others = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Séances/") && f.path !== tp.file.path(true));
const last = Math.max(0, ...others.map(f => Number((f.basename.match(/^Séance (\d+)/) ?? [])[1] ?? 0)));
const n = last + 1;
await tp.file.move(`/Séances/Séance ${String(n).padStart(2, "0")}`);
-%>
---
session: <% n %>
date: <% tp.date.now("YYYY-MM-DD") %>
---

# Séance <% n %>

<%* if (last) { tR += `Précédente : [[Séance ${String(last).padStart(2, "0")}]]\n`; } -%>

<% tp.file.cursor() %>
