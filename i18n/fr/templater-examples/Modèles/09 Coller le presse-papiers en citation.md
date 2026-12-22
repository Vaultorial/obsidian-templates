<%*
const clip = (await tp.system.clipboard()) ?? "";
const source = await tp.system.prompt("D'où vient ce texte ?", "");
tR += clip.trim().split("\n").map(line => `> ${line}`).join("\n");
if (source) tR += `\n>\n> ${source}`;
%>
