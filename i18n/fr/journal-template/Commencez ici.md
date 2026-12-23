# Commencez ici

Bienvenue. Ce vault est un journal construit autour du **rapid logging du bullet journal** : des lignes courtes précédées d'un symbole plutôt que des dissertations, une minuscule section de gratitude par jour et un bilan mensuel qui recoud les jours entre eux. Deux semaines réelles d'entrées (du 25 mai au 7 juin 2026) et le bilan de mai terminé sont inclus, pour sentir le rythme avant d'écrire un seul mot.

## La légende du rapid logging

Une ligne par élément, le symbole d'abord :

•  tâche à faire
×  tâche faite
○  événement (c'est arrivé, rien à faire)
–  note, observation, pensée en passant
\> tâche migrée vers un autre jour

> [!important] La seule particularité d'Obsidian
> Tapez le symbole de migration `\>` (antislash + chevron). Un `>` nu en début de ligne devient un bloc de citation dans Obsidian ; l'antislash le laisse en simple `>` en vue de lecture. Pointez chaque migration vers un jour : `\> Réparer le couvercle → [[2026-06-06]]`, puis re-consignez la tâche en `•` ce jour-là. Les exemples le montrent quatre fois — suivez un plat à gratin à travers [[2026-05-25]] → [[2026-05-26]].

## Comment le vault est organisé

- `Journal/2026/05/` et `Journal/2026/06/` — des entrées nommées `YYYY-MM-DD`, un dossier par mois, plus le bilan mensuel (`2026-05 Bilan`).
- `Modèles/` — des modèles d'entrée en trois parfums (bullet journal, journal en prose, Templater avec liens vers hier/demain) et un modèle `Bilan mensuel`.

Le plugin natif **Notes quotidiennes** est déjà configuré pour créer l'entrée du jour dans le bon dossier de mois (format `YYYY/MM/YYYY-MM-DD`), pré-remplie depuis le modèle bullet journal.

## Premiers pas

1. Lisez les deux semaines d'exemple dans l'ordre, en commençant par [[2026-05-25]]. Remarquez la brièveté des lignes — c'est elle qui garde un journal en vie les jours de fatigue.
2. Lisez [[2026-05 Bilan]] pour voir à quoi *servent* les entrées quotidiennes.
3. Cliquez sur l'icône calendrier de la barre latérale : l'entrée du jour apparaît, légende incluse. Consignez trois lignes et une gratitude. Terminé.
4. Le dernier jour du mois, créez `2026-06 Bilan` dans `Journal/2026/06/` à partir du modèle `Bilan mensuel`.

## Plugins

Aucun requis. Facultatif :

- **Templater** — anime la variante `Entrée de journal (Templater)`, avec liens automatiques vers hier et demain. Installez-le, définissez `Modèles` comme son dossier de modèles, puis basculez le réglage Emplacement du fichier de modèle de Notes quotidiennes vers cette variante. Activez ensuite **Trigger Templater on new file creation** dans les réglages de Templater (désactivé par défaut). Sans cela, les balises `<% %>` restent en texte brut dans les nouvelles notes.

> [!tip] Abaissez la barre
> Une entrée de deux lignes, c'est une habitude tenue ; une journée vide, c'est très bien aussi — mais ne remplissez pas de fiction après coup. Les exemples contiennent des lignes banales exprès : la magie, c'est d'en relire un mois entier.
