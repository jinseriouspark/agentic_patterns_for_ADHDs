---
name: sweepdock
description: "Sort scattered files into their SHELFMAP.md homes as a reviewed batch of moves. Use when downloads, screenshots, scratch notes, or exports have piled up, when the user says the workspace is a mess or asks to clean up files, or at the end of a work session to clear the day's residue."
---

Turn a pile of files into a reviewed list of moves, then execute only what was approved.

## Trigger

Every session sheds residue: downloads, exports, screenshots, half-notes. Each one is too small to file at the moment it appears, so the pile grows until finding anything means searching everything. Sorting is not hard; it fails because it is asked for as one giant judgment instead of many small ones.

## Move

1. Require `SHELFMAP.md`. If it is missing or stale, run `shelfmap` first — sweeping without addresses only relocates the mess.
2. Inventory the target area (the folder the user named, or the workspace's known pile-up spots). List every file with its size and last-modified time.
3. Route each file to one address from the map. Group the result into a manifest of three sections: **move** (destination is unambiguous), **ask** (two possible homes or unclear purpose — one-line question each), **delete-candidate** (obvious duplicates, empty files, expired temp artifacts).
4. Present the manifest and wait for approval.
5. Execute approved moves one section at a time, verifying each file landed where the manifest said.
6. Report the count moved, the count skipped, and anything that failed — never a bare "done".

## Guardrails

- Never delete. Delete-candidates are listed with the reason; removal is the user's move.
- Never move a file in the **ask** section on a guess, and never rename while moving — one change per file per pass.
- Skip anything inside a version-controlled directory's tracked tree; git history is not clutter.
- A file already in its right home is left untouched and unreported. A sweep that finds nothing out of place changes nothing and says so in one line.

## Done when

- Every file in the target area is either in its mapped home, in the user's hands as a question, or explicitly left as an approved exception.
- The executed moves match the approved manifest exactly — no bonus tidying.
