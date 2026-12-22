---
type: rencontre
party_level: 3
status: prêt
---

# Nuit sur la chaussée

Une rencontre d'exemple qui montre comment mener un combat directement depuis les blocs de statistiques. Prévue pour quatre personnages de niveau 3.

## Mise en place

La chaussée est une route de pierre large de 3 mètres, avec du marais jusqu'à la taille des deux côtés. Tout au bout, la lanterne du péage est allumée, et personne ne l'a allumée depuis des années. Deux traqueurs des roseaux suivent le groupe le long de l'eau. Devant le portail se tient une sentinelle creuse.

## Créatures

| Créature | Combien | FP | PX chacune |
| --- | :-: | :-: | :-: |
| [[Sentinelle creuse]] | 1 | 2 | 450 |
| [[Traqueur des roseaux]] | 2 | 1/4 | 50 |

## Blocs de statistiques

![[Sentinelle creuse#^stat-block]]

![[Traqueur des roseaux#^stat-block]]

## Tactique

- Les traqueurs attendent que quelqu'un quitte les pierres, puis attaquent cette personne.
- La sentinelle ne quitte jamais le portail. Elle attaque quiconque entre dans son allonge et ignore les autres.

## Comment ça se termine

- **Le portail s'ouvre :** la sentinelle se remet au garde-à-vous et laisse passer le groupe.
- **Le groupe recule :** les traqueurs le suivent pendant un round, puis abandonnent.

## Points de vie

- [ ] Sentinelle creuse : 39
- [ ] Traqueur des roseaux A : 11
- [ ] Traqueur des roseaux B : 11

## Avec Initiative Tracker (facultatif)

Si vous utilisez le plugin Initiative Tracker, ce bloc ajoute un bouton qui charge le combat dans le tracker. Chaque ligne donne le nom, les points de vie, la CA et le modificateur d'initiative.

```encounter
name: Nuit sur la chaussée
creatures:
  - 1: "Sentinelle creuse, 39, 17, 0"
  - 1: "Traqueur des roseaux A, 11, 13, 2"
  - 1: "Traqueur des roseaux B, 11, 13, 2"
```
