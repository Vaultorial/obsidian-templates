---
type: project
status: Planificado
priority: baja
start: 2027-02-01
due: 2027-05-31
area: Casa
tags: [project]
---
# Ordenar el archivo de fotos

## Objetivo

Una carpeta por año, duplicados borrados y las mejores fotos etiquetadas.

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

- 2027-02-01: Nota de proyecto creada.
