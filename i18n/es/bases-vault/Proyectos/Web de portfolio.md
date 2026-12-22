---
type: project
status: Hecho
priority: alta
start: 2026-06-01
due: 2026-08-14
area: Trabajo
tags: [project]
---
# Web de portfolio

## Objetivo

Una web sencilla con cuatro casos de estudio y una página de contacto.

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

- 2026-06-01: Nota de proyecto creada.
