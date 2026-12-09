# Brief template

Copy this, fill it in, and leave out anything that says the work succeeded.

```markdown
# Task
<the request in the person's words>

## Done when
1. <observable result: what someone can run, open or measure>
2. ...
(Criteria written by the builder, not the person: say so.)

## The result
- Repository / branch / commit: <...>
- Changed paths: <list, or the command that lists them, e.g. git diff --stat main...HEAD>
- Running at: <URL, host, port, or "not running: start it with ...">
- Produced: <files, records, messages, with where to find them>

## How to run and test
<build, start and test commands; test accounts or sample data>

## Limits
<what the checker must not touch: production writes, other people's sessions, paid APIs>
```

Good criteria are things a stranger can check: "GET /api/orders?status=late returns only late orders", "the export file opens in a spreadsheet with one row per order", "the setting survives a restart". Weak criteria restate the work: "the filter is implemented".
