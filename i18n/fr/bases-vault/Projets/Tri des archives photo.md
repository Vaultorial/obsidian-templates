---
type: project
status: Prévu
priority: basse
start: 2027-02-01
due: 2027-05-31
area: Maison
tags: [project]
---
# Tri des archives photo

## Objectif

Un dossier par année, les doublons supprimés et les meilleures photos étiquetées.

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

- 2027-02-01: Note de projet créée.
