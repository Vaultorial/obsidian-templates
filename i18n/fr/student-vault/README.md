# Vault étudiant pour Obsidian

Un vault Obsidian pour gérer le travail universitaire, organisé par semestre et par matière, avec un tableau de bord Dataview qui fait remonter chaque échéance et chaque examen à venir depuis le frontmatter des notes. Livré avec deux matières d'exemple, douze notes remplies entre cours, préparation d'examens et lectures, et trois modèles.

## Structure des dossiers

```
student-vault/
├── Commencez ici.md       ← lisez ceci en premier
├── Tableau de bord.md     ← Dataview : échéances + examens, auto-construit
├── Printemps 2026/
│   ├── Biologie 101/      ← cours, préparation d'examen, notes de lecture
│   └── Statistiques 201/  ← cours, préparation d'examen, notes de lecture
└── Modèles/               ← Note de cours / Préparation d'examen / Note de lecture
```

## Comment ça marche

Les notes portent les champs `due` et `type` dans leur frontmatter. `Tableau de bord.md` interroge le dossier de semestre `Printemps 2026/` : un tableau des échéances (tout ce qui a un `due` et dont `done` n'est pas coché), un tableau des examens (`type: exam`) et une ventilation par matière. Modifiez une date dans une note et le tableau de bord la reflète aussitôt. Ajoutez une matière en copiant un dossier de matière ; ajoutez un semestre avec un nouveau dossier `Saison AAAA/` et ajoutez-le à la ligne `FROM` de chaque requête de `Tableau de bord.md`, par exemple `FROM "Printemps 2026" or "Automne 2026"`.

## Installation

1. Décompressez le téléchargement.
2. Ouvrez Obsidian → **Ouvrir un dossier comme coffre** → sélectionnez le dossier décompressé.
3. Allez dans Paramètres → Modules complémentaires, cliquez sur **Quitter le mode restreint**, puis installez Dataview (lien ci-dessous) et activez-le.
4. Ouvrez `Tableau de bord.md` — les tableaux devraient se peupler à partir des notes d'exemple.

## Plugins

- **Requis :** Dataview — https://obsidian.md/plugins?id=dataview — alimente le tableau de bord.
- **Optionnel :** Calendar — https://obsidian.md/plugins?id=calendar — vue mensuelle compagnon des notes quotidiennes.

## Licence

MIT. Utilisez-le, modifiez-le, bâtissez dessus — usage personnel ou commercial. Aucune attribution requise.

Modèle par Vaultorial — https://vaultorial.com/fr/vault-etudiant/
