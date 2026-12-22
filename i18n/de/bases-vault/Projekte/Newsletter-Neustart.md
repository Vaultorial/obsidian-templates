---
type: project
status: In Arbeit
priority: mittel
start: 2026-11-16
due: 2027-01-29
area: Arbeit
tags: [project]
---
# Newsletter-Neustart

## Ziel

Den Newsletter auf eine neue Plattform umziehen und eine erste Ausgabe im neuen Format verschicken.

## Aufgaben

Diese Tabelle ist eine in die Notiz eingebettete Base. Sie zeigt jede Notiz in Aufgaben, deren Eigenschaft `project` hierher verlinkt.

```base
filters:
  and:
    - file.inFolder("Aufgaben")
    - project == this
properties:
  file.name:
    displayName: "Aufgabe"
  note.due:
    displayName: "Fällig"
  note.done:
    displayName: "Erledigt"
  note.estimate:
    displayName: "Stunden"
views:
  - type: table
    name: "Aufgaben"
    order:
      - file.name
      - due
      - done
      - estimate
    sort:
      - property: due
        direction: ASC
    summaries:
      estimate: Sum
```

## Protokoll

- 2026-11-16: Projektnotiz angelegt.
