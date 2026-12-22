---
statblock: inline
---

# Le Bailli noyé

```statblock
layout: Basic 5e Layout
name: "Le Bailli noyé"
size: "taille M"
type: "mort-vivant"
alignment: "loyal mauvais"
ac: 17
ac_class: "cotte de mailles gorgée d'eau"
hp: 135
hit_dice: "18d8 + 54"
speed: "9 m, nage 12 m"
stats: [19, 12, 16, 14, 15, 18]
saves:
  - con: 6
  - wis: 5
  - cha: 7
skillsaves:
  - "intimidation": 7
  - "intuition": 5
  - "perception": 5
damage_resistances: "froid ; contondants, perforants et tranchants des attaques non magiques"
damage_immunities: "poison"
condition_immunities: "charmé, effrayé, empoisonné, épuisement"
senses: "vision dans le noir 36 m, Perception passive 15"
languages: "commun, infernal"
cr: 8
traits:
  - name: "Amphibie"
    desc: "Le Bailli peut respirer sous l'eau comme à l'air libre."
  - name: "Résistance légendaire (2/jour)"
    desc: "Si le Bailli rate un jet de sauvegarde, il peut décider de le réussir tout de même."
  - name: "L'audience est ouverte"
    desc: "Une créature hostile qui commence son tour dans un rayon de 3 m du Bailli doit réussir un jet de sauvegarde de Sagesse DD 15, faute de quoi sa vitesse est réduite de moitié jusqu'au début de son tour suivant."
actions:
  - name: "Attaques multiples"
    desc: "Le Bailli effectue deux attaques de Chaîne de bailli."
  - name: "Chaîne de bailli"
    desc: "Attaque d'arme au corps à corps : +7 pour toucher, allonge 3 m, une cible. Touché : 13 (2d8 + 4) dégâts contondants plus 7 (2d6) dégâts de froid."
  - name: "Arrêt de noyade (recharge 5–6)"
    desc: "Le Bailli fait surgir une eau noire dans une sphère de 6 m de rayon centrée sur un point qu'il voit dans un rayon de 18 m. Chaque créature prise dans la zone effectue un jet de sauvegarde de Constitution DD 15 et subit 27 (6d8) dégâts de froid en cas d'échec, la moitié en cas de réussite."
legendary_description: "Le Bailli peut entreprendre 3 actions légendaires, à choisir parmi les options ci-après. Une seule option légendaire peut être utilisée à la fois, et uniquement à la fin du tour d'une autre créature. Le Bailli récupère les actions légendaires dépensées au début de son tour."
legendary_actions:
  - name: "Marche dans l'eau"
    desc: "Le Bailli se déplace d'une distance maximale égale à la moitié de sa vitesse sans provoquer d'attaque d'opportunité."
  - name: "Citation à comparaître"
    desc: "Une créature que le Bailli voit dans un rayon de 9 m doit réussir un jet de sauvegarde de Force DD 15 sous peine d'être tirée d'un maximum de 4,50 m en ligne droite vers lui."
  - name: "Verdict (coûte 2 actions)"
    desc: "Le Bailli effectue une attaque de Chaîne de bailli."
```
