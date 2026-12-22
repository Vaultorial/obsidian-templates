---
type: project
status: Planned
priority: low
start: 2027-02-01
due: 2027-05-31
area: Home
tags: [project]
---
# Photo archive cleanup

## Goal

One folder per year, duplicates deleted, best photos tagged.

## Tasks

This table is a base embedded in the note. It lists every note in Tasks whose `project` property links here.

```base
filters:
  and:
    - file.inFolder("Tasks")
    - project == this
properties:
  file.name:
    displayName: "Task"
  note.due:
    displayName: "Due"
  note.done:
    displayName: "Done"
  note.estimate:
    displayName: "Hours"
views:
  - type: table
    name: "Tasks"
    order:
      - file.name
      - due
      - done
      - estimate
    sort:
      - property: due
        direction: ASC
    summaries:
      estimate: Sum
```

## Log

- 2027-02-01: Project note created.
