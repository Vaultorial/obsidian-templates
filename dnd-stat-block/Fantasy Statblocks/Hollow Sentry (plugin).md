---
statblock: inline
---

# Hollow Sentry

```statblock
layout: Basic 5e Layout
name: "Hollow Sentry"
size: "Medium"
type: "construct"
alignment: "unaligned"
ac: 17
ac_class: "natural armor"
hp: 39
hit_dice: "6d8 + 12"
speed: "25 ft."
stats: [16, 10, 15, 5, 12, 5]
skillsaves:
  - "perception": 3
damage_immunities: "poison, psychic"
condition_immunities: "charmed, exhaustion, frightened, paralyzed, petrified, poisoned"
senses: "darkvision 60 ft., passive Perception 13"
languages: "understands the language of its maker but can't speak"
cr: 2
traits:
  - name: "Standing Order"
    desc: "While the sentry is within 10 feet of the door or gate it guards, it can't be moved against its will and has advantage on saving throws against being knocked prone."
actions:
  - name: "Multiattack"
    desc: "The sentry makes two halberd attacks."
  - name: "Halberd"
    desc: "Melee Weapon Attack: +5 to hit, reach 10 ft., one target. Hit: 8 (1d10 + 3) slashing damage."
reactions:
  - name: "Bar the Way"
    desc: "When a creature within the sentry's reach moves toward the door it guards, the sentry makes one halberd attack against it. On a hit, the creature's speed becomes 0 until the end of the turn."
```
