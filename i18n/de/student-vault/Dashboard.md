---
type: dashboard
tags: [dashboard]
---

# Dashboard

Von Dataview aus dem Frontmatter jeder Notiz gebaut. Alles mit einem `due`-Datum erscheint unten automatisch — nichts hier wird von Hand gepflegt.

## Offene Fristen

```dataview
TABLE course AS "Kurs", type AS "Typ", due AS "Fällig"
FROM "Frühjahr 2026"
WHERE due AND !done
SORT due ASC
```

## Prüfungen

```dataview
TABLE course AS "Kurs", topic AS "Thema", due AS "Datum"
FROM "Frühjahr 2026"
WHERE type = "exam"
SORT due ASC
```

## Leseaufgaben

```dataview
TABLE course AS "Kurs", source AS "Quelle", due AS "Fällig"
FROM "Frühjahr 2026"
WHERE type = "reading"
SORT due ASC
```

## Alles nach Kurs

```dataview
TABLE type AS "Typ", topic AS "Thema", due AS "Fällig"
FROM "Frühjahr 2026"
SORT course ASC, due ASC
```

> [!note] Zu den Daten
> Die Fristentabelle behält jede Notiz mit `due`-Datum, bis du in ihren Eigenschaften `done` abhakst. Die Beispielnotizen stammen aus dem Frühjahr 2026, ihre Termine sind also vorbei: Ändere sie oder lösch die Notizen, sobald du eigene anlegst.
> Sind alle Tabellen leer, ist Dataview noch nicht aktiviert: siehe [[Hier starten]].
