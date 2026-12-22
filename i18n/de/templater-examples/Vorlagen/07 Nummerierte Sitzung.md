<%*
const others = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Sitzungen/") && f.path !== tp.file.path(true));
const last = Math.max(0, ...others.map(f => Number((f.basename.match(/^Sitzung (\d+)/) ?? [])[1] ?? 0)));
const n = last + 1;
await tp.file.move(`/Sitzungen/Sitzung ${String(n).padStart(2, "0")}`);
-%>
---
session: <% n %>
date: <% tp.date.now("YYYY-MM-DD") %>
---

# Sitzung <% n %>

<%* if (last) { tR += `Vorherige: [[Sitzung ${String(last).padStart(2, "0")}]]\n`; } -%>

<% tp.file.cursor() %>
