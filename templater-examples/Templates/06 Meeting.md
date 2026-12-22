<%*
const topic = await tp.system.prompt("What is the meeting about?");
if (!topic) return;
const people = app.vault.getMarkdownFiles().filter(f => f.path.startsWith("People/")).map(f => f.basename).sort();
const who = people.length ? await tp.system.multi_suggester(people, people, false, "Who is coming? Pick as many as you need") : [];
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

## Decisions

- 

## Action items

- [ ] 
