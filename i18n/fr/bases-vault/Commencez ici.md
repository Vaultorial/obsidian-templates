# Commencez ici

Ce vault est un exemple concret de **Bases**, le module principal qui transforme des notes en vues de base de données. Rien à installer : Bases est fourni avec Obsidian 1.9 et les versions suivantes, et le tableau kanban demande Obsidian 1.14 ou plus récent. Chaque vue lit les propriétés en haut de chaque note : modifier une cellule d'un tableau modifie donc la note elle-même.

## Ce que contient le vault

- `Bases/Bibliothèque.base` lit les notes de `Livres/`. Vues : Tous les livres (un tableau avec le total des pages), Étagère (des cartes colorées selon la propriété `color`), En cours de lecture (une liste) et Lus par genre (groupée, avec la moyenne de jours par livre).
- `Bases/Projets.base` lit `Projets/`. Vues : Tableau (un kanban groupé par `status`), Échéancier (trié par échéance, avec une formule de jours restants) et Par domaine.
- `Bases/Tâches.base` lit `Tâches/`. Vues : Tâches ouvertes (groupées par projet, avec l'estimation totale), 7 prochains jours, En retard et Faites.
- Chaque note de `Projets/` intègre une petite base qui ne liste que ses propres tâches. Elle utilise `project == this`, donc le même bloc de code fonctionne dans n'importe quelle note de projet.
- `Modèles/` contient un modèle pour chaque type de note, avec les propriétés qu'attendent les bases.

## Le tableau des projets

![[Projets.base#Tableau]]

## En cours de lecture

![[Bibliothèque.base#En cours de lecture]]

## Ajouter vos propres notes

1. Activez le module principal **Modèles** s'il est désactivé. Le dossier des modèles pointe déjà vers `Modèles`.
2. Créez une note dans `Livres/`, `Projets/` ou `Tâches/` et insérez le modèle correspondant.
3. Remplissez les propriétés. La note apparaît aussitôt dans les bonnes vues.

Les livres, projets et tâches d'exemple sont inventés. Supprimez-les quand vos propres notes sont en place. Les dates d'exemple vont du début de 2026 à 2027 : ce qu'affichent les vues En retard et 7 prochains jours dépend donc du jour où vous ouvrez le vault.
