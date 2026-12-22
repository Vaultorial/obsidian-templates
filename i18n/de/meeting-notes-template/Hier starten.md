# Hier starten

Willkommen. Dieser Vault ist ein System für Besprechungsnotizen für Obsidian: fünf fertige Vorlagen (Teammeeting, 1-on-1, Kundengespräch, Daily Stand-up, Retrospektive), ein Dataview-Dashboard, das jede Besprechung und jeden unerledigten Aktionspunkt findet, und sechs ausgefüllte Beispielbesprechungen aus einem zusammenhängenden Projekt, damit du das System arbeiten siehst, bevor du es übernimmst.

## Wie der Vault aufgebaut ist

- `Vorlagen/` — das Produkt. [[Teammeeting]], [[1-on-1]], [[Kundengespräch]], [[Daily Stand-up]] und [[Retrospektive]], jede mit strukturiertem Frontmatter (`type`, `date`, `project`, `attendees`). Die ersten drei haben dieselben vier Abschnitte (Agenda, Notizen, Entscheidungen, Aktionspunkte); Stand-up und Retrospektive haben eigene.
- `Besprechungen/` — eine Notiz pro Besprechung, benannt `YYYY-MM-DD Thema`. Die Beispiele folgen einem Beratungsprojekt (dem Aufbau eines Kundenportals für einen Versicherungskunden) über einen Kickoff, ein 1-on-1, ein Kundengespräch, ein Daily Stand-up, einen Sprint-Review und eine Retrospektive.
- [[Besprechungs-Dashboard]] — Dataview-Rollups: jüngste Besprechungen, Besprechungen nach Typ, nach Projekt und alle offenen Aktionspunkte an einem Ort.

## Konventionen, die das Dashboard funktionieren lassen

- `type` ist einer von: `teammeeting`, `one-on-one`, `kundengespräch`, `standup`, `retrospective`. Kleingeschrieben, exakt.
- `project` ist ein kurzes Klartext-Label ("Kundenportal"). Überall identisch schreiben — das Dashboard gruppiert danach.
- Aktionspunkte werden im Format des Tasks-Plugins geschrieben: `- [ ] Verantwortlich — was er tut 📅 2026-06-15`. Dieser Vault braucht nur den Kästchen-Teil (Dataview liest ihn), aber die Datumssyntax bedeutet, dass du diese Zeilen in einen GTD-Vault mit dem Tasks-Plugin — wie unseren GTD-Aufgaben-Vault — fallen lassen kannst, und sie werden unverändert als Aufgaben mit Fälligkeitsdatum erfasst.
- Entscheidungen bekommen einen eigenen Abschnitt. Sechs Monate später liest niemand die Notizen erneut; man sucht danach, was entschieden wurde.

## Plugins zum Aktivieren

1. **Dataview** (erforderlich) — Einstellungen → Externe Erweiterungen → Durchsuchen → "Dataview". Treibt das Dashboard an.
2. **Templater** (optional) — wenn du Templater bereits nutzt, richte es auf `Vorlagen/` und tausch die Variablen `{{date}}` und `{{title}}` gegen deine bevorzugten dynamischen Befehle. Die Vorlagen kommen in Core-Templates-Syntax, damit sie sofort funktionieren.

Das Core-Plugin **Vorlagen** ist bereits aktiviert und auf `Vorlagen/` gerichtet.

## Erste Schritte

1. Aktiviere Dataview und öffne das [[Besprechungs-Dashboard]] in der Leseansicht — jeder Abschnitt sollte durch die sechs Beispielbesprechungen gefüllt sein.
2. Öffne [[2026-05-04 Kickoff Kundenportal]], um eine ausgefüllte Notiz neben ihrer Vorlage zu sehen.
3. Vor deiner nächsten Besprechung: Erstelle eine Notiz in `Besprechungen/`, benannt mit Datum und Thema, füge die passende Vorlage ein (Befehlspalette → "Vorlagen: Vorlage einfügen") und fülle das Frontmatter.
4. Während der Besprechung nur in Notizen/Entscheidungen/Aktionspunkte schreiben. Danach eine Minute investieren, um jedem Aktionspunkt einen Verantwortlichen und ein Datum zu geben.
5. Lösche die Beispielbesprechungen, sobald du ein paar eigene hast.
