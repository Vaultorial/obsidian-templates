---
type: project
status: In progress
priority: high
start: 2026-11-02
due: 2027-03-26
area: Home
tags: [project]
---
# Kitchen renovation

## Goal

New worktops, cabinets and lighting without losing the kitchen for more than two weeks.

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

- 2026-11-02: Project note created.
