---
date: <% tp.file.title %>
---

# <% tp.date.now("dddd, MMMM D, YYYY", 0, tp.file.title, "YYYY-MM-DD") %>

← [[<% tp.date.now("YYYY-MM-DD", -1, tp.file.title, "YYYY-MM-DD") %>]] | [[<% tp.date.now("YYYY-MM-DD", 1, tp.file.title, "YYYY-MM-DD") %>]] →

<%*
const day = moment(tp.file.title, "YYYY-MM-DD").isoWeekday();
if (day === 1) { tR += "> [!todo] Monday\n> Plan the week in [[" + moment(tp.file.title, "YYYY-MM-DD").format("GGGG-[W]WW") + "]].\n"; }
else if (day >= 6) { tR += "> [!tip] Weekend\n> Nothing here is urgent.\n"; }
-%>

## Left over from yesterday

<%*
const y = moment(tp.file.title, "YYYY-MM-DD").subtract(1, "day").format("YYYY-MM-DD");
const file = tp.file.find_tfile("Daily/" + y);
const text = file ? await app.vault.read(file) : "";
const open = text.split("\n").filter(line => line.startsWith("- [ ] ") && line.length > 6);
tR += open.length ? open.join("\n") : "Nothing. Good.";
%>

## Today

- [ ] <% tp.file.cursor() %>

## Notes

