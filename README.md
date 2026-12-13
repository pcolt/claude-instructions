# Global instructions for Claude Code

This repository holds my global [`CLAUDE.md`](CLAUDE.md): the instructions Claude Code loads in every session, on every project. On my machine `~/.claude/CLAUDE.md` is a symbolic link to this file, so what you see here is what I use.

It started because I found the replies hard to follow: correct, but long, with the conclusions buried and references to things I had not seen. The underlying idea: it is not enough for the work to be correct, I also have to be able to explain it. The rules are organised around the concepts below, in case you want to compare them with yours.

## Concepts

- **Correctness.** The result works: the code runs, the tests pass. Necessary, but not sufficient: I can have a correct change that I cannot explain or defend in review.
- **Comprehension debt.** Work done that the person responsible for it does not really understand. Like technical debt, it is paid later, with interest: in review, in debugging, when that code has to change.
- **Communication debt.** Replies that do not convey what is needed: too long, with the conclusions mixed into the details, with context taken for granted. It is one of the causes of comprehension debt: the reader has to rebuild on their own what the assistant knew.
- **Ambiguity collapse.** The request can be read in more than one way and the assistant silently picks one. The work may be correct, but for the wrong question. Remedy: state the reading taken and, when the readings lead to different work, ask first.
- **Underspecification.** Details are missing (scope, format, how far to go) and the assistant fills them with defaults it does not state. Remedy: list the assumptions made, so they can be corrected.
- **Grounding gap.** The term comes from linguistics (Clark and Brennan, *Grounding in communication*, 1991): people communicate well only on what both know they share. The assistant sees tool output, files and reasoning the reader has not seen, and uses terms and names coined during the work. Remedy: say where each new file or term comes from, use the requester's words, link the code cited, never point back to "as seen above".
- **Documentation drift.** Documents kept for ongoing work (plans, handoffs, checklists) grow into logs. Every line kept is one more to read and one more that can go stale or contradict the code, so the reader can no longer tell which statement still holds. Another cause of comprehension debt. Remedy: keep only the current state and the next actions, and remove what is done and verified once its record lives in the commits or the code.

## How they become rules

The "Keep the user's understanding in step with the work" section of [`CLAUDE.md`](CLAUDE.md) has four parts:

- **Before acting**, against ambiguity collapse and underspecification: the assistant states the reading taken and the assumptions made, and asks when the readings lead to different work.
- **While working**, against comprehension debt: one line before each step that changes direction, one after each result that matters, and a flag as soon as it departs from the plan.
- **While reporting**, against the grounding gap: it says where each new file comes from, uses the requester's words, links the code cited, and restates the fact a conclusion rests on instead of pointing "above".
- **Reply order**, against communication debt: in a terminal or an IDE you land at the end of the reply, so the commands run go first as reference, then the summary, the findings and, last, the questions.

The rest of the file covers explaining shell commands, agreeing on changes before making them, where reasoning goes (in the chat; comments and documents state only what is or what to do), keeping working documents current against documentation drift (results that still matter are kept, done items are removed, tidying happens at the end of each step) and markdown formatting.

## How to use it

Copy the sections you find useful into your own `~/.claude/CLAUDE.md`, or use them as a point of comparison with yours. Some parts depend on my machine and my preferences: "Sandbox exclusions" assumes Claude Code's sandbox with certain commands excluded, and the detailed explanation of every shell command is my own choice, which makes replies much longer.
