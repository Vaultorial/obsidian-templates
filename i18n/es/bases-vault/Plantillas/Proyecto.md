---
type: project
status: Planificado
priority: media
start: {{date:YYYY-MM-DD}}
area:
tags: [project]
---
# {{title}}

## Objetivo

¿Cómo sabrás que está terminado?

## Tareas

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

- {{date:YYYY-MM-DD}}: Nota de proyecto creada.
