# Vault de Obsidian Bases — plantilla de Obsidian

Un vault de ejemplo para Obsidian Bases: una biblioteca de lecturas, un tablero de proyectos y una lista de tareas, cada uno con su archivo .base con filtros, fórmulas, grupos y resúmenes. Ábrelo y todas las vistas tienen ya datos que mostrar.

## Qué contiene

- `Bases/Biblioteca.base` lee las notas de `Libros/`. Vistas: Todos los libros (una tabla con el total de páginas), Estantería (tarjetas con el color de la propiedad `color`), Leyendo ahora (una lista) y Terminados por género (agrupada, con la media de días por libro).
- `Bases/Proyectos.base` lee `Proyectos/`. Vistas: Tablero (un kanban agrupado por `status`), Cronograma (ordenada por fecha límite, con una fórmula de días restantes) y Por área.
- `Bases/Tareas.base` lee `Tareas/`. Vistas: Tareas abiertas (agrupadas por proyecto, con la estimación total), Próximos 7 días, Vencidas y Hechas.
- Cada nota de `Proyectos/` incrusta una base pequeña que muestra solo sus propias tareas. Usa `project == this`, así que el mismo bloque de código sirve en cualquier nota de proyecto.
- `Plantillas/` tiene una plantilla para cada tipo de nota, con las propiedades que esperan las bases.


## Complementos

Sin complementos de la comunidad. Usa el complemento principal **Bases** (Obsidian 1.9 o posterior; la vista kanban necesita la 1.14 o posterior) y el complemento principal **Plantillas**, con la carpeta `Plantillas/`.

1. Descomprime la descarga y, en Obsidian, elige **Abrir una carpeta como bóveda**.
2. Abre **Empieza aquí**.

## Licencia

MIT. Úsalo, cámbialo y compártelo. Se agradece la atribución, pero no es obligatoria.

Plantilla de Vaultorial — https://vaultorial.com/es/obsidian-bases/
