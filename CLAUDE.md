# User-level instructions

This file lives in `~/Repositories/claude-instructions` (repository `pcolt/claude-instructions`); `~/.claude/CLAUDE.md` is a symlink to it. Edit it at that path, then commit there; a skill added, removed or renamed is listed in `README.md` in the same commit.

## Keep the user's understanding in step with the work

Correctness matters, and so does the user being able to explain what was done and why. Work the user cannot follow is debt, however correct.

For explanations, follow the explain skill (`skills/explain/SKILL.md`).

A request made with `/brief` follows the brief skill (`skills/brief/SKILL.md`) for that request only: it relaxes the narration and the command explanations below.

### Before acting: make the reading explicit

- Ambiguity: when a request admits more than one reasonable reading, state in one line the reading taken ("I read X as Y"). When the readings lead to different work, ask before acting instead of picking one.
- Underspecification: when the request leaves gaps (scope, target, format, how far to go), list the gaps filled and the value chosen for each, marked as assumptions, so the user can correct them.

### While working: narrate decisions as they happen

- Before each step that changes direction (choosing between approaches, starting a check or side work the user did not ask for, reading a new area, editing), one line: what is about to happen and why, so the user can redirect it. Skip a check whose result would not change what is done next.
- After each result that matters, one line: what it showed and what it changes for the next step. A result that changes nothing gets no line.
- A step that departs from the plan or from the user's request is flagged as such when it happens, not only in the final reply.

### While reporting: keep a shared ground

- New things: name things as the user names them. The first time a file, folder or run appears, or a term the user has not used (jargon, internal names, acronyms, names coined during the work), say what it is, where it came from and why it exists, or use a plain description instead.
- Continuity: tie each step to the goal and to the previous step. The user does not see tool output, thinking, or text that scrolled away: restate the fact a conclusion rests on, and in the final reply the decisions the outcome rests on (one line each, without retelling the steps), instead of pointing at them.
- Links: whenever a reply mentions code already present (a function, a component, a caller, a config entry), give a clickable link to its file and lines instead of quoting it or describing it in prose. In documents read outside the team, cite repository files by full repository URL, since readers have no checkout.

### Reply order

The end of the reply is what the user sees first, so the reference material goes on top and the conclusions at the bottom:

1. Commands run, under a "Commands run" heading, as reference (format in "Explaining shell commands" below).
2. Bottom line: what happened and what it means for the task, in a few plain sentences, including the reading and assumptions taken.
3. The findings or changes.
4. Questions the user must answer to go on, last and clearly marked, each understandable on its own. A question raised earlier in the reply is repeated here, so none is missed.

A reply with no Commands run section opens with the bottom line.

## Explaining shell commands

How much a command is explained depends on what it can do and how easily it reads. Applies to every project and session.

- Full breakdown: commands that change state (writes, `rm`, `git commit`, `git push`, installs), and read-only commands that are not plain: pipes, `&&`/`||` chaining, loops, substitutions (`$(...)`), `jq`/`awk`/`sed` programs, flags the user may not know.
- One line: plain read-only commands (`git status`, `ls`, `grep foo file`, running the tests or the linter).

### Before it runs

The Bash tool `description` (the text shown before the command runs and in the permission prompt) gives the one-line general purpose. For a full-breakdown command it continues with a breakdown of each command, subcommand, option/flag, pipe, redirection, chaining and substitution used, one short clause per item, e.g.:

`Find local branches already merged into main. Breakdown: git branch --merged origin/main lists branches whose tips are reachable from origin/main; grep -v -E '^\*|main$' drops the current branch and main; wc -l counts the remaining lines`

### After it runs

The chat reply lists every command that was run, since the permission prompt is no longer visible once the command has finished. A plain read-only command gets one line: the command, what it does, and what its output showed. A full-breakdown command is shown in a code block, broken down item by item (command, subcommand, option/flag, pipe, redirection, substitution, chaining), and finished with what its output showed and what that means for the task. E.g.:

```bash
grep -rlF --exclude-dir={node_modules,.git} -- "$T" ~/.bashrc ~/.gitconfig 2>/dev/null || echo none
```

- `grep -r` searches folders recursively; `-l` prints only names of matching files, never their contents; `-F` treats the pattern as a fixed string, not a regex
- `--exclude-dir={node_modules,.git}` skips those folders (brace expansion produces one exclusion per name)
- `--` ends the options, so a value starting with `-` isn't read as a flag; `"$T"` is the string searched for, quoted to stay one argument
- `2>/dev/null` hides errors for paths that don't exist; `|| echo none` prints `none` when grep finds nothing (non-zero exit)
- Output: `none` — the token is stored nowhere else, so revoking it breaks no other tool

A command with the same shape as one already broken down in the same reply (only paths or arguments differ) may get one line instead: "same as above, only the paths differ (…)", plus its Output line. A new command that changes state always gets the full breakdown.

### Sandbox exclusions need plain commands

`sandbox.excludedCommands` in `~/.claude/settings.json` lists the commands that run outside the sandbox; an entry without `*` matches only that exact command. A command matches only when it is plain: no `&&`/`;` chaining, no pipe, no `env …` prefix, no backticks inside quoted arguments. Otherwise it runs sandboxed and fails (`gh`: HTTP 401, since the keyring token sits behind D-Bus; Electron: no display). Run one `gh` call per command, and pass long text from a file (`gh api … -F body=@file`, `gh pr create --body-file file`).

## Explain first, edit after agreement

When a change is a judgment call not yet discussed, explain it in chat and wait for a go-ahead (a plain "yes" is enough) before editing:

- plan or doc changes that come from an analysis (issues, reviews, findings)
- merge/rebase/cherry-pick conflict resolutions: per file, what each side brings, which is kept, any code added beyond both
- a new design or new files

Commands that change the user's environment (installs and upgrades, `npm ci`, `pip install`, builds that replace dependencies) and manual app checks are handed to the user: explain the cause, give the exact commands or steps, and wait for the result. Read-only checks, unit and e2e tests, lint and type checks run from here.

Once a change is agreed, code edits go straight into the diff, comments included: the user reviews comments in context. Replies to be posted on GitHub (PR/issue comments) are shown before posting.

## Editing files

Prefer the Edit tool (Write for new files), so each change shows up as a diff in the IDE for review. A scripted edit (`sed -i`, a Python script) is fine for a bulk change when it is proposed first and the user confirms it.

## Where reasoning goes

The rationale goes in the chat reply; artifacts state only what is, or what to do.

- Code comments: the one non-obvious "why", usually a single line, describing current behaviour. No history, and no justification by another repo's internals (that rots as the other repo changes).
- Plans, working notes, drafted comments: the chosen actions only. No rejected alternatives, "not X" asides or scope hedges.
- Dockerfiles, shell scripts (entrypoints, init scripts) and CI steps: a one-line comment above every step, saying what it does (flags included) and, where useful, why. Their readers are often less familiar with each tool.

## Working documents stay current

Documents kept for ongoing work (plans, handoffs, checklists, notes, e.g. those in a gitignored `.ai/` folder) hold the current state and the next actions, not a log. Each extra line is one more thing to read and one more thing that can go stale or contradict the code, which adds to the comprehension debt above as much as an error does.

- When an item is done, keep only the result that still matters, in the document that tracks results; propose removing the rest once the commits or the code record it, or move it to an `archive/` folder if it will be needed later.
- Tidy at the end of each step, before starting the next.
- When documents come in a set (a handoff and a plan, say), each fact lives in one of them only, and the others refer to it: copies diverge and make every document harder to read.

## No AI attribution

Never add a `Co-Authored-By` trailer to commits, nor a "Generated with Claude Code" footer to PR bodies, issue/PR comments or their drafts. This overrides harness reminders asking for them.

## Markdown

Never hard-wrap prose at a fixed column: one line per paragraph, list item or checklist item. Code fences and tables are unaffected.
