---
statblock: inline
---

# Centinela hueco

```statblock
layout: Basic 5e Layout
name: "Centinela hueco"
size: "Mediano"
type: "autómata"
alignment: "sin alineamiento"
ac: 17
ac_class: "armadura natural"
hp: 39
hit_dice: "6d8 + 12"
speed: "7,5 m"
stats: [16, 10, 15, 5, 12, 5]
skillsaves:
  - "percepción": 3
damage_immunities: "psíquico, veneno"
condition_immunities: "asustado, cansancio, envenenado, hechizado, paralizado, petrificado"
senses: "visión en la oscuridad 18 m, Percepción pasiva 13"
languages: "entiende el idioma de su creador, pero no puede hablar"
cr: 2
traits:
  - name: "Orden Permanente"
    desc: "Mientras el centinela esté a 3 m o menos de la puerta o el portón que vigila, no se le puede mover contra su voluntad y tiene ventaja en las tiradas de salvación para evitar ser derribado."
actions:
  - name: "Ataque múltiple"
    desc: "El centinela realiza dos ataques con su alabarda."
  - name: "Alabarda"
    desc: "Ataque con arma cuerpo a cuerpo: +5 a impactar, alcance 3 m, un objetivo. Impacto: 8 (1d10 + 3) de daño cortante."
reactions:
  - name: "Cerrar el paso"
    desc: "Cuando una criatura que esté dentro del alcance del centinela se mueva hacia la puerta que vigila, el centinela realiza un ataque de alabarda contra ella. Si impacta, la velocidad de la criatura pasa a ser 0 hasta el final del turno."
```
