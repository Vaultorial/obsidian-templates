---
type: dashboard
tags: [dashboard]
---

# Panel

Construido por Dataview a partir del frontmatter de cada nota. Cualquier cosa con una fecha `due` aparece abajo automáticamente — nada de aquí se mantiene a mano.

## Entregas pendientes

```dataview
TABLE course AS "Asignatura", type AS "Tipo", due AS "Entrega"
FROM "Primavera 2026"
WHERE due AND !done
SORT due ASC
```

## Exámenes

```dataview
TABLE course AS "Asignatura", topic AS "Tema", due AS "Fecha"
FROM "Primavera 2026"
WHERE type = "exam"
SORT due ASC
```

## Tareas de lectura

```dataview
TABLE course AS "Asignatura", source AS "Fuente", due AS "Entrega"
FROM "Primavera 2026"
WHERE type = "reading"
SORT due ASC
```

## Todo por asignatura

```dataview
TABLE type AS "Tipo", topic AS "Tema", due AS "Entrega"
FROM "Primavera 2026"
SORT course ASC, due ASC
```

> [!note] Sobre las fechas
> La tabla de entregas mantiene cada nota con fecha `due` hasta que marcas `done` en sus propiedades. Las notas de ejemplo son de la primavera de 2026, así que sus fechas ya han pasado: cámbialas, o borra esas notas cuando añadas las tuyas.
> Si están vacías todas las tablas, Dataview aún no está activado: mira [[Empieza aquí]].
