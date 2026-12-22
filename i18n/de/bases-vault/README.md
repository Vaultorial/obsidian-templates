# Obsidian-Basen-Vault — Obsidian-Vorlage

Ein Beispiel-Vault für Obsidian Basen (Bases): eine Lesebibliothek, ein Projekt-Board und eine Aufgabenliste, jeweils gesteuert von einer .base-Datei mit Filtern, Formeln, Gruppen und Zusammenfassungen. Öffne ihn, und jede Ansicht hat schon Daten.

## Was drin ist

- `Basen/Bibliothek.base` liest die Notizen in `Bücher/`. Ansichten: Alle Bücher (eine Tabelle mit Seitensumme), Regal (Karten in der Farbe der Eigenschaft `color`), Lese ich gerade (eine Liste) und Gelesen nach Genre (gruppiert, mit den durchschnittlichen Tagen pro Buch).
- `Basen/Projekte.base` liest `Projekte/`. Ansichten: Board (ein nach `status` gruppiertes Kanban), Zeitplan (nach Fälligkeit sortiert, mit einer Formel für die verbleibenden Tage) und Nach Bereich.
- `Basen/Aufgaben.base` liest `Aufgaben/`. Ansichten: Offene Aufgaben (nach Projekt gruppiert, mit der geschätzten Gesamtzeit), Nächste 7 Tage, Überfällig und Erledigt.
- Jede Notiz in `Projekte/` bettet eine kleine Base ein, die nur ihre eigenen Aufgaben zeigt. Sie nutzt `project == this`, deshalb funktioniert derselbe Codeblock in jeder Projektnotiz.
- In `Vorlagen/` liegt für jede Notizart eine Vorlage mit den Eigenschaften, die die Basen erwarten.


## Plugins

Keine Community-Plugins. Genutzt werden die Obsidian-Erweiterung **Basen** (Obsidian 1.9 oder neuer, die Kanban-Ansicht braucht 1.14 oder neuer) und die Obsidian-Erweiterung **Vorlagen** mit dem Ordner `Vorlagen/`.

1. Entpacke den Download und wähle in Obsidian **Ordner als Vault öffnen**.
2. Öffne **Hier starten**.

## Lizenz

MIT. Nutze, ändere und teile ihn. Eine Nennung freut uns, ist aber keine Pflicht.

Vorlage von Vaultorial — https://vaultorial.com/de/obsidian-bases/
