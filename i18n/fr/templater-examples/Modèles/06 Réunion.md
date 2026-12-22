<%*
const topic = await tp.system.prompt("Quel est le sujet de la réunion ?");
if (!topic) return;
const people = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Personnes/")).map(f => f.basename).sort();
const who = people.length ? await tp.system.multi_suggester(people, people, false, "Qui vient ? Choisissez autant de personnes qu'il faut") : [];
const today = tp.date.now("YYYY-MM-DD");
await tp.file.rename(`${today} ${topic.replace(/\s*[\\/:*?"<>|#^[\]]/g, "")}`);
-%>
---
date: <% today %>
attendees:
<%* for (const p of who ?? []) { tR += `  - "[[${p}]]"\n`; } -%>
---

# <% topic %>

## Ordre du jour

- <% tp.file.cursor() %>

## Décisions

- 

## Actions

- [ ] 
