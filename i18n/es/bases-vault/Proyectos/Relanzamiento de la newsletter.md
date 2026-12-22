---
type: project
status: En curso
priority: media
start: 2026-11-16
due: 2027-01-29
area: Trabajo
tags: [project]
---
# Relanzamiento de la newsletter

## Objetivo

Pasar la newsletter a una plataforma nueva y enviar un primer número con el formato nuevo.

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

- 2026-11-16: Nota de proyecto creada.
