---
date: <% tp.file.title %>
---

# <% tp.date.now("dddd, D. MMMM YYYY", 0, tp.file.title, "YYYY-MM-DD") %>

← [[<% tp.date.now("YYYY-MM-DD", -1, tp.file.title, "YYYY-MM-DD") %>]] | [[<% tp.date.now("YYYY-MM-DD", 1, tp.file.title, "YYYY-MM-DD") %>]] →

<%*
const day = moment(tp.file.title, "YYYY-MM-DD").isoWeekday();
if (day === 1) { tR += "> [!todo] Montag\n> Plane die Woche in [[" + moment(tp.file.title, "YYYY-MM-DD").format("GGGG-[W]WW") + "]].\n"; }
else if (day >= 6) { tR += "> [!tip] Wochenende\n> Hier ist nichts dringend.\n"; }
-%>

## Offen von gestern

<%*
const y = moment(tp.file.title, "YYYY-MM-DD").subtract(1, "day").format("YYYY-MM-DD");
const file = tp.file.find_tfile("Tagesnotizen/" + y);
const text = file ? await app.vault.read(file) : "";
const open = text.split("\n").filter(line => line.startsWith("- [ ] ") && line.length > 6);
tR += open.length ? open.join("\n") : "Nichts. Gut so.";
%>

## Heute

- [ ] <% tp.file.cursor() %>

## Notizen

