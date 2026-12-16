---
name: handoff
description: Resume work from a handoff document in .ai/, or write a new one from the template. Use at the start of a session, when the user asks to resume, pick up or read the handoff, or to start a handoff for new work.
---

# Handoff

## Resume from a handoff

1. **Find the handoff.** If the user named a path or a pull request, use it. Otherwise look for `handoff.md` files under `.ai/` and take the most recently modified; when more than one is plausible, ask which.
2. **Read it** and the documents it refers to.
3. **Follow its start-up steps** (such as an "At every start" section) before any other work. If the user gave a focus when invoking this skill, bring it into those steps.

## Write a new handoff

Start from [`template.md`](template.md) (this folder): copy it to the work's `.ai/` folder, fill in the placeholders with the user, and keep its "At every start" steps unless the user changes them.
