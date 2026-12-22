<%*
const type = await tp.system.suggester(["Notiz", "Tipp", "Warnung", "Zitat", "Frage"], ["note", "tip", "warning", "quote", "question"], true, "Art des Callouts");
const text = tp.file.selection().split("\n").map(line => `> ${line}`).join("\n");
tR += `> [!${type}]\n${text}`;
%>
