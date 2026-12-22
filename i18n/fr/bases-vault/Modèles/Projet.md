---
type: project
status: Prévu
priority: moyenne
start: {{date:YYYY-MM-DD}}
area:
tags: [project]
---
# {{title}}

## Objectif

À quoi verra-t-on que c'est terminé ?

## Tâches

```base
filters:
  and:
    - file.inFolder("Tâches")
    - project == this
properties:
  file.name:
    displayName: "Tâche"
  note.due:
    displayName: "Échéance"
  note.done:
    displayName: "Faite"
  note.estimate:
    displayName: "Heures"
views:
  - type: table
    name: "Tâches"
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

## Journal

- {{date:YYYY-MM-DD}}: Note de projet créée.
