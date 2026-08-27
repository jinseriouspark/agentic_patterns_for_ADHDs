---
name: board
description: "Maintain BOARD.md — the single board of parallel workstreams, each with a state and a next step — and enforce a work-in-progress cap of 3 active streams. Use when the user starts something new while other things are open, asks what's on their plate, or when tracking of parallel work has drifted from reality."
---

Parallel work is fine. Untracked parallel work is how everything becomes 80% done.

## Trigger

The many-projects mind doesn't need to be talked out of parallelism — it needs the juggling moved out of working memory. Untracked, every open stream pays rent in background anxiety, and the response to that anxiety is, naturally, starting something new.

## Move

1. Maintain `BOARD.md` at the workspace root. One line per stream: `**name** — state — next: <one concrete step> — touched: YYYY-MM-DD`. States: **active**, **waiting** (on someone or something external — name it), **frozen** (deliberately paused), **done**.
2. On every invocation, reconcile the board against reality before editing it: recent file changes, git activity, `STRANDS.md` **now** items. A board that flatters is worse than no board.
3. Enforce the cap: at most **3 active** streams. When a new stream would make four, require a trade — freeze one, finish one, or refuse the new one. Present the trade explicitly; the user chooses, but the cap does not bend silently.
4. Every active stream must carry a concrete next step. "Continue working on X" is not a step; "draft the first section of X" is. A stream with no nameable next step gets asked about, and if none emerges, proposed for freezing.
5. Move finished streams to a `## Done` section with their completion date. Wins that vanish teach the brain that finishing feels like nothing.

## Guardrails

- One board. If a second tracking file starts growing, fold it in here.
- **frozen** is honorable and explicitly reversible — freezing is scheduling, not failing. Never guilt-frame it.
- Never let the board exceed one screen; compress **Done** to counts by month when it gets long.
- The cap applies to streams demanding thought, not to genuinely dormant **waiting** items.
- Board says what reality shows. If reconciliation finds a stream untouched for two weeks and still marked active, that discrepancy is the finding — flag it, don't paper over it.

## Done when

- `BOARD.md` matches observable reality, has at most 3 active streams, and every active stream has a concrete next step.
- The user can answer "what's on my plate?" by reading one screen.
