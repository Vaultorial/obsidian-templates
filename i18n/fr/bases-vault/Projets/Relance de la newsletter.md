---
type: project
status: En cours
priority: moyenne
start: 2026-11-16
due: 2027-01-29
area: Travail
tags: [project]
---
# Relance de la newsletter

## Objectif

Passer la newsletter sur une nouvelle plateforme et envoyer un premier numéro au nouveau format.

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

- 2026-11-16: Note de projet créée.
