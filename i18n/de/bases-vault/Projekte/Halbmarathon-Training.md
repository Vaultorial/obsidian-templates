---
type: project
status: Geplant
priority: mittel
start: 2027-01-11
due: 2027-04-25
area: Gesundheit
tags: [project]
---
# Halbmarathon-Training

## Ziel

Den Halbmarathon im April ohne Gehpausen schaffen.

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

- 2027-01-11: Projektnotiz angelegt.
