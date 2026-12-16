---
date: <% tp.date.now("YYYY-MM-DD", 0, tp.file.title, "YYYY-MM-DD") %>
type: diario
---

# <% tp.date.now("dddd, D [de] MMMM [de] YYYY", 0, tp.file.title, "YYYY-MM-DD") %>

← [[<% tp.date.now("YYYY-MM-DD", -1, tp.file.title, "YYYY-MM-DD") %>]] | [[<% tp.date.now("YYYY-MM-DD", 1, tp.file.title, "YYYY-MM-DD") %>]] →

## Registro



## Gratitud

-

> [!note]- Clave del registro rápido
> `•` tarea · `×` tarea hecha · `○` evento · `–` nota · `\>` migrada (escríbelo escapado, p. ej. `\> Regar las plantas → [[2026-06-08]]`)
> Variante de Templater: el encabezado y los enlaces ant./sig. se calculan a partir del nombre del fichero. Configuración: instala Templater, define `Plantillas` como su carpeta de plantillas y apunta Preferencias → Notas diarias → Ubicación de la plantilla a este fichero en lugar de la variante core. Activa también Trigger Templater on new file creation en los ajustes de Templater, o los comandos se quedarán como texto sin procesar cuando Notas diarias cree la nota. Borra este callout de tu copia.
