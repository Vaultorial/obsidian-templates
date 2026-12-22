<%*
const type = await tp.system.suggester(["Note", "Astuce", "Avertissement", "Citation", "Question"], ["note", "tip", "warning", "quote", "question"], true, "Type de callout");
const text = tp.file.selection().split("\n").map(line => `> ${line}`).join("\n");
tR += `> [!${type}]\n${text}`;
%>
