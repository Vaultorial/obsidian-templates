---
type: project
status: En cours
priority: haute
start: 2026-11-02
due: 2027-03-26
area: Maison
tags: [project]
---
# Rénovation de la cuisine

## Objectif

Nouveaux plans de travail, meubles et éclairage sans perdre la cuisine plus de deux semaines.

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

- 2026-11-02: Note de projet créée.
