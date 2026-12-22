<%*
const topic = await tp.system.prompt("¿De qué va la reunión?");
if (!topic) return;
const people = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("Personas/")).map(f => f.basename).sort();
const who = people.length ? await tp.system.multi_suggester(people, people, false, "¿Quién viene? Elige a todos los que necesites") : [];
const today = tp.date.now("YYYY-MM-DD");
await tp.file.rename(`${today} ${topic.replace(/[\\/:*?¿¡"<>|#^[\]]/g, "")}`);
-%>
---
date: <% today %>
attendees:
<%* for (const p of who ?? []) { tR += `  - "[[${p}]]"\n`; } -%>
---

# <% topic %>

## Orden del día

- <% tp.file.cursor() %>

## Decisiones

- 

## Tareas

- [ ] 
