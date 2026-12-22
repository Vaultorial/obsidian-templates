# Hier starten

Dieser Vault enthält D&D-5e-Werteblöcke, die du in Obsidian schreiben, lesen und durchsuchen kannst. Die Hauptversion ist einfaches Markdown und braucht keine Plugins. Eine zweite Version für alle, die das Plugin Fantasy Statblocks benutzen, liegt in einem eigenen Ordner.

## Was in den Ordnern liegt

- `Kreaturen/`: zehn fertige Werteblöcke. Sechs Monster, ein Boss mit legendären Aktionen und drei NSC.
- `Vorlagen/`: vier leere Werteblöcke. [[Werteblock]] für Monster, [[NSC-Werteblock]], [[Boss-Werteblock]] und [[Werteblock (Plugin)]].
- [[Bestiarium.base|Bestiarium]]: alle Kreaturen in einer Tabelle, sortiert nach Herausforderungsgrad (HG). Es nutzt Basen, eine Obsidian-Erweiterung.
- `Begegnungen/`: [[Nacht auf dem Damm]], ein Kampf, der zwei Werteblöcke in einer Notiz einbettet.
- `Fantasy Statblocks/`: der Hohlwächter, die Kräuterhexe und der ertrunkene Vogt noch einmal, als YAML für das Plugin geschrieben.

## Dein erster Werteblock

1. Leg in `Kreaturen/` eine Notiz mit dem Namen deines Monsters an.
2. Öffne die Befehlspalette, führ **Vorlagen: Vorlage einfügen** aus und wähl [[Werteblock]].
3. Füll oben die Eigenschaften aus. Das [[Bestiarium.base|Bestiarium]] zeigt alle sieben: `role`, `creature_type`, `size`, `cr`, `xp`, `ac` und `hp`.
4. Füll den Werteblock aus. Unter [[#Schnell gerechnet]] stehen die Zahlen, die du sonst nachschlagen müsstest.

## Schnell gerechnet

| Zahl | So kommst du darauf |
| --- | --- |
| Attributsmodifikator | (Attributswert − 10) ÷ 2, abgerundet |
| Durchschnittliche Trefferpunkte | Trefferwürfel × Durchschnitt pro Würfel + Trefferwürfel × KON-Modifikator |
| Angriffsbonus | Übungsbonus + Attributsmodifikator |
| Rettungswurf-SG | 8 + Übungsbonus + Attributsmodifikator |
| Passive Wahrnehmung | 10 + Wahrnehmungsbonus |

Beispiel: Der Hohlwächter hat 6W8 Trefferwürfel und KON 15 (+2). Ein W8 ergibt im Durchschnitt 4,5, also 6 × 4,5 + 6 × 2 = 39 Trefferpunkte.

## Übungsbonus und EP nach Herausforderungsgrad

| HG | Übungsbonus | EP |
| :-: | :-: | :-: |
| 0 | +2 | 10 |
| 1/8 | +2 | 25 |
| 1/4 | +2 | 50 |
| 1/2 | +2 | 100 |
| 1 | +2 | 200 |
| 2 | +2 | 450 |
| 3 | +2 | 700 |
| 4 | +2 | 1.100 |
| 5 | +3 | 1.800 |
| 6 | +3 | 2.300 |
| 7 | +3 | 2.900 |
| 8 | +3 | 3.900 |
| 9 | +4 | 5.000 |
| 10 | +4 | 5.900 |
| 11 | +4 | 7.200 |
| 12 | +4 | 8.400 |
| 13 | +5 | 10.000 |
| 14 | +5 | 11.500 |
| 15 | +5 | 13.000 |
| 16 | +5 | 15.000 |
| 17 | +6 | 18.000 |
| 18 | +6 | 20.000 |
| 19 | +6 | 22.000 |
| 20 | +6 | 25.000 |

## Das Aussehen ändern

Der Pergamentlook kommt aus dem CSS-Baustein `.obsidian/snippets/stat-block.css`, der in diesem Vault schon eingeschaltet ist. Schaltest du ihn unter **Einstellungen → Darstellung → CSS-Bausteine** aus, werden die Werteblöcke zu normalen Callouts. Für einen anderen Vault kopierst du die Datei in dessen Ordner `.obsidian/snippets` und schaltest sie dort ein.

## Mit dem Plugin Fantasy Statblocks

Die Notizen in `Fantasy Statblocks/` enthalten einen `statblock`-Codeblock. Ist das Plugin installiert, wird daraus ein formatierter Werteblock. Das Plugin gibt es nicht auf Deutsch: Seine Beschriftungen (Armor Class, Hit Points, STR) bleiben englisch, der Inhalt ist deutsch. Die Würfel stehen dort als `2d6` statt 2W6, weil das Plugin sie nur so würfeln kann. In den Eigenschaften dieser Notizen steht außerdem `statblock: inline`. Damit kann das Plugin sie in sein Bestiarium aufnehmen: Führ **Fantasy Statblocks: Parse Frontmatter for Creatures** aus oder schalte in den Einstellungen des Plugins **Automatically Parse Frontmatter for Creatures** ein (standardmäßig aus). Ohne das Plugin siehst du nur das YAML.

> [!note] Woher der Regeltext stammt
> Die Kreaturen sind Originale. Aufbau der Werteblöcke, Regelformulierungen, Übungsboni und EP-Werte folgen dem Systemreferenzdokument 5.1 („SRD 5.1“) von Wizards of the Coast LLC, das unter https://dnd.wizards.com/de/resources/systems-reference-document verfügbar ist und gemäß der Lizenz Creative Commons Namensnennung 4.0 International lizenziert ist.
