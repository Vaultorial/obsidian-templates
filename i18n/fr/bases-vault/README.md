# Vault Obsidian Bases — modèle Obsidian

Un vault d'exemple pour Obsidian Bases : une bibliothèque de lectures, un tableau de projets et une liste de tâches, chacun piloté par un fichier .base avec filtres, formules, groupes et synthèses. Ouvrez-le et chaque vue a déjà des données à afficher.

## Ce que contient le vault

- `Bases/Bibliothèque.base` lit les notes de `Livres/`. Vues : Tous les livres (un tableau avec le total des pages), Étagère (des cartes colorées selon la propriété `color`), En cours de lecture (une liste) et Lus par genre (groupée, avec la moyenne de jours par livre).
- `Bases/Projets.base` lit `Projets/`. Vues : Tableau (un kanban groupé par `status`), Échéancier (trié par échéance, avec une formule de jours restants) et Par domaine.
- `Bases/Tâches.base` lit `Tâches/`. Vues : Tâches ouvertes (groupées par projet, avec l'estimation totale), 7 prochains jours, En retard et Faites.
- Chaque note de `Projets/` intègre une petite base qui ne liste que ses propres tâches. Elle utilise `project == this`, donc le même bloc de code fonctionne dans n'importe quelle note de projet.
- `Modèles/` contient un modèle pour chaque type de note, avec les propriétés qu'attendent les bases.


## Plugins

Aucun plugin communautaire. Il utilise le module principal **Bases** (Obsidian 1.9 ou plus récent, la vue kanban demande la 1.14 ou plus récente) et le module principal **Modèles**, réglé sur `Modèles/`.

1. Décompressez le téléchargement puis, dans Obsidian, choisissez **Ouvrir un dossier comme coffre**.
2. Ouvrez **Commencez ici**.

## Licence

MIT. Utilisez-le, modifiez-le, partagez-le. Une mention est appréciée mais pas obligatoire.

Modèle de Vaultorial — https://vaultorial.com/fr/obsidian-bases/
