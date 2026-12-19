---
name: machine
description: How this computer is doing — free memory, free disk space and the programs that have used the most processor time. Use when the user says nudge machine, asks why the computer, the tests or Claude are slow, what is using the memory or the processor, or what was left running.
---

# /nudge:machine

## What Nudge says

```
!`node "${CLAUDE_PLUGIN_ROOT}/hooks/delegation.mjs" machine`
```

## What to do with it

- Show it as it is. If something is low or has run for hours, say in one line what it most likely is.
- Never end a program yourself: it may belong to another session. Name it and let the user decide.
