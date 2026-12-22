---
type: project
status: Terminé
priority: haute
start: 2026-03-01
due: 2026-04-15
area: Administratif
tags: [project]
---
# Papiers des impôts 2025

## Objectif

Tous les justificatifs scannés et la déclaration envoyée avant la date limite.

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

- 2026-03-01: Note de projet créée.
