# Global instructions for Claude Code

This repository holds my global [`CLAUDE.md`](CLAUDE.md): the instructions Claude Code loads in every session, on every project. On my machine `~/.claude/CLAUDE.md` is a symbolic link to this file, so what you see here is what I use.

It started because I found the replies hard to follow: correct, but long, with the conclusions buried and references to things I had not seen. The rules rest on one idea:

> **It is not enough for the work to be correct: I also have to be able to explain it.**
>
> Explaining is also a test of design. Work that can be explained in a few plain sentences has been reduced to what it needs, so it is easier to check, review and change. When the explanation keeps growing, the design is usually more complicated than the problem.

The approach is human-in-the-loop, with a stricter goal than approving each action: staying able to understand and explain it. The table below maps each obstacle to that idea onto the rules that address it and when they apply; how this approach compares with others, and the concepts, are explained after it.

## Rules at a glance

| Concept | How it is enforced | When (section of `CLAUDE.md`) |
| --- | --- | --- |
| Ambiguity collapse, underspecification | • State the reading taken and the gaps filled, marked as assumptions.<br>*e.g. "I read 'clean up the tests' as deleting the skipped ones. Assumed: this branch only."*<br>• Ask first when the readings or gaps lead to different work.<br>*e.g. "Rename the setting in the users' stored files too, or only in the code?"* | Before starting the work ("Before acting") |
| Comprehension debt | • Narrate the work: one line before a step that changes direction, one after a result that matters, a departure from the plan flagged at once. Skip a check whose result would change nothing.<br>*e.g. "Reading the store next, to see where the setting is saved." … "It is saved per location, so the migration must handle both."*<br>• Explain each shell command item by item, in the permission prompt before it runs and in the reply after, with what its output showed.<br>*e.g. `git log --oneline -5`: `log` lists commits, `--oneline` one per line, `-5` only the last five. Output: the fix is already on main.*<br>• Agree on judgment calls before editing; every edit shows as a diff for review.<br>*e.g. "The review suggests moving validation into the store, because …. Go ahead?"* | During the work ("While working"), around each shell command ("Explaining shell commands"), before each edit ("Explain first, edit after agreement", "Editing files") |
| Grounding gap | • Introduce what is new (what a file, run or term is and where it comes from); otherwise use the user's words.<br>*e.g. "`.ai/plan.md`, the working plan written in the previous step"; "the Run dialog" if that is what the user calls it, not the component's name.*<br>• Restate the fact a conclusion rests on, and in the final reply the decisions the outcome rests on, instead of pointing back: the user does not see tool output or thinking.<br>*e.g. "The test passes because the port is now read from the settings", not "as seen above".*<br>• Link the code mentioned; outside the team, cite files by full repository URL.<br>*e.g. `[parser.ts:42](src/parser.ts#L42)` rather than "the parse function".* | While reporting and in the final reply ("While reporting") |
| Communication debt | • Order each reply for a reader who lands at its end: commands run as reference, then the bottom line, the findings, and last the questions, each understandable on its own.<br>*e.g. the reply ends with "Questions: 1. Commit and push the README?" instead of burying it mid-reply.*<br>• Put the rationale in the chat; code comments, plans and notes state only what is or what to do.<br>*e.g. `// Retry once: cold containers drop the first SSH connection`, not `// Changed to retry after the review`.* | Every reply ("Reply order"), every comment or document written ("Where reasoning goes") |
| Documentation drift | • Keep only the current state and the next actions: a done item keeps the result that still matters, and the rest is removed once the commits or the code record it.<br>*e.g. "Step 3 done: settings migrate at startup (commit `abc123`)" replaces three paragraphs on how it was done.*<br>• In a set of documents, each fact lives in one place and the others refer to it.<br>*e.g. the handoff says "open questions: see the plan, section 2" instead of copying them.* | At the end of each step ("Working documents stay current") |

Correctness itself is left to each project's tests, CI and review. The remaining sections of `CLAUDE.md` cover running commands under Claude Code's sandbox, no AI attribution in commits and PRs, and markdown formatting.

## Approaches to working with AI agents

Approaches differ in how much the agent does on its own and where the human's attention goes: before, during or after the work. Roughly from least to most autonomy:

| # | Approach | What the agent does | Where human attention goes | Where these rules apply |
| --- | --- | --- | --- | --- |
| 1 | Autocomplete | Suggests the next lines while you type | On every line, as you write it | Not needed: you write the code |
| 2 | Chat assistant | Answers questions and drafts snippets you paste in | On each snippet | Reporting and reply order |
| 3 | Human-in-the-loop agent | Reads, edits and runs commands; each action passes through you | During the work | Fully: they are written for it |
| 4 | Spec-driven | Implements an agreed spec or plan with little supervision | Before: writing and agreeing the spec | In the planning phase ("Before acting", "Explain first, edit after agreement", "Working documents stay current") |
| 5 | Test-driven | Iterates until the tests you wrote or approved pass | Before and after: on the tests | While writing the tests and reading the results |
| 6 | Human-on-the-loop | Works alone, often in the background, and delivers a pull request | After: tests, CI and review | At review |
| 7 | Multi-agent orchestration | Several agents split the work and review each other's output | After: on the combined result | At review |
| 8 | Vibe coding (Andrej Karpathy, 2025) | Writes code you accept without reading it | On whether it seems to work | At review, if the code is to be kept |

**How they compare.** More autonomy buys speed and parallel work, and costs understanding: the further down the table, the more comprehension debt piles up unless someone pays it back in review. None is right everywhere: throwaway prototypes tolerate 6–8; code you will maintain, or must defend in review, favours 3–5.

**How they mix.** A common combination is a spec up front (4) to settle the design, autonomy for the mechanical parts (6), and human-in-the-loop (3) for the subtle or risky parts. Whichever approach produced the code, a colleague's or your own background session, the review can itself be a human-in-the-loop session: ask the agent to walk through the change, and the reporting rules keep that walk-through followable. That is where these rules meet approaches 6–8.

## Concepts

- **Correctness.** The result works: the code runs, the tests pass. Necessary, but not sufficient: I can have a correct change that I cannot explain or defend in review.
- **Technical debt.** Quality work put off to deliver sooner: design shortcuts, missing tests, known security or performance weaknesses, outdated dependencies. Like a loan, it accrues interest: every later change costs more and carries more risk. Ward Cunningham coined the term in 1992. Comprehension and communication debt apply the same mechanism to understanding.
- **Comprehension debt.** Work done that the person responsible for it does not really understand. Like technical debt, it is paid later, with interest: in review, in debugging, when that code has to change.
- **Communication debt.** Replies that do not convey what is needed: too long, with the conclusions mixed into the details, with context taken for granted. It is one of the causes of comprehension debt: the reader has to rebuild on their own what the assistant knew.
- **Ambiguity collapse.** The request can be read in more than one way and the assistant silently picks one. The work may be correct, but for the wrong question.
- **Underspecification.** Details are missing (scope, format, how far to go) and the assistant fills them with defaults it does not state.
- **Grounding gap.** The term comes from linguistics (Clark and Brennan, *Grounding in communication*, 1991): people communicate well only on what both know they share. The assistant sees tool output, files and reasoning the reader has not seen, and uses terms and names coined during the work.
- **Documentation drift.** Documents kept for ongoing work (plans, handoffs, checklists) grow into logs. Every line kept is one more to read and one more that can go stale or contradict the code, so the reader can no longer tell which statement still holds. Another cause of comprehension debt.

## How to use it

Copy the sections you find useful into your own `~/.claude/CLAUDE.md`, or use them as a point of comparison with yours. Some parts depend on my machine and my preferences: "Sandbox exclusions" assumes Claude Code's sandbox with certain commands excluded, and the detailed explanation of every shell command is my own choice, which makes replies much longer.
