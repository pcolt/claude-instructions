# Global instructions for Claude Code

This repository holds my global [`CLAUDE.md`](CLAUDE.md), the instructions Claude Code loads in every session, on every project, and the [skills](#skills) I use alongside it. On my machine `~/.claude/CLAUDE.md` and each skill folder in `~/.claude/skills/` are symbolic links to this repository, so what you see here is what I use.

The aim is to stay able to explain the work, not only to get it correct. Why, and how the rules serve that: [docs/approach.md](docs/approach.md).

## Skills

`CLAUDE.md` holds the rules that apply all the time. Procedures needed only at certain moments live in [`skills/`](skills/): Claude Code loads a skill only when it is invoked as `/name`, or when a request matches its description, so it costs no context otherwise. Each skill keeps its procedure in `SKILL.md` and, where useful, a template next to it.

| Skill | What it does | Examples |
| --- | --- | --- |
| [`handoff`](skills/handoff/SKILL.md) | Resume work from a handoff in `.ai/`, or write a new one from the template. | `/handoff`<br>`/handoff today the focus is the settings migration`<br>`/handoff start a new handoff for the review of #42` |
| [`github-draft`](skills/github-draft/SKILL.md) | Draft issues, PR descriptions and comments in a file, then publish them from it with `gh`. | `/github-draft open an issue: the node loses its template on reload`<br>`/github-draft update the body of PR #42 with the last commit`<br>`/github-draft comment on #42 with the implementation plan` |
| [`explain`](skills/explain/SKILL.md) | Shape explanations with ASCII drawings, tables and JSON or code examples, comparing before and after, or present and proposed. | `/explain what a configuration_path is`<br>`how does the registry reach the canvas?`<br>`/explain the change in the last commit` |
| [`brief`](skills/brief/SKILL.md) | Speed over detail for one request: one-line command descriptions even for commands that change state, only those commands reported, narration only for departures from the plan. | `/brief run the tests and fix the lint errors`<br>`/brief commit and push` |

Details specific to a project, such as where drafts are saved, stay in that project's `CLAUDE.md` or memory: the skills look there first, and ask when nothing says.

## How to use it

Copy the sections you find useful into your own `~/.claude/CLAUDE.md`, or use them as a point of comparison with yours. To use a skill, copy or link its folder into `~/.claude/skills/`, for example `ln -s <this repository>/skills/handoff ~/.claude/skills/handoff`. Some parts depend on my machine and my preferences: "Sandbox exclusions" assumes Claude Code's sandbox with certain commands excluded, and the detailed explanation of shell commands that change state or are not plain to read is my own choice, which makes replies longer; `/brief` turns it off for one request.
