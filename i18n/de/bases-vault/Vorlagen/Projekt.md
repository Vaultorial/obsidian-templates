---
type: project
status: Geplant
priority: mittel
start: {{date:YYYY-MM-DD}}
area:
tags: [project]
---
# {{title}}

## Ziel

Woran erkennst du, dass es fertig ist?

## Aufgaben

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

- {{date:YYYY-MM-DD}}: Projektnotiz angelegt.
