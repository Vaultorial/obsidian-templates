---
type: project
status: Planned
priority: medium
start: 2027-01-11
due: 2027-04-25
area: Health
tags: [project]
---
# Half marathon training

## Goal

Finish the April half marathon without walking breaks.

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

- 2027-01-11: Project note created.
