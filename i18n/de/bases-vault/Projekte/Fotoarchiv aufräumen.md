---
type: project
status: Geplant
priority: niedrig
start: 2027-02-01
due: 2027-05-31
area: Zuhause
tags: [project]
---
# Fotoarchiv aufräumen

## Ziel

Ein Ordner pro Jahr, Duplikate gelöscht, die besten Fotos verschlagwortet.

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

- 2027-02-01: Projektnotiz angelegt.
