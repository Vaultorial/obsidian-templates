---
type: personaje
player:
class:
level: 1
species:
background:
str: 10
dex: 10
con: 10
int: 10
wis: 10
cha: 10
ac: 10
max_hp: 10
hp: 10
hit_dice: 1d8
speed: 9
saves:
  -
skills:
  -
expertise:
  -
---

# {{title}}

Nivel `= this.level` · `= this.species` · `= this.class` · `= this.background`

Una línea: quién es este personaje en la mesa, con las palabras de su jugador.

## Características

| Característica | Puntuación | Modificador |
| --- | --- | --- |
| Fuerza | `= this.str` | `= choice(floor((this.str - 10) / 2) >= 0, "+" + floor((this.str - 10) / 2), floor((this.str - 10) / 2))` |
| Destreza | `= this.dex` | `= choice(floor((this.dex - 10) / 2) >= 0, "+" + floor((this.dex - 10) / 2), floor((this.dex - 10) / 2))` |
| Constitución | `= this.con` | `= choice(floor((this.con - 10) / 2) >= 0, "+" + floor((this.con - 10) / 2), floor((this.con - 10) / 2))` |
| Inteligencia | `= this.int` | `= choice(floor((this.int - 10) / 2) >= 0, "+" + floor((this.int - 10) / 2), floor((this.int - 10) / 2))` |
| Sabiduría | `= this.wis` | `= choice(floor((this.wis - 10) / 2) >= 0, "+" + floor((this.wis - 10) / 2), floor((this.wis - 10) / 2))` |
| Carisma | `= this.cha` | `= choice(floor((this.cha - 10) / 2) >= 0, "+" + floor((this.cha - 10) / 2), floor((this.cha - 10) / 2))` |

## Combate

- **Clase de Armadura:** `= this.ac`
- **Puntos de golpe:** `= this.hp` / `= this.max_hp`
- **Dados de golpe:** `= this.hit_dice`
- **Velocidad:** `= this.speed` m
- **Bonificador por competencia:** +`= floor((this.level - 1) / 4) + 2`
- **Iniciativa:** `= choice(floor((this.dex - 10) / 2) >= 0, "+" + floor((this.dex - 10) / 2), floor((this.dex - 10) / 2))`
- **Percepción pasiva:** `= 10 + floor((this.wis - 10) / 2) + choice(contains(this.expertise, "Percepción"), 2, choice(contains(this.skills, "Percepción"), 1, 0)) * (floor((this.level - 1) / 4) + 2)`

## Tiradas de salvación y habilidades

El bloque de abajo necesita activar *JavaScript queries* en los ajustes de Dataview. ● marca competencia y ◆ pericia.

```dataviewjs
const p = dv.current();
const prof = Math.floor((p.level - 1) / 4) + 2;
const mod = (score) => Math.floor((score - 10) / 2);
const sign = (n) => (n >= 0 ? "+" : "") + n;
const has = (list, name) => (list ?? []).includes(name);
const abilities = [["Fuerza", "str"], ["Destreza", "dex"], ["Constitución", "con"], ["Inteligencia", "int"], ["Sabiduría", "wis"], ["Carisma", "cha"]];
const skills = [["Acrobacias", "dex"], ["Trato con Animales", "wis"], ["Arcanos", "int"], ["Atletismo", "str"], ["Engaño", "cha"], ["Historia", "int"], ["Perspicacia", "wis"], ["Intimidación", "cha"], ["Investigación", "int"], ["Medicina", "wis"], ["Naturaleza", "int"], ["Percepción", "wis"], ["Interpretación", "cha"], ["Persuasión", "cha"], ["Religión", "int"], ["Juego de Manos", "dex"], ["Sigilo", "dex"], ["Supervivencia", "wis"]];
const short = Object.fromEntries(abilities.map(([name, key]) => [key, name.slice(0, 3)]));
dv.table(["Tirada de salvación", "Bonificador"], abilities.map(([name, key]) => {
  const proficient = has(p.saves, name);
  return [(proficient ? "● " : "○ ") + name, sign(mod(p[key]) + (proficient ? prof : 0))];
}));
dv.table(["Habilidad", "Característica", "Bonificador"], skills.map(([name, key]) => {
  const expert = has(p.expertise, name);
  const proficient = expert || has(p.skills, name);
  const bonus = mod(p[key]) + (expert ? 2 * prof : proficient ? prof : 0);
  return [(expert ? "◆ " : proficient ? "● " : "○ ") + name, short[key], sign(bonus)];
}));
```

## Lanzamiento de conjuros

Solo para quien lanza conjuros: borra esta sección si tu personaje no tiene. Las fórmulas usan Inteligencia; cambia `int` por `wis` o `cha` si tu clase usa otra característica.

- **CD de salvación de conjuros:** `= 8 + floor((this.level - 1) / 4) + 2 + floor((this.int - 10) / 2)`
- **Bonificador de ataque de conjuros:** +`= floor((this.level - 1) / 4) + 2 + floor((this.int - 10) / 2)`
- **Espacios de conjuro:**
- **Trucos:**
- **Conjuros preparados:**

## Rasgos y atributos

-

## Equipo

-

## Trasfondo y vínculos

De dónde viene, a quién le debe algo y qué le haría abandonar al grupo.
