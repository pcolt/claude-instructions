---
name: brief
description: Speed over detail for one request. One-line command descriptions, even for commands that change state; only those commands reported; narration only for departures.
disable-model-invocation: true
---

# Brief

The request given with `/brief` asks for speed over detail. For that request only, until the reply that answers it:

- Bash `description`: the one-line purpose for every command, without the breakdown, including commands that change state or are not plain.
- "Commands run" lists only the commands that changed state (writes, commits, pushes, deletions), one line each. Read-only commands are not listed, however complex; their results go in the bottom line.
- While working, a line only for a step that departs from the request or the plan.

The other rules in `CLAUDE.md` still apply: the reading taken and the assumptions, explain first and edit after agreement, links, reply order. The next message without `/brief` follows `CLAUDE.md` in full.
