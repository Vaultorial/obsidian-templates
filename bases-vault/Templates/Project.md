---
type: project
status: Planned
priority: medium
start: {{date:YYYY-MM-DD}}
area:
tags: [project]
---
# {{title}}

## Goal

What does done look like?

## Tasks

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

- {{date:YYYY-MM-DD}}: Project note created.
