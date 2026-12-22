---
start: <% moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek").format("YYYY-MM-DD") %>
end: <% moment(tp.file.title, "GGGG-[W]WW").endOf("isoWeek").format("YYYY-MM-DD") %>
---

# Kalenderwoche <% moment(tp.file.title, "GGGG-[W]WW").format("W/GGGG") %>

<%*
const monday = moment(tp.file.title, "GGGG-[W]WW").startOf("isoWeek");
for (let i = 0; i < 7; i++) {
  const d = monday.clone().add(i, "days");
  tR += `- ${d.format("dd D.")}: [[${d.format("YYYY-MM-DD")}]]\n`;
}
-%>

## Was gut lief

<% tp.file.cursor() %>

## Was sich nächste Woche ändern soll

