---
statblock: inline
---

# Hohlwächter

```statblock
layout: Basic 5e Layout
name: "Hohlwächter"
size: "Mittelgroß"
type: "Konstrukt"
alignment: "gesinnungslos"
ac: 17
ac_class: "natürliche Rüstung"
hp: 39
hit_dice: "6d8 + 12"
speed: "7,5 m"
stats: [16, 10, 15, 5, 12, 5]
skillsaves:
  - "wahrnehmung": 3
damage_immunities: "Gift, Psychisch"
condition_immunities: "Bezaubert, Erschöpft, Gelähmt, Verängstigt, Vergiftet, Versteinert"
senses: "Dunkelsicht 18 m, Passive Wahrnehmung 13"
languages: "versteht die Sprache seines Erschaffers, aber kann sie nicht sprechen"
cr: 2
traits:
  - name: "Dauerbefehl"
    desc: "Solange sich der Hohlwächter im Abstand von bis zu drei Metern von der Tür oder dem Tor befindet, das er bewacht, kann er nicht gegen seinen Willen bewegt werden und ist bei Rettungswürfen im Vorteil, mit denen er verhindern will, dass er umgestoßen wird."
actions:
  - name: "Mehrfachangriff"
    desc: "Der Hohlwächter führt zwei Hellebardenangriffe aus."
  - name: "Hellebarde"
    desc: "Nahkampfwaffenangriff: +5 auf Treffer, Reichweite 3 m, ein Ziel. Treffer: 8 (1d10 + 3) Hiebschaden."
reactions:
  - name: "Den Weg versperren"
    desc: "Wenn sich eine Kreatur in Reichweite des Hohlwächters auf die Tür zubewegt, die er bewacht, führt er einen Hellebardenangriff gegen sie aus. Bei einem Treffer sinkt die Bewegungsrate der Kreatur bis zum Ende des Zugs auf 0."
```
