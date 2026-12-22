# Empieza aquí

Este vault es un ejemplo práctico de **Bases**, el complemento principal que convierte notas en vistas de base de datos. No hay que instalar nada: Bases viene con Obsidian 1.9 y versiones posteriores, y el tablero kanban necesita Obsidian 1.14 o posterior. Cada vista lee las propiedades de la parte superior de cada nota, así que editar una celda de una tabla edita la propia nota.

## Qué contiene

- `Bases/Biblioteca.base` lee las notas de `Libros/`. Vistas: Todos los libros (una tabla con el total de páginas), Estantería (tarjetas con el color de la propiedad `color`), Leyendo ahora (una lista) y Terminados por género (agrupada, con la media de días por libro).
- `Bases/Proyectos.base` lee `Proyectos/`. Vistas: Tablero (un kanban agrupado por `status`), Cronograma (ordenada por fecha límite, con una fórmula de días restantes) y Por área.
- `Bases/Tareas.base` lee `Tareas/`. Vistas: Tareas abiertas (agrupadas por proyecto, con la estimación total), Próximos 7 días, Vencidas y Hechas.
- Cada nota de `Proyectos/` incrusta una base pequeña que muestra solo sus propias tareas. Usa `project == this`, así que el mismo bloque de código sirve en cualquier nota de proyecto.
- `Plantillas/` tiene una plantilla para cada tipo de nota, con las propiedades que esperan las bases.

## El tablero de proyectos

![[Proyectos.base#Tablero]]

## Leyendo ahora

![[Biblioteca.base#Leyendo ahora]]

## Añadir tus propias notas

1. Activa el complemento principal **Plantillas** si está desactivado. La carpeta de plantillas ya apunta a `Plantillas`.
2. Crea una nota en `Libros/`, `Proyectos/` o `Tareas/` e inserta la plantilla que le corresponde.
3. Rellena las propiedades. La nota aparece al momento en las vistas que toca.

Los libros, proyectos y tareas de ejemplo son inventados. Bórralos cuando tengas los tuyos. Las fechas de ejemplo van de principios de 2026 a 2027, así que lo que muestren las vistas Vencidas y Próximos 7 días depende del día en que abras el vault.
