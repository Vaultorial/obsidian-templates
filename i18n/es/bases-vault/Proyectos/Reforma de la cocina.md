---
type: project
status: En curso
priority: alta
start: 2026-11-02
due: 2027-03-26
area: Casa
tags: [project]
---
# Reforma de la cocina

## Objetivo

Encimeras, muebles e iluminación nuevos sin quedarnos sin cocina más de dos semanas.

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

- 2026-11-02: Nota de proyecto creada.
