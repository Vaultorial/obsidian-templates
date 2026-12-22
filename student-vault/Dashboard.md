---
type: dashboard
tags: [dashboard]
---

# Dashboard

Built by Dataview from the frontmatter of every note. Anything with a `due` date appears below automatically — nothing here is maintained by hand.

## Open deadlines

```dataview
TABLE course AS "Course", type AS "Type", due AS "Due"
FROM "2026 Spring"
WHERE due AND !done
SORT due ASC
```

## Exams

```dataview
TABLE course AS "Course", topic AS "Topic", due AS "Date"
FROM "2026 Spring"
WHERE type = "exam"
SORT due ASC
```

## Reading assignments

```dataview
TABLE course AS "Course", source AS "Source", due AS "Due"
FROM "2026 Spring"
WHERE type = "reading"
SORT due ASC
```

## Everything by course

```dataview
TABLE type AS "Type", topic AS "Topic", due AS "Due"
FROM "2026 Spring"
SORT course ASC, due ASC
```

> [!note] About the dates
> The deadlines table keeps every note with a `due` date until you tick `done` in its properties. The sample notes are from spring 2026, so their dates have passed: change them, or delete those notes once you add your own.
> If every table is empty, Dataview is not enabled yet. See [[Start Here]] for setup.
