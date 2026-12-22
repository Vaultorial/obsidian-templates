<%*
const topic = await tp.system.prompt("Worum geht es in der Besprechung?");
if (!topic) return;
const people = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Personen/")).map(f => f.basename).sort();
const who = people.length ? await tp.system.multi_suggester(people, people, false, "Wer kommt? Wähl so viele aus, wie du brauchst") : [];
const today = tp.date.now("YYYY-MM-DD");
await tp.file.rename(`${today} ${topic.replace(/[\\/:*?"<>|#^[\]]/g, "")}`);
-%>
---
date: <% today %>
attendees:
<%* for (const p of who ?? []) { tR += `  - "[[${p}]]"\n`; } -%>
---

# <% topic %>

## Agenda

- <% tp.file.cursor() %>

## Entscheidungen

- 

## Aufgaben

- [ ] 
