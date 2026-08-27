---
name: only
description: "Read the observable state of the work and return the single next action — never a menu. Use when the user asks what to do next, stalls between tasks, circles the same options repeatedly, or finishes something and doesn't restart. Read-only; it recommends, it does not act."
---

One action, grounded in what the files actually say — because a menu is just the overwhelm, alphabetized.

## Trigger

For an easily-flooded mind, options are not help; they are load. Given five reasonable next steps, the brain runs all five in simulation, finishes none, and reaches for something easier. What breaks the stall is not better analysis of the options — it is someone else collapsing them to one.

## Move

1. Read the observable state, newest first: `BOARD.md` if present, `STRANDS.md`'s **now** items, recent file modification times, git status and recent commits. Conversation memory is a hint, never the authority.
2. Find the tightest constraint: the thing most blocked, most time-boxed, or closest to done. Near-finished work usually wins — a closed loop frees more head-space than a new one opens.
3. Return exactly one action, sized to be startable within a minute of reading it, with: the evidence that picked it (name the file, board line, or commit), what "done" observably looks like, and one line on why it beat the runner-up.
4. If the honest answer is "stop and rest" or "get outside input", say that — it counts as the one action.

## Guardrails

- Read-only. No edits, no file moves, no commits — the output is a recommendation, nothing else.
- Never return a list, a ranking, or "either A or B". One action. The runner-up appears only in the one-line comparison.
- Never recommend from memory what the files contradict. If the state is too stale or thin to ground a pick, the one action is the smallest step that produces fresh state.
- No motivational padding. The user needs a direction, not a pep talk.

## Done when

- The recommendation cites at least one piece of observable state by name.
- It is one action with an observable finish line, startable now.
- The user can comply or refuse in one breath — nothing to deliberate over.
