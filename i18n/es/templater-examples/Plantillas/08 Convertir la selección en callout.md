<%*
const type = await tp.system.suggester(["Nota", "Consejo", "Advertencia", "Cita", "Pregunta"], ["note", "tip", "warning", "quote", "question"], true, "Tipo de callout");
const text = tp.file.selection().split("\n").map(line => `> ${line}`).join("\n");
tR += `> [!${type}]\n${text}`;
%>
