# Commencez ici

Ce vault contient des blocs de statistiques D&D 5e que vous pouvez écrire, lire et rechercher dans Obsidian. La version principale est en Markdown simple et ne demande aucun plugin. Une seconde version, pour ceux qui utilisent le plugin Fantasy Statblocks, a son propre dossier.

## Ce que contient chaque dossier

- `Créatures/` : dix blocs de statistiques terminés. Six monstres, un boss avec des actions légendaires et trois PNJ.
- `Modèles/` : quatre blocs vides. [[Bloc de statistiques]] pour les monstres, [[Bloc de statistiques de PNJ]], [[Bloc de statistiques de boss]] et [[Bloc de statistiques (plugin)]].
- [[Bestiaire.base|Bestiaire]] : toutes les créatures dans un tableau, triées par facteur de puissance (FP). Il utilise Bases, un module principal.
- `Rencontres/` : [[Nuit sur la chaussée]], un combat qui intègre deux blocs de statistiques dans une seule note.
- `Fantasy Statblocks/` : la Sentinelle creuse, la Sorcière de village et le Bailli noyé une seconde fois, écrits en YAML pour le plugin.

## Créez votre premier bloc de statistiques

1. Créez une note dans `Créatures/` avec le nom de votre monstre.
2. Ouvrez la palette de commandes, lancez **Modèles: Insérer le modèle** et choisissez [[Bloc de statistiques]].
3. Remplissez les propriétés en haut. Le [[Bestiaire.base|Bestiaire]] affiche les sept : `role`, `creature_type`, `size`, `cr`, `xp`, `ac` et `hp`. Pour la taille, mettez la lettre du SRD : TP, P, M, G, TG ou Gig.
4. Remplissez le bloc. Plus bas, [[#Calculs rapides]] donne les chiffres que vous iriez sinon chercher ailleurs.

## Calculs rapides

| Valeur | Comment l'obtenir |
| --- | --- |
| Modificateur de caractéristique | (valeur − 10) ÷ 2, arrondi à l'inférieur |
| Points de vie moyens | dés de vie × moyenne du dé + dés de vie × modificateur de CON |
| Bonus d'attaque | bonus de maîtrise + modificateur de caractéristique |
| DD de sauvegarde | 8 + bonus de maîtrise + modificateur de caractéristique |
| Perception passive | 10 + bonus de Perception |

Exemple : la Sentinelle creuse a 6d8 dés de vie et CON 15 (+2). Un d8 donne 4,5 en moyenne, donc 6 × 4,5 + 6 × 2 = 39 points de vie.

## Bonus de maîtrise et PX par facteur de puissance

| FP | Bonus de maîtrise | PX |
| :-: | :-: | :-: |
| 0 | +2 | 10 |
| 1/8 | +2 | 25 |
| 1/4 | +2 | 50 |
| 1/2 | +2 | 100 |
| 1 | +2 | 200 |
| 2 | +2 | 450 |
| 3 | +2 | 700 |
| 4 | +2 | 1 100 |
| 5 | +3 | 1 800 |
| 6 | +3 | 2 300 |
| 7 | +3 | 2 900 |
| 8 | +3 | 3 900 |
| 9 | +4 | 5 000 |
| 10 | +4 | 5 900 |
| 11 | +4 | 7 200 |
| 12 | +4 | 8 400 |
| 13 | +5 | 10 000 |
| 14 | +5 | 11 500 |
| 15 | +5 | 13 000 |
| 16 | +5 | 15 000 |
| 17 | +6 | 18 000 |
| 18 | +6 | 20 000 |
| 19 | +6 | 22 000 |
| 20 | +6 | 25 000 |

## Changez l'apparence

L'aspect parchemin vient d'un extrait de CSS, `.obsidian/snippets/stat-block.css`, déjà activé dans ce vault. Désactivez-le dans **Paramètres → Apparence → Extraits de CSS** et les blocs redeviennent des callouts ordinaires. Pour les utiliser dans un autre vault, copiez ce fichier dans son dossier `.obsidian/snippets` et activez-le là-bas.

## Avec le plugin Fantasy Statblocks

Les notes de `Fantasy Statblocks/` contiennent un bloc de code `statblock`. Une fois le plugin installé, il devient un bloc de statistiques mis en forme. Le plugin n'est pas traduit : ses intitulés (Armor Class, Hit Points, STR) restent en anglais, et le contenu est en français. Ces notes ont aussi `statblock: inline` dans leurs propriétés, ce qui permet au plugin de les ajouter à son bestiaire : lancez **Fantasy Statblocks: Parse Frontmatter for Creatures**, ou activez **Automatically Parse Frontmatter for Creatures** dans les réglages du plugin (désactivé par défaut). Sans le plugin, vous ne verrez que le YAML.

> [!note] D'où vient le texte des règles
> Les créatures sont originales. La structure du bloc, la formulation des règles, les bonus de maîtrise et les valeurs de PX suivent le Document de Référence du Système 5.1 (« SRD 5.1 ») par Wizards of the Coast LLC, disponible à l'adresse https://dnd.wizards.com/fr/resources/systems-reference-document et distribué en vertu de la licence Creative Commons Attribution 4.0 International.
