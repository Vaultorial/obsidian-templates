<%*
const type = await tp.system.suggester(["Note", "Tip", "Warning", "Quote", "Question"], ["note", "tip", "warning", "quote", "question"], true, "Callout type");
const text = tp.file.selection().split("\n").map(line => `> ${line}`).join("\n");
tR += `> [!${type}]\n${text}`;
%>
