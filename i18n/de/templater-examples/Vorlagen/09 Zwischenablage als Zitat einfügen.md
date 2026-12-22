<%*
const clip = (await tp.system.clipboard()) ?? "";
const source = await tp.system.prompt("Woher stammt das?", "");
tR += clip.trim().split("\n").map(line => `> ${line}`).join("\n");
if (source) tR += `\n>\n> ${source}`;
%>
