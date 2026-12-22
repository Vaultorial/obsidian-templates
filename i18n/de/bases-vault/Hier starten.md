# Hier starten

Dieser Vault ist ein funktionierendes Beispiel für **Basen**, die Obsidian-Erweiterung, die Notizen in Datenbankansichten verwandelt. Du musst nichts installieren: Basen ist ab Obsidian 1.9 dabei, das Kanban-Board braucht Obsidian 1.14 oder neuer. Jede Ansicht liest die Eigenschaften oben in jeder Notiz. Wenn du also eine Zelle in einer Tabelle änderst, änderst du die Notiz selbst.

## Was drin ist

- `Basen/Bibliothek.base` liest die Notizen in `Bücher/`. Ansichten: Alle Bücher (eine Tabelle mit Seitensumme), Regal (Karten in der Farbe der Eigenschaft `color`), Lese ich gerade (eine Liste) und Gelesen nach Genre (gruppiert, mit den durchschnittlichen Tagen pro Buch).
- `Basen/Projekte.base` liest `Projekte/`. Ansichten: Board (ein nach `status` gruppiertes Kanban), Zeitplan (nach Fälligkeit sortiert, mit einer Formel für die verbleibenden Tage) und Nach Bereich.
- `Basen/Aufgaben.base` liest `Aufgaben/`. Ansichten: Offene Aufgaben (nach Projekt gruppiert, mit der geschätzten Gesamtzeit), Nächste 7 Tage, Überfällig und Erledigt.
- Jede Notiz in `Projekte/` bettet eine kleine Base ein, die nur ihre eigenen Aufgaben zeigt. Sie nutzt `project == this`, deshalb funktioniert derselbe Codeblock in jeder Projektnotiz.
- In `Vorlagen/` liegt für jede Notizart eine Vorlage mit den Eigenschaften, die die Basen erwarten.

## Das Projekt-Board

![[Projekte.base#Board]]

## Lese ich gerade

![[Bibliothek.base#Lese ich gerade]]

## Eigene Notizen hinzufügen

1. Aktiviere die Obsidian-Erweiterung **Vorlagen**, falls sie aus ist. Der Vorlagenordner ist schon auf `Vorlagen` gesetzt.
2. Lege eine Notiz in `Bücher/`, `Projekte/` oder `Aufgaben/` an und füge die passende Vorlage ein.
3. Fülle die Eigenschaften aus. Die Notiz erscheint sofort in den richtigen Ansichten.

Die Beispielbücher, -projekte und -aufgaben sind erfunden. Lösche sie, sobald deine eigenen Notizen da sind. Die Beispieldaten reichen von Anfang 2026 bis 2027. Was die Ansichten Überfällig und Nächste 7 Tage zeigen, hängt also vom Tag ab, an dem du den Vault öffnest.
