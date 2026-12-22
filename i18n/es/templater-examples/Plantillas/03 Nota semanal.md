---
start: <% moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek").format("YYYY-MM-DD") %>
end: <% moment(tp.file.title, "GGGG-[W]WW").endOf("isoWeek").format("YYYY-MM-DD") %>
---

# Semana <% moment(tp.file.title, "GGGG-[W]WW").format("W [de] GGGG") %>

<%*
const monday = moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek");
for (let i = 0; i < 7; i++) {
  const d = monday.clone().add(i, "days");
  tR += `- ${d.format("ddd D")}: [[${d.format("YYYY-MM-DD")}]]\n`;
}
-%>

## Qué ha ido bien

<% tp.file.cursor() %>

## Qué cambiar la semana que viene

