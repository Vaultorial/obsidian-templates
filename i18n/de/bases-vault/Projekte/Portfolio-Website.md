---
type: project
status: Erledigt
priority: hoch
start: 2026-06-01
due: 2026-08-14
area: Arbeit
tags: [project]
---
# Portfolio-Website

## Ziel

Eine schlichte Website mit vier Fallstudien und einer Kontaktseite.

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

- 2026-06-01: Projektnotiz angelegt.
