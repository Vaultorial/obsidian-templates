---
date: <% tp.date.now("YYYY-MM-DD", 0, tp.file.title, "YYYY-MM-DD") %>
type: tagesnotiz
---

# <% tp.date.now("dddd, D. MMMM YYYY", 0, tp.file.title, "YYYY-MM-DD") %>

← [[<% tp.date.now("YYYY-MM-DD", -1, tp.file.title, "YYYY-MM-DD") %>]] | [[<% tp.date.now("YYYY-MM-DD", 1, tp.file.title, "YYYY-MM-DD") %>]] →

## Agenda

-

## Aufgaben

- [ ] 

## Protokoll

-

## Dankbarkeit

-

> [!note]- Wie diese Vorlage funktioniert
> Dies ist die **Templater**-Variante. Die Daten werden aus dem Dateinamen der Notiz berechnet — sie funktioniert also unabhängig davon, ob die heutige Notiz geöffnet oder eine für nächsten Dienstag angelegt wird. Einrichtung: Templater installieren, `Vorlagen` als Vorlagenordner setzen und diese Datei unter Einstellungen → Tägliche Notizen als Vorlage auswählen. Außerdem in den Templater-Einstellungen Trigger Templater on new file creation einschalten, sonst bleiben die Befehle als Rohtext stehen, wenn Tägliche Notizen die Notiz anlegt. Diesen Callout aus der eigenen Kopie löschen.
