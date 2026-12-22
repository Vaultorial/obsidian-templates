---
type: project
status: Prévu
priority: moyenne
start: 2027-01-11
due: 2027-04-25
area: Santé
tags: [project]
---
# Préparation du semi-marathon

## Objectif

Finir le semi-marathon d'avril sans pause marchée.

## Tâches

Ce tableau est une base intégrée à la note. Il liste chaque note de Tâches dont la propriété `project` pointe ici.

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

- 2027-01-11: Note de projet créée.
