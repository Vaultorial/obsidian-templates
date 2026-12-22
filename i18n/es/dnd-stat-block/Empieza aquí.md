# Empieza aquí

Este vault trae bloques de estadísticas de D&D 5e que puedes escribir, leer y buscar dentro de Obsidian. La versión principal es Markdown normal y no necesita plugins. Hay una segunda versión, para quien use el plugin Fantasy Statblocks, en su propia carpeta.

## Qué hay en cada carpeta

- `Criaturas/`: diez bloques de estadísticas terminados. Seis monstruos, un jefe con acciones legendarias y tres PNJ.
- `Plantillas/`: cuatro bloques vacíos. [[Bloque de estadísticas]] para monstruos, [[Bloque de estadísticas de PNJ]], [[Bloque de estadísticas de jefe]] y [[Bloque de estadísticas (plugin)]].
- [[Bestiario.base|Bestiario]]: todas las criaturas en una tabla, ordenadas por valor de desafío (VD). Usa Bases, un complemento principal.
- `Encuentros/`: [[Noche en la calzada]], un combate que incrusta dos bloques de estadísticas en una sola nota.
- `Fantasy Statblocks/`: el Centinela hueco, la Bruja de aldea y El Alguacil Ahogado otra vez, escritos en YAML para el plugin.

## Haz tu primer bloque de estadísticas

1. Crea una nota en `Criaturas/` con el nombre de tu monstruo.
2. Abre la paleta de comandos, ejecuta **Plantillas: Insertar plantilla** y elige [[Bloque de estadísticas]].
3. Rellena las propiedades de arriba. El [[Bestiario.base|Bestiario]] muestra las siete: `role`, `creature_type`, `size`, `cr`, `xp`, `ac` y `hp`.
4. Rellena el bloque. En [[#Cálculos rápidos]], más abajo, están los números que si no tendrías que buscar.

## Cálculos rápidos

| Número | Cómo se calcula |
| --- | --- |
| Modificador por característica | (puntuación − 10) ÷ 2, redondeado hacia abajo |
| Puntos de golpe medios | dados de golpe × media del dado + dados de golpe × modificador por CON |
| Bonificador de ataque | bonificador por competencia + modificador por característica |
| CD de salvación | 8 + bonificador por competencia + modificador por característica |
| Percepción pasiva | 10 + bonificador de Percepción |

Ejemplo: el Centinela hueco tiene 6d8 dados de golpe y CON 15 (+2). La media de un d8 es 4,5, así que 6 × 4,5 + 6 × 2 = 39 puntos de golpe.

## Bonificador por competencia y PX según el valor de desafío

| VD | Bonificador por competencia | PX |
| :-: | :-: | :-: |
| 0 | +2 | 10 |
| 1/8 | +2 | 25 |
| 1/4 | +2 | 50 |
| 1/2 | +2 | 100 |
| 1 | +2 | 200 |
| 2 | +2 | 450 |
| 3 | +2 | 700 |
| 4 | +2 | 1100 |
| 5 | +3 | 1800 |
| 6 | +3 | 2300 |
| 7 | +3 | 2900 |
| 8 | +3 | 3900 |
| 9 | +4 | 5000 |
| 10 | +4 | 5900 |
| 11 | +4 | 7200 |
| 12 | +4 | 8400 |
| 13 | +5 | 10 000 |
| 14 | +5 | 11 500 |
| 15 | +5 | 13 000 |
| 16 | +5 | 15 000 |
| 17 | +6 | 18 000 |
| 18 | +6 | 20 000 |
| 19 | +6 | 22 000 |
| 20 | +6 | 25 000 |

## Cambia el aspecto

El aspecto de pergamino sale de un fragmento de CSS, `.obsidian/snippets/stat-block.css`, que ya está activado en este vault. Si lo desactivas en **Preferencias → Apariencia → Fragmentos de CSS**, los bloques pasan a ser callouts normales. Para usarlos en otro vault, copia ese archivo en la carpeta `.obsidian/snippets` del otro vault y actívalo allí.

## Con el plugin Fantasy Statblocks

Las notas de `Fantasy Statblocks/` llevan un bloque de código `statblock`. Con el plugin instalado se convierte en un bloque de estadísticas con formato. El plugin no está traducido, así que sus rótulos (Armor Class, Hit Points, STR) salen en inglés, y el contenido, en español. Esas notas llevan además `statblock: inline` en las propiedades, lo que permite al plugin añadirlas a su bestiario: ejecuta **Fantasy Statblocks: Parse Frontmatter for Creatures** o activa **Automatically Parse Frontmatter for Creatures** en los ajustes del plugin (viene desactivado). Sin el plugin solo verás el YAML.

> [!note] De dónde sale el texto de reglas
> Las criaturas son originales. La estructura del bloque, la redacción de las reglas, los bonificadores por competencia y los valores de PX siguen el Documento de referencia del sistema 5.1 («SRD 5.1») de Wizards of the Coast LLC, que está disponible en https://dnd.wizards.com/es/resources/systems-reference-document y tiene la licencia Creative Commons Atribución/Reconocimiento 4.0 Licencia Pública Internacional.
