---
type: dashboard
tags: [dashboard]
---

# Tableau de bord

Construit par Dataview à partir du frontmatter de chaque note. Tout ce qui a une date `due` apparaît ci-dessous automatiquement — rien ici n'est maintenu à la main.

## Échéances en cours

```dataview
TABLE course AS "Matière", type AS "Type", due AS "Échéance"
FROM "Printemps 2026"
WHERE due AND !done
SORT due ASC
```

## Examens

```dataview
TABLE course AS "Matière", topic AS "Sujet", due AS "Date"
FROM "Printemps 2026"
WHERE type = "exam"
SORT due ASC
```

## Lectures à faire

```dataview
TABLE course AS "Matière", source AS "Source", due AS "Échéance"
FROM "Printemps 2026"
WHERE type = "reading"
SORT due ASC
```

## Tout par matière

```dataview
TABLE type AS "Type", topic AS "Sujet", due AS "Échéance"
FROM "Printemps 2026"
SORT course ASC, due ASC
```

> [!note] À propos des dates
> Le tableau des échéances garde chaque note qui a une date `due` jusqu'à ce que vous cochiez `done` dans ses propriétés. Les notes d'exemple datent du printemps 2026, leurs dates sont donc passées : changez-les, ou supprimez ces notes quand vous ajoutez les vôtres.
> Si tous les tableaux sont vides, Dataview n'est pas encore activé : voir [[Commencez ici]].
