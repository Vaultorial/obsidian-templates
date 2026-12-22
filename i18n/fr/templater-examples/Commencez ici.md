# Commencez ici

Quatorze modèles Templater, chacun construit autour d'une seule astuce. Essayez-les ici, puis copiez dans votre propre vault ceux qui vous plaisent. Tous ont été exécutés dans Obsidian 1.14 avec Templater 2.27 avant d'entrer dans ce vault.

## Tout préparer en deux minutes

1. Installez **Templater** depuis **Paramètres → Modules complémentaires → Parcourir**. Les réglages sont déjà dans ce vault : le dossier des modèles est `Modèles/`, et trois dossiers ont leur propre modèle.
2. Pour que ces trois dossiers fonctionnent tout seuls, ouvrez les réglages de Templater et activez **Trigger Templater on new file creation**. Obsidian vous demande de confirmer, car à partir de là le code des nouvelles notes s'exécute tout seul. Cet interrupteur est propre à chaque appareil : activez-le aussi sur votre téléphone si vous en avez besoin.
3. Ouvrez la palette de commandes et lancez **Templater: Create new note from template**.

> [!warning] Lisez les modèles avant de les lancer
> Un modèle Templater peut exécuter n'importe quel JavaScript, y compris du code qui modifie ou supprime des fichiers. Tous ceux d'ici sont assez courts pour être lus avant. Faites de même avec ceux que vous téléchargez ailleurs.

## Les modèles

| Modèle | Ce qu'il montre | Pose une question |
| --- | --- | :-: |
| [[01 Dates à copier]] | onze formats de date à copier | non |
| [[02 Note quotidienne]] | dates tirées du nom du fichier, tâches ouvertes de la veille, texte selon le jour | non |
| [[03 Note hebdomadaire]] | les sept jours d'une semaine, à partir d'un nom comme `2026-W52` | non |
| [[04 D'abord le titre]] | demander un titre et renommer la note | oui |
| [[05 Choisir le type de note]] | un menu qui déplace la note et change ses propriétés | oui |
| [[06 Réunion]] | choisir plusieurs personnes parmi vos notes | oui |
| [[07 Séance numérotée]] | trouver le numéro le plus élevé d'un dossier et prendre le suivant | non |
| [[08 Transformer la sélection en callout]] | travailler avec le texte sélectionné | oui |
| [[09 Coller le presse-papiers en citation]] | lire le presse-papiers | oui |
| [[10 Note au hasard]] | choisir une ancienne note à relire | non |
| [[11 Liste des notes de ce dossier]] | écrire une liste de liens | non |
| [[12 Mettre à jour une propriété]] | modifier les propriétés d'une note qui existe déjà | non |
| [[13 Note avec pied de page partagé]] | réutiliser un même bloc dans plusieurs modèles | non |
| [[14 Livre en trois questions]] | trois questions à la suite, dont une sur plusieurs lignes | oui |

## Essayez d'abord ces trois-là

1. Une fois l'étape 2 faite, créez dans `Quotidien/` une note nommée `2026-12-21`. Elle arrive avec des liens vers la veille et le lendemain, et avec les deux tâches restées ouvertes dans la note d'exemple du 20 décembre. Créez-en ensuite une avec la date du jour.
2. Lancez **Templater: Create new note from template** et choisissez [[06 Réunion]]. Choisissez deux personnes dans la liste.
3. Sélectionnez un paragraphe dans n'importe quelle note, lancez **Templater: Open insert template modal** et choisissez [[08 Transformer la sélection en callout]].

## Si quelque chose ne marche pas

- **Vous voyez `<% ... %>` dans votre note.** Le code ne s'est pas exécuté. Lancez **Templater: Replace templates in the active file**.
- **« Invalid reference date format » ou « Invalid date » apparaît.** Le nom de la note doit correspondre au format du modèle : `2026-12-22` pour une note quotidienne, `2026-W52` pour une note hebdomadaire.
- **Le modèle pose une question et vous appuyez sur Échap.** Les modèles 04 et 06 s'arrêtent sans rien écrire.
