---
type: project
status: Done
priority: high
start: 2026-03-01
due: 2026-04-15
area: Admin
tags: [project]
---
# Tax paperwork 2025

## Goal

All receipts scanned and the return filed before the deadline.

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

- 2026-03-01: Project note created.
