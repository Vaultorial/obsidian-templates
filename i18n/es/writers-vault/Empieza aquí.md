# Empieza aquí

Un vault para escribir una novela en Obsidian, con una nota por escena. Trae el principio de una novela corta original, *Bajamar*: ocho escenas en distintas fases, desde una idea de una línea hasta una página revisada. No hacen falta plugins de la comunidad.

## Qué hay en cada carpeta

- `Manuscrito/`: una nota por escena, numeradas. Lee primero [[01 El último ferri]].
- [[Escenas.base|Escenas]]: el libro entero en una tabla, un tablero, una lista por punto de vista y una cronología.
- [[Borrador completo]]: todas las escenas en orden en una sola página, para leer o exportar.
- [[Mapa de la trama.canvas|Mapa de la trama]]: la trama en un lienzo.
- `Personajes/`, `Lugares/` e `Hilos/`: notas cortas. Cada una muestra las escenas en las que aparece. La lista de Davy está vacía a propósito: es quien ha desaparecido.
- `Documentación/`: datos por comprobar.
- `Plantillas/`: [[Escena]], [[Personaje]], [[Lugar]] e [[Hilo]].

## Escribe tu propio libro

1. Crea una nota en `Manuscrito/` con un número y un nombre, como `09 La segunda luz`.
2. Ejecuta **Plantillas: Insertar plantilla** y elige [[Escena]].
3. Rellena las propiedades. En `pov`, `characters` (los demás personajes de la escena), `place` y `threads`, enlaza las notas: `[[Nell Harrow]]`. Así saben las listas a qué sitio pertenece la escena.
4. Escribe debajo del título. Deja las notas para ti entre los signos `%%`: no salen en la vista de lectura ni en el borrador exportado.
5. Cambia `status` según avanzas: `idea`, `esquema`, `borrador`, `revisada`. También puedes arrastrar la escena en la vista Tablero de [[Escenas.base|Escenas]].
6. Añade la escena a [[Borrador completo]] con `![[09 La segunda luz]]`.

## Cambia el orden de las escenas

Cambia el número de la propiedad `scene` y el esquema se vuelve a ordenar solo. Luego mueve la línea en [[Borrador completo]]. El número del nombre del archivo solo sirve para tener la carpeta ordenada.

## Imprime o envía el borrador

Abre [[Borrador completo]] en vista de lectura y elige **Exportar a PDF** en el menú de la nota. Cada capítulo empieza en una página nueva, y los títulos de las escenas, las propiedades y las notas se quedan fuera.

## Sobre el recuento de palabras

La tabla calcula las palabras a partir del tamaño de cada archivo, menos una cantidad fija por las propiedades y tus notas. Se acerca lo suficiente para ver qué escenas son cortas. El recuento de la barra de estado es exacto, pero incluye el título y tus notas. Las escenas de ejemplo tienen un objetivo de 150 palabras porque son fragmentos; la plantilla empieza en 1.000.

> [!tip] Empieza tu libro en una copia limpia
> Borra las notas de `Manuscrito/`, `Personajes/`, `Lugares/`, `Hilos/` y `Documentación/`, pero conserva las carpetas. Vacía también [[Borrador completo]] y [[Mapa de la trama.canvas|Mapa de la trama]].
