---
type: project
status: In Arbeit
priority: hoch
start: 2026-11-02
due: 2027-03-26
area: Zuhause
tags: [project]
---
# Küchenumbau

## Ziel

Neue Arbeitsplatten, Schränke und Beleuchtung, ohne länger als zwei Wochen auf die Küche zu verzichten.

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

- 2026-11-02: Projektnotiz angelegt.
