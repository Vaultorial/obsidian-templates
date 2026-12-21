# Commencez ici

Bienvenue. Ce vault est un montage Kanban minimal et fonctionnel pour Obsidian : un tableau, quatre colonnes et un projet d'exemple réaliste — le lancement d'un blog personnel — déjà en cours. L'intérêt du modèle n'est pas le projet d'exemple ; c'est le schéma de flux de travail des cartes de tableau qui grandissent en notes complètes quand elles en ont besoin.

## Ce qu'il y a ici

- [[Tableau de projet]] — le tableau Kanban. Quatre colonnes : **À faire** (tout ce que vous pourriez faire), **En cours** (ce sur quoi vous travaillez réellement, gardez-le à deux ou trois cartes), **Revue** (fait mais pas vérifié), **Terminé**.
- `Cartes/` — notes qui ont commencé leur vie comme cartes du tableau. Quatre des cartes d'exemple sont liées à une note ici.

## Plugins à activer

1. **Kanban** (requis) — Paramètres → Modules complémentaires → Parcourir → "Kanban". Sans lui, [[Tableau de projet]] s'ouvre comme une simple liste Markdown — vos données ne sont jamais enfermées, ce qui est la moitié de la raison d'apprécier ce plugin.

## Le flux carte-vers-note

Une carte sur le tableau devrait rester une seule ligne. Dès qu'une carte a besoin de sous-tâches, de recherche, de brouillons ou de liens, faites-la monter en grade :

1. Ouvrez le menu contextuel de la carte (clic droit sur la carte, ou le menu à trois points dessus).
2. Choisissez **New note from card** (le plugin Kanban n'est pas traduit en français, ses menus restent en anglais). Le plugin crée une note nommée d'après la carte et remplace le texte de la carte par un lien vers elle.
3. La carte continue de se déplacer sur le tableau comme marqueur d'état ; la réflexion vit dans la note.

Quatre cartes du tableau d'exemple sont déjà passées par là — [[Choisir une plateforme de blog]], [[Concevoir la mise en page de la page d'accueil]], [[Rédiger l'annonce de lancement]] et [[Configurer l'analytique et la search console]]. Ouvrez-les pour voir le schéma : une courte ligne de contexte, le contenu de travail et un lien de retour vers le [[Tableau de projet]].

Par défaut, le plugin range les nouvelles notes à la racine du vault. Pour les garder dans `Cartes/`, ouvrez le menu du tableau → **Open board settings** et indiquez `Cartes` dans **Note folder**, ou glissez les notes dans `Cartes/` après coup.

## Premiers pas

1. Activez le plugin Kanban et ouvrez [[Tableau de projet]].
2. Glissez une carte de À faire vers En cours. Cochez-en une dans Revue vers Terminé.
3. Ajoutez une carte à vous (cliquez sur **Add a card** au bas d'une colonne).
4. Faites monter une carte en note pour prendre le pouls du flux de travail.
5. Quand l'exemple a rempli son rôle, modifiez le tableau sur place ou archivez les cartes et repartez de vos propres colonnes à zéro.
