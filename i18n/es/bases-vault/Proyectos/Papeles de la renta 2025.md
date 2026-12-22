---
type: project
status: Hecho
priority: alta
start: 2026-03-01
due: 2026-04-15
area: Papeleo
tags: [project]
---
# Papeles de la renta 2025

## Objetivo

Todos los recibos escaneados y la declaración presentada antes del plazo.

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

- 2026-03-01: Nota de proyecto creada.
