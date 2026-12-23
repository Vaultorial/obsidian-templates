# Hier starten

Willkommen. Dieser Vault ist ein Journal nach dem Prinzip des **Rapid Logging aus dem Bullet Journal**: kurze Zeilen mit Symbol davor statt Aufsätze, ein winziger Dankbarkeitsabschnitt pro Tag und ein Monatsrückblick, der die Tage zusammennäht. Zwei echte Wochen an Einträgen (25. Mai – 7. Juni 2026) und der fertige Mai-Rückblick liegen bei, damit der Rhythmus spürbar wird, bevor das erste Wort geschrieben ist.

## Der Rapid-Logging-Schlüssel

Eine Zeile pro Punkt, Symbol zuerst:

•  offene Aufgabe
×  erledigte Aufgabe
○  Ereignis (ist passiert, verlangt nichts)
–  Notiz, Beobachtung, loser Gedanke
\> Aufgabe auf einen anderen Tag migriert

> [!important] Die eine Obsidian-Eigenheit
> Das Migrationssymbol als `\>` tippen (Backslash + spitze Klammer). Ein nacktes `>` am Zeilenanfang wird in Obsidian zum Zitatblock; der Backslash lässt es in der Leseansicht ein schlichtes `>` bleiben. Jede Migration auf einen Tag zeigen lassen: `\> Deckel reparieren → [[2026-06-06]]`, dann die Aufgabe an jenem Tag neu als `•` eintragen. Die Beispiele zeigen das viermal — einer Auflaufform lässt sich durch [[2026-05-25]] → [[2026-05-26]] folgen.

## Wie der Vault aufgebaut ist

- `Journal/2026/05/` und `Journal/2026/06/` — Einträge mit Namen `YYYY-MM-DD`, ein Ordner pro Monat, plus der Monatsrückblick (`2026-05 Rückblick`).
- `Vorlagen/` — Eintragsvorlagen in drei Geschmacksrichtungen (Bullet Journal, Fließtext-Journal und Templater mit Links zu gestern/morgen) sowie eine Vorlage `Monatsrückblick`.

Das Core-Plugin **Tägliche Notizen** ist so eingerichtet, dass der heutige Eintrag automatisch im richtigen Monatsordner entsteht (Format `YYYY/MM/YYYY-MM-DD`), vorausgefüllt aus der Bullet-Journal-Vorlage.

## Erste Schritte

1. Die zwei Beispielwochen der Reihe nach lesen, beginnend bei [[2026-05-25]]. Auf die Kürze der Zeilen achten — genau diese Kürze hält ein Journal an müden Tagen am Leben.
2. [[2026-05 Rückblick]] lesen, um zu sehen, *wofür* die Tageseinträge da sind.
3. Auf das Kalender-Symbol in der Seitenleiste klicken: Der heutige Eintrag erscheint, Schlüssel inklusive. Drei Zeilen und eine Dankbarkeit eintragen. Fertig.
4. Am letzten Tag des Monats `2026-06 Rückblick` in `Journal/2026/06/` aus der Vorlage `Monatsrückblick` anlegen.

## Plugins

Keine erforderlich. Optional:

- **Templater** — treibt die Variante `Journaleintrag (Templater)` mit automatischen Links zu gestern/morgen an. Installieren, `Vorlagen` als Vorlagenordner setzen und die Vorlagen-Einstellung von Daily notes auf diese Variante umstellen. Aktiviere danach in den Templater-Einstellungen **Trigger Templater on new file creation** (standardmäßig aus). Sonst bleiben die `<% %>`-Tags in neuen Notizen als reiner Text stehen.

> [!tip] Die Messlatte senken
> Ein Zwei-Zeilen-Eintrag ist eine gehaltene Gewohnheit; ein leerer Tag ist auch in Ordnung — nur nachträglich keine Fiktion auffüllen. Die Beispiele enthalten absichtlich banale Zeilen: Der Zauber liegt darin, einen ganzen Monat davon wiederzulesen.
