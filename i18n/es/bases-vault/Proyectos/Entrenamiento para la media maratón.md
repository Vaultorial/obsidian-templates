---
type: project
status: Planificado
priority: media
start: 2027-01-11
due: 2027-04-25
area: Salud
tags: [project]
---
# Entrenamiento para la media maratón

## Objetivo

Terminar la media maratón de abril sin parar a caminar.

## Tareas

Esta tabla es una base incrustada en la nota. Muestra cada nota de Tareas cuya propiedad `project` enlaza aquí.

```base
filters:
  and:
    - file.inFolder("Tareas")
    - project == this
properties:
  file.name:
    displayName: "Tarea"
  note.due:
    displayName: "Fecha límite"
  note.done:
    displayName: "Hecha"
  note.estimate:
    displayName: "Horas"
views:
  - type: table
    name: "Tareas"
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

## Registro

- 2027-01-11: Nota de proyecto creada.
