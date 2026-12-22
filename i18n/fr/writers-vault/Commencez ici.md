# Commencez ici

Un vault pour écrire un roman dans Obsidian, avec une note par scène. Il contient le début d'un court roman original, *Basse mer* : huit scènes à différents stades, d'une idée d'une ligne à une page révisée. Aucun plugin communautaire nécessaire.

## Ce que contient chaque dossier

- `Manuscrit/` : une note par scène, numérotées. Lisez d'abord [[01 Le dernier ferry]].
- [[Scènes.base|Scènes]] : tout le livre dans un plan, un tableau, une liste par point de vue et une chronologie.
- [[Brouillon complet]] : toutes les scènes dans l'ordre sur une seule page, à lire ou à exporter.
- [[Carte de l'intrigue.canvas|Carte de l'intrigue]] : l'histoire sur un canvas.
- `Personnages/`, `Lieux/` et `Intrigues/` : des notes courtes. Chacune liste les scènes où elle apparaît. La liste de Davy est vide exprès : c'est lui qui a disparu.
- `Documentation/` : des faits à vérifier.
- `Modèles/` : [[Scène]], [[Personnage]], [[Lieu]] et [[Intrigue]].

## Écrivez votre propre livre

1. Créez une note dans `Manuscrit/` avec un numéro et un nom, comme `09 La seconde lumière`.
2. Lancez **Modèles: Insérer le modèle** et choisissez [[Scène]].
3. Remplissez les propriétés. Pour `pov`, `characters` (les autres personnages de la scène), `place` et `threads`, mettez des liens vers les notes : `[[Nell Harrow]]`. C'est ainsi que les listes savent où ranger la scène.
4. Écrivez sous le titre. Gardez vos notes personnelles entre les signes `%%` : elles n'apparaissent ni en mode lecture ni dans le brouillon exporté.
5. Changez `status` au fil du travail : `idée`, `plan`, `brouillon`, `révisée`. Vous pouvez aussi faire glisser la scène dans la vue Tableau de [[Scènes.base|Scènes]].
6. Ajoutez la scène au [[Brouillon complet]] avec `![[09 La seconde lumière]]`.

## Changez l'ordre des scènes

Changez le nombre dans la propriété `scene` et le plan se trie à nouveau tout seul. Déplacez ensuite la ligne dans [[Brouillon complet]]. Le numéro dans le nom du fichier ne sert qu'à garder le dossier en ordre.

## Imprimez ou envoyez le brouillon

Ouvrez [[Brouillon complet]] en mode lecture et choisissez **Exporter en PDF** dans le menu de la note. Chaque chapitre commence sur une nouvelle page, et les titres des scènes, les propriétés et les notes n'y figurent pas.

## À propos du nombre de mots

Le plan estime les mots d'après la taille de chaque fichier, moins une quantité fixe pour les propriétés et vos notes. C'est assez précis pour voir quelles scènes sont courtes. Le décompte de la barre d'état est exact, mais il inclut le titre et vos notes. Les scènes d'exemple ont un objectif de 150 mots parce que ce sont des fragments ; le modèle part de 1 000.

> [!tip] Commencez votre livre dans une copie propre
> Supprimez les notes de `Manuscrit/`, `Personnages/`, `Lieux/`, `Intrigues/` et `Documentation/`, mais gardez les dossiers. Videz aussi [[Brouillon complet]] et [[Carte de l'intrigue.canvas|Carte de l'intrigue]].
