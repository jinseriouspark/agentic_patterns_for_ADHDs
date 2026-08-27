---
name: reentry
description: "Rebuild the context of a paused workstream from its live state — files, git, board — into a one-screen briefing that ends with the first concrete step. Use when the user returns to something after days away, says they've lost the thread or forgot where they were, or before unfreezing a frozen stream. Read-only; it briefs, it does not act."
---

Coming back is the expensive part. Make re-entry cost one screen, not one afternoon.

## Trigger

Switching away from a stream is free at the moment of switching; the bill arrives at re-entry, when the mental model is gone. The default is to reread everything, get overwhelmed by the reread, and switch away again — the loop that turns paused projects into dead ones.

## Move

1. Reconstruct from live artifacts only: the stream's files (sorted by modification time), git log and diff since the user's last touch, its `BOARD.md` line, any parked strands mentioning it. Do not reconstruct from conversational memory.
2. Anchor on the last thing the user verifiably did — last commit, last edit — and treat everything after as "what changed while you were gone".
3. Brief in this order, one screen total:
   - **Where you left off** — the last completed thing, one line.
   - **What changed since** — outcomes only, not a file-by-file tour; skip this section if nothing did.
   - **Open decisions** — anything that was waiting on the user then and still is.
   - **First step back in** — one concrete action small enough to rebuild momentum, not the biggest open task.
4. Define on first use any name or term the stream coined that the user may have flushed.

## Guardrails

- Read-only. The briefing changes nothing — not even the board's `touched` date; that updates when the user actually touches the stream.
- Every claim must trace to a checkable source. Unsure whether something finished? Say "appears done, not verified" — a confident wrong briefing poisons the whole re-entry.
- One screen. Depth is offered ("want the full diff?"), never included by default.
- The first step back must be startable within a minute — its job is momentum, not importance.

## Done when

- The user knows where they left off, what changed, and what to do first, without opening another file.
- Every statement in the briefing can be traced to a named source.
- The first step is on the table, small enough that starting it is easier than avoiding it.
