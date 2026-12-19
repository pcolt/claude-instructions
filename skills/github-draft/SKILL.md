---
name: github-draft
description: Draft, show and publish GitHub issues, pull request descriptions and issue or PR comments from files. Use when the user asks to write, open, update or republish an issue, a PR description or a comment on either.
---

# GitHub drafts

1. **Where the draft goes.** Look in the project's `CLAUDE.md`, the project memory and the existing drafts in `.ai/`. If nothing says, ask the user, and offer to record the answer in the project memory.
2. **Layout.** Use the repository's template when there is one (`.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/`); otherwise [`issue-template.md`](issue-template.md) or [`pr-template.md`](pr-template.md) (this folder). Add the project's own layout rules from its instructions or memory.
3. **Ask the user about the shape of an issue** before drafting it:
   - Does it carry a proposal, or only report a problem? Without one, the template's proposal sections are dropped.
   - Is an implementation plan wanted now? It usually comes in a second step, once the proposal is agreed, as a separate comment.
   - Should parts that are logically independent, even when they touch the same code, become separate issues, and in what implementation order?
4. **Before drafting a PR description:**
   - Read the issue it closes (`gh issue view <N> --repo <owner/repo>`). When the issue already shows the change as built, the Overview refers to it instead of repeating its table.
   - Ask whether the PR changes the UI. If so, the user adds screenshots or videos in a PR comment from GitHub's web editor, since `gh` cannot upload them; suggest a before/after pair for each screen that changed.
5. **Drawings, tables and examples:** follow the explain skill ([`../explain/SKILL.md`](../explain/SKILL.md)).
6. **Show the draft** to the user and publish only after a go-ahead.
7. **Publish from the file**, one `gh` call per command (see "Sandbox exclusions need plain commands" in the global instructions):
   - new issue: `gh issue create --repo <owner/repo> --title "<title>" --body-file <file>`
   - new PR: `gh pr create --repo <owner/repo> --base <base> --title "<title>" --body-file <file>`
   - comment: `gh issue comment <N> --repo <owner/repo> --body-file <file>` (`gh pr comment` for a PR)
   - update: `gh issue edit <N> --repo <owner/repo> --body-file <file>` (`gh pr edit` for a PR)
8. **Later edits.** The user prefers to check in a file what will be published, and may edit it too (for example ticking test-plan items): make every change in the file, then republish from it. Once the user confirms, usually when the PR is merged, the draft files can be removed.
