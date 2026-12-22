---
type: begegnung
party_level: 3
status: vorbereitet
---

# Nacht auf dem Damm

Eine Beispielbegegnung, die zeigt, wie du einen Kampf direkt aus den Werteblöcken leitest. Gebaut für vier Charaktere der 3. Stufe.

## Aufbau

Der Damm ist eine drei Meter breite Steinstraße mit hüfttiefem Moor auf beiden Seiten. Die Zolllaterne am anderen Ende brennt, und seit Jahren hat niemand sie angezündet. Zwei Schilfpirscher folgen der Gruppe am Wasser entlang. Am Tor steht ein Hohlwächter.

## Kreaturen

| Kreatur | Anzahl | HG | EP pro Kreatur |
| --- | :-: | :-: | :-: |
| [[Hohlwächter]] | 1 | 2 | 450 |
| [[Schilfpirscher]] | 2 | 1/4 | 50 |

## Werteblöcke

![[Hohlwächter#^stat-block]]

![[Schilfpirscher#^stat-block]]

## Taktik

- Die Schilfpirscher warten, bis jemand die Steine verlässt, und greifen dann diese Person an.
- Der Hohlwächter verlässt das Tor nie. Er greift jeden an, der in seine Reichweite kommt, und beachtet die anderen nicht.

## Ausgang

- **Tor offen:** Der Hohlwächter nimmt wieder Haltung an und lässt die Gruppe durch.
- **Gruppe zieht sich zurück:** Die Schilfpirscher folgen eine Runde lang und geben dann auf.

## Trefferpunkte

- [ ] Hohlwächter: 39
- [ ] Schilfpirscher A: 11
- [ ] Schilfpirscher B: 11

## Mit Initiative Tracker (optional)

Wenn du das Plugin Initiative Tracker benutzt, fügt dieser Block eine Schaltfläche ein, die den Kampf in den Tracker lädt. Jede Zeile enthält Name, Trefferpunkte, RK und Initiativemodifikator.

```encounter
name: Nacht auf dem Damm
creatures:
  - 1: "Hohlwächter, 39, 17, 0"
  - 2: "Schilfpirscher, 11, 13, 2"
```
