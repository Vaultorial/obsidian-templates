---
type: encounter
party_level: 3
status: ready
---

# Night on the Causeway

A sample encounter that shows how to run a fight straight from the stat blocks. Built for four characters of level 3.

## Setup

The causeway is a stone road, 10 feet wide, with waist-deep marsh on both sides. The toll lantern at the far end is lit, and nobody has lit it in years. Two reed stalkers follow the party along the waterline. At the gate stands a hollow sentry.

## Creatures

| Creature | How many | CR | XP each |
| --- | :-: | :-: | :-: |
| [[Hollow Sentry]] | 1 | 2 | 450 |
| [[Reed Stalker]] | 2 | 1/4 | 50 |

## Stat blocks

![[Hollow Sentry#^stat-block]]

![[Reed Stalker#^stat-block]]

## Tactics

- The stalkers wait until someone steps off the stones, then attack that person.
- The sentry never leaves the gate. It attacks anyone who comes within its reach and ignores everyone else.

## How it ends

- **Gate open:** the sentry goes back to attention and lets the party through.
- **Party retreats:** the stalkers follow for one round and give up.

## Hit points

- [ ] Hollow Sentry: 39
- [ ] Reed Stalker A: 11
- [ ] Reed Stalker B: 11

## With Initiative Tracker (optional)

If you use the Initiative Tracker plugin, this block adds a button that loads the fight into the tracker. Each line is name, hit points, AC and initiative modifier.

```encounter
name: Night on the Causeway
creatures:
  - 1: "Hollow Sentry, 39, 17, 0"
  - 2: "Reed Stalker, 11, 13, 2"
```
