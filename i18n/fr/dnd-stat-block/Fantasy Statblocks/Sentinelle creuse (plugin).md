---
statblock: inline
---

# Sentinelle creuse

```statblock
layout: Basic 5e Layout
name: "Sentinelle creuse"
size: "taille M"
type: "artificiel"
alignment: "non aligné"
ac: 17
ac_class: "armure naturelle"
hp: 39
hit_dice: "6d8 + 12"
speed: "7,50 m"
stats: [16, 10, 15, 5, 12, 5]
skillsaves:
  - "perception": 3
damage_immunities: "poison, psychiques"
condition_immunities: "charmé, effrayé, empoisonné, épuisement, paralysé, pétrifié"
senses: "vision dans le noir 18 m, Perception passive 13"
languages: "comprend la langue de son créateur mais ne la parle pas"
cr: 2
traits:
  - name: "Ordre permanent"
    desc: "Tant que la sentinelle se trouve dans un rayon de 3 m de la porte ou du portail qu'elle garde, on ne peut pas la déplacer contre son gré et elle est avantagée aux jets de sauvegarde contre les effets censés la jeter à terre."
actions:
  - name: "Attaques multiples"
    desc: "La sentinelle effectue deux attaques de Hallebarde."
  - name: "Hallebarde"
    desc: "Attaque d'arme au corps à corps : +5 pour toucher, allonge 3 m, une cible. Touché : 8 (1d10 + 3) dégâts tranchants."
reactions:
  - name: "Barrer le passage"
    desc: "Quand une créature située à portée d'allonge de la sentinelle se déplace vers la porte qu'elle garde, la sentinelle effectue une attaque de Hallebarde contre elle. Si l'attaque touche, la vitesse de la créature tombe à 0 jusqu'à la fin du tour."
```
