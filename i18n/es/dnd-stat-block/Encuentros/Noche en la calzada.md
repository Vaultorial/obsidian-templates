---
type: encuentro
party_level: 3
status: preparado
---

# Noche en la calzada

Un encuentro de ejemplo que enseña a dirigir un combate directamente desde los bloques de estadísticas. Pensado para cuatro personajes de nivel 3.

## Planteamiento

La calzada es un camino de piedra de 3 metros de ancho, con marisma hasta la cintura a los dos lados. El farol del peaje, al otro extremo, está encendido, y hace años que nadie lo enciende. Dos acechadores del juncal siguen al grupo por la orilla. En el portón espera un centinela hueco.

## Criaturas

| Criatura | Cuántas | VD | PX por cada una |
| --- | :-: | :-: | :-: |
| [[Centinela hueco]] | 1 | 2 | 450 |
| [[Acechador del juncal]] | 2 | 1/4 | 50 |

## Bloques de estadísticas

![[Centinela hueco#^stat-block]]

![[Acechador del juncal#^stat-block]]

## Tácticas

- Los acechadores esperan a que alguien se salga de las piedras y entonces atacan a esa persona.
- El centinela nunca abandona el portón. Ataca a quien entre en su alcance y no hace caso a los demás.

## Cómo acaba

- **Portón abierto:** el centinela vuelve a su posición de firmes y deja pasar al grupo.
- **El grupo se retira:** los acechadores lo siguen durante un asalto y desisten.

## Puntos de golpe

- [ ] Centinela hueco: 39
- [ ] Acechador del juncal A: 11
- [ ] Acechador del juncal B: 11

## Con Initiative Tracker (opcional)

Si usas el plugin Initiative Tracker, este bloque añade un botón que carga el combate en el tracker. Cada línea lleva nombre, puntos de golpe, CA y modificador de iniciativa.

```encounter
name: Noche en la calzada
creatures:
  - 1: "Centinela hueco, 39, 17, 0"
  - 2: "Acechador del juncal, 11, 13, 2"
```
