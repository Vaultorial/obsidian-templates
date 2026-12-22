---
type: project
status: In progress
priority: medium
start: 2026-11-16
due: 2027-01-29
area: Work
tags: [project]
---
# Newsletter relaunch

## Goal

Move the newsletter to a new platform and send a first issue with the new format.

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

- 2026-11-16: Project note created.
