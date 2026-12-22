# Start Here

This vault gives you D&D 5e stat blocks you can write, read and search inside Obsidian. The main version is plain Markdown and needs no plugins. A second version, for people who use the Fantasy Statblocks plugin, sits in its own folder.

## What is in each folder

- `Creatures/`: ten finished stat blocks. Six monsters, one boss with legendary actions and three NPCs.
- `Templates/`: four empty stat blocks. [[Stat Block]] for monsters, [[NPC Stat Block]], [[Boss Stat Block]] and [[Stat Block (plugin)]].
- [[Bestiary.base|Bestiary]]: every creature in a table, sorted by challenge rating. It uses Bases, a core plugin.
- `Encounters/`: [[Night on the Causeway]], a fight that embeds two stat blocks in one note.
- `Fantasy Statblocks/`: the Hollow Sentry, the Hedge Witch and the Drowned Bailiff again, written as YAML for the plugin.

## Make your first stat block

1. Create a note in `Creatures/` with the name of your monster.
2. Open the command palette and run **Templates: Insert template**, then choose [[Stat Block]].
3. Fill in the properties at the top. The [[Bestiary.base|Bestiary]] shows all seven: `role`, `creature_type`, `size`, `cr`, `xp`, `ac` and `hp`.
4. Fill in the stat block. The [[#Quick math]] below covers the numbers you would otherwise look up.

## Quick math

| Number | How to get it |
| --- | --- |
| Ability modifier | (score − 10) ÷ 2, rounded down |
| Average hit points | hit dice × average roll + hit dice × CON modifier |
| Attack bonus | proficiency bonus + ability modifier |
| Save DC | 8 + proficiency bonus + ability modifier |
| Passive Perception | 10 + Perception bonus |

Example: the Hollow Sentry has 6d8 hit dice and CON 15 (+2). A d8 averages 4.5, so 6 × 4.5 + 6 × 2 = 39 hit points.

## Proficiency bonus and XP by challenge rating

| CR | Proficiency Bonus | XP |
| :-: | :-: | :-: |
| 0 | +2 | 10 |
| 1/8 | +2 | 25 |
| 1/4 | +2 | 50 |
| 1/2 | +2 | 100 |
| 1 | +2 | 200 |
| 2 | +2 | 450 |
| 3 | +2 | 700 |
| 4 | +2 | 1,100 |
| 5 | +3 | 1,800 |
| 6 | +3 | 2,300 |
| 7 | +3 | 2,900 |
| 8 | +3 | 3,900 |
| 9 | +4 | 5,000 |
| 10 | +4 | 5,900 |
| 11 | +4 | 7,200 |
| 12 | +4 | 8,400 |
| 13 | +5 | 10,000 |
| 14 | +5 | 11,500 |
| 15 | +5 | 13,000 |
| 16 | +5 | 15,000 |
| 17 | +6 | 18,000 |
| 18 | +6 | 20,000 |
| 19 | +6 | 22,000 |
| 20 | +6 | 25,000 |

## Change how it looks

The parchment look comes from a CSS snippet in `.obsidian/snippets/stat-block.css`, already switched on in this vault. Turn it off in **Settings → Appearance → CSS snippets** and the stat blocks become normal callouts. To use them in another vault, copy that file into the other vault's `.obsidian/snippets` folder and switch it on there.

## With the Fantasy Statblocks plugin

The notes in `Fantasy Statblocks/` hold a `statblock` code block. With the plugin installed it turns into a formatted stat block. Those notes also have `statblock: inline` in their properties, which lets the plugin add them to its bestiary: run **Fantasy Statblocks: Parse Frontmatter for Creatures**, or turn on **Automatically Parse Frontmatter for Creatures** in the plugin settings (it is off by default). Without the plugin you will only see the YAML.

> [!note] Where the rules text comes from
> The creatures are original. The stat block layout, rules wording, proficiency bonuses and XP values follow the System Reference Document 5.1, by Wizards of the Coast LLC, available at https://dnd.wizards.com/resources/systems-reference-document and licensed under the Creative Commons Attribution 4.0 International License.
