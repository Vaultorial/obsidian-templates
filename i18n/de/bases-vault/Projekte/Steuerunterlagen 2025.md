---
type: project
status: Erledigt
priority: hoch
start: 2026-03-01
due: 2026-04-15
area: Verwaltung
tags: [project]
---
# Steuerunterlagen 2025

## Ziel

Alle Belege gescannt und die Erklärung vor der Frist abgegeben.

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

- 2026-03-01: Projektnotiz angelegt.
