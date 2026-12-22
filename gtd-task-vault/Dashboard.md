---
type: dashboard
---

# Dashboard

Open this note in reading view. Every section is a live query over the whole vault — tasks stay in their project notes and lists, and surface here automatically. The views reflect the day you open the vault.

> [!note] The sample tasks are dated June 2026
> That is why they show under **Overdue**. **Due today** and **Coming up** fill in as soon as you add tasks with your own dates.

## Due today

```tasks
not done
due today
tags do not include #waiting
```

## Overdue

```tasks
not done
due before today
tags do not include #waiting
sort by due
```

## Coming up

The next ten dated tasks, nearest first.

```tasks
not done
due after today
tags do not include #waiting
sort by due
limit 10
```

## By context

### Home

```tasks
not done
tags include #context/home
path does not include Templates
sort by priority
```

### Computer

```tasks
not done
tags include #context/computer
path does not include Templates
sort by priority
```

### Errands

```tasks
not done
tags include #context/errands
path does not include Templates
sort by priority
```

## Waiting for

```tasks
not done
tags include #waiting
sort by due
```

## Inbox to process

Aim for zero. Process during the weekly review.

```tasks
not done
path includes 00 Inbox
```

## Projects overview

> [!note] Requires Dataview
> This table needs the Dataview plugin. Everything above runs on Tasks alone.

```dataview
TABLE status, area, outcome
FROM "Projects"
SORT status ASC, file.name ASC
```
