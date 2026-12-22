# Hier starten

Vierzehn Templater-Vorlagen, jede um einen Trick herum gebaut. Probier sie hier aus und kopier dann die, die dir gefallen, in deinen eigenen Vault. Jede Vorlage lief in Obsidian 1.14 mit Templater 2.27, bevor sie in diesen Vault kam.

## In zwei Minuten eingerichtet

1. Installiere **Templater** unter **Einstellungen → Externe Erweiterungen → Durchsuchen**. Die Einstellungen liegen schon in diesem Vault: Der Vorlagenordner ist `Vorlagen/`, und drei Ordner haben ihre eigene Vorlage.
2. Damit diese drei Ordner von allein funktionieren, öffne die Einstellungen von Templater und schalte **Trigger Templater on new file creation** ein. Obsidian fragt nach einer Bestätigung, denn von da an läuft Code in neuen Notizen automatisch. Der Schalter gilt nur für das jeweilige Gerät. Schalte ihn also auch auf dem Handy ein, wenn du ihn dort brauchst.
3. Öffne die Befehlspalette und führ **Templater: Create new note from template** aus.

> [!warning] Lies Vorlagen, bevor du sie ausführst
> Eine Templater-Vorlage kann beliebiges JavaScript ausführen, auch Code, der Dateien ändert oder löscht. Jede Vorlage hier ist kurz genug, um sie vorher zu lesen. Mach das auch mit allen, die du anderswo herunterlädst.

## Die Vorlagen

| Vorlage | Was sie zeigt | Fragt dich etwas |
| --- | --- | :-: |
| [[01 Datumsformate zum Kopieren]] | elf Datumsformate zum Kopieren | nein |
| [[02 Tagesnotiz]] | Datumsangaben aus dem Dateinamen, offene Aufgaben von gestern, Text je nach Wochentag | nein |
| [[03 Wochennotiz]] | die sieben Tage einer Woche, aus einem Namen wie `2026-W52` | nein |
| [[04 Zuerst der Titel]] | nach einem Titel fragen und die Notiz umbenennen | ja |
| [[05 Notiztyp auswählen]] | ein Menü, das die Notiz verschiebt und ihre Eigenschaften anpasst | ja |
| [[06 Besprechung]] | mehrere Personen aus deinen Notizen auswählen | ja |
| [[07 Nummerierte Sitzung]] | die höchste Nummer in einem Ordner finden und die nächste nehmen | nein |
| [[08 Auswahl in Callout umwandeln]] | mit dem markierten Text arbeiten | ja |
| [[09 Zwischenablage als Zitat einfügen]] | die Zwischenablage lesen | ja |
| [[10 Zufällige Notiz]] | eine alte Notiz zum Wiederlesen heraussuchen | nein |
| [[11 Liste der Notizen in diesem Ordner]] | eine Liste mit Links schreiben | nein |
| [[12 Eigenschaft aktualisieren]] | Eigenschaften einer vorhandenen Notiz ändern | nein |
| [[13 Notiz mit gemeinsamer Fußzeile]] | einen Baustein in vielen Vorlagen wiederverwenden | nein |
| [[14 Buch mit drei Fragen]] | drei Fragen nacheinander, eine davon mehrzeilig | ja |

## Probier zuerst diese drei

1. Wenn Schritt 2 erledigt ist, leg in `Tagesnotizen/` eine Notiz namens `2026-12-21` an. Sie enthält gleich Links zum Tag davor und danach und die zwei Aufgaben, die in der Beispielnotiz vom 20. Dezember offen geblieben sind. Leg danach eine mit dem heutigen Datum an.
2. Führ **Templater: Create new note from template** aus und wähl [[06 Besprechung]]. Such dir zwei Personen aus der Liste aus.
3. Markier in einer beliebigen Notiz einen Absatz, führ **Templater: Open insert template modal** aus und wähl [[08 Auswahl in Callout umwandeln]].

## Wenn etwas nicht klappt

- **In deiner Notiz steht `<% ... %>`.** Der Code ist nicht gelaufen. Führ **Templater: Replace templates in the active file** aus.
- **„Invalid reference date format“ oder „Invalid date“ in der Notiz.** Der Name der Notiz muss zum Format in der Vorlage passen: `2026-12-22` für eine Tagesnotiz, `2026-W52` für eine Wochennotiz.
- **Die Vorlage fragt etwas, und du drückst Esc.** Die Vorlagen 04 und 06 brechen ab, ohne etwas zu schreiben.
