---
start: <% moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek").format("YYYY-MM-DD") %>
end: <% moment(tp.file.title, "GGGG-[W]WW").endOf("isoWeek").format("YYYY-MM-DD") %>
---

# Week <% moment(tp.file.title, "GGGG-[W]WW").format("W, GGGG") %>

<%*
const monday = moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek");
for (let i = 0; i < 7; i++) {
  const d = monday.clone().add(i, "days");
  tR += `- ${d.format("ddd D")}: [[${d.format("YYYY-MM-DD")}]]\n`;
}
-%>

## What went well

<% tp.file.cursor() %>

## What to change next week

