# Empieza aquí

Catorce plantillas de Templater, cada una construida alrededor de un truco. Pruébalas aquí y luego copia en tu propio vault las que te gusten. Todas se ejecutaron en Obsidian 1.14 con Templater 2.27 antes de entrar en este vault.

## Prepáralo en dos minutos

1. Instala **Templater** desde **Preferencias → Complementos comunitarios → Buscar**. Los ajustes ya están en este vault: la carpeta de plantillas es `Plantillas/`, y tres carpetas tienen su propia plantilla.
2. Para que esas tres carpetas funcionen solas, abre los ajustes de Templater y activa **Trigger Templater on new file creation**. Obsidian te pide que lo confirmes, porque desde ese momento el código de las notas nuevas se ejecuta solo. Este interruptor es de cada dispositivo, así que actívalo también en el móvil si lo quieres allí.
3. Abre la paleta de comandos y ejecuta **Templater: Create new note from template**.

> [!warning] Lee las plantillas antes de ejecutarlas
> Una plantilla de Templater puede ejecutar cualquier JavaScript, incluido código que cambia o borra archivos. Todas las de aquí son lo bastante cortas para leerlas antes. Haz lo mismo con las que descargues de otros sitios.

## Las plantillas

| Plantilla | Qué enseña | Te pregunta algo |
| --- | --- | :-: |
| [[01 Fechas para copiar]] | once formatos de fecha para copiar | no |
| [[02 Nota diaria]] | fechas a partir del nombre del archivo, tareas abiertas de ayer, texto según el día | no |
| [[03 Nota semanal]] | los siete días de una semana, a partir de un nombre como `2026-W52` | no |
| [[04 Primero el título]] | pedir un título y renombrar la nota | sí |
| [[05 Elegir el tipo de nota]] | un menú que mueve la nota y cambia sus propiedades | sí |
| [[06 Reunión]] | elegir a varias personas de tus notas | sí |
| [[07 Sesión numerada]] | buscar el número más alto de una carpeta y tomar el siguiente | no |
| [[08 Convertir la selección en callout]] | trabajar con el texto seleccionado | sí |
| [[09 Pegar el portapapeles como cita]] | leer el portapapeles | sí |
| [[10 Nota al azar]] | elegir una nota antigua para releerla | no |
| [[11 Lista de notas de esta carpeta]] | escribir una lista de enlaces | no |
| [[12 Actualizar una propiedad]] | cambiar propiedades de una nota que ya existe | no |
| [[13 Nota con pie compartido]] | reutilizar un bloque en muchas plantillas | no |
| [[14 Libro con tres preguntas]] | tres preguntas seguidas, una con varias líneas | sí |

## Prueba primero estas tres

1. Con el paso 2 hecho, crea en `Diario/` una nota llamada `2026-12-21`. Sale con enlaces al día anterior y al siguiente, y con las dos tareas que quedaron abiertas en la nota de ejemplo del 20 de diciembre. Luego crea otra con la fecha de hoy.
2. Ejecuta **Templater: Create new note from template** y elige [[06 Reunión]]. Elige a dos personas de la lista.
3. Selecciona un párrafo de cualquier nota, ejecuta **Templater: Open insert template modal** y elige [[08 Convertir la selección en callout]].

## Si algo va mal

- **Ves `<% ... %>` en tu nota.** El código no se ha ejecutado. Ejecuta **Templater: Replace templates in the active file**.
- **Sale «Invalid reference date format» o «Fecha inválida».** El nombre de la nota tiene que coincidir con el formato de la plantilla: `YYYY-MM-DD` en la nota diaria y `GGGG-[W]WW`, como `2026-W52`, en la semanal.
- **La plantilla pregunta algo y pulsas Esc.** Las plantillas 04 y 06 se detienen sin escribir nada.
