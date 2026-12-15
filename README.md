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

Each concept has a section in [`CLAUDE.md`](CLAUDE.md) that turns it into rules:

- Ambiguity collapse and underspecification: "Before acting".
- Comprehension debt: "While working".
- Grounding gap: "While reporting".
- Communication debt: "Reply order".
- Documentation drift: "Working documents stay current".

The other sections cover explaining shell commands, agreeing on changes before making them, where reasoning goes, attribution and markdown formatting.

## How to use it

Copy the sections you find useful into your own `~/.claude/CLAUDE.md`, or use them as a point of comparison with yours. Some parts depend on my machine and my preferences: "Sandbox exclusions" assumes Claude Code's sandbox with certain commands excluded, and the detailed explanation of every shell command is my own choice, which makes replies much longer.
