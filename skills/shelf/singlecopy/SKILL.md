---
name: singlecopy
description: "Collapse multiplying copies of the same document or fact into one living version, and point everything else at it. Use when file names sprout suffixes like final_v3 or copy-of-copy, when the same information is maintained in several places, or when the user is unsure which version of something is current."
---

One living copy; everything else is an archive entry or a pointer.

## Trigger

A document gets duplicated at every fork in the road — one per draft, per recipient, per moment of doubt — and the copies drift apart until "which one is real?" becomes its own research project. The same happens to facts: a deadline or a decision lives in four files and gets updated in one.

## Move

1. Collect the suspected copies: same base name with suffixes, same content in different homes, same fact stated in multiple documents.
2. Determine the living version by evidence — last meaningful edit, most complete content, the one other things already reference — not by which file name sounds newest.
3. Diff the others against it. Fold in any real content that only exists in a stale copy before anything is retired; drift is data until it is merged.
4. Propose the collapse as a manifest: which file stays (and its one home per `SHELFMAP.md`), which move to an archive location with their date, which become a one-line pointer to the living copy.
5. Execute after approval, then update anything that referenced a retired copy to reference the living one.

## Guardrails

- Never discard content that exists only in a stale copy — merge it or surface it as a question.
- Archive, don't delete: retired copies move to the map's archive home, named with their date, findable but out of the way.
- If two "copies" turn out to be genuinely different documents, say so and stop — forcing a merge loses more than duplication does.
- One fact, one home: after the pass, each fact should be editable in exactly one place.

## Done when

- Asking "which one is current?" has a one-word answer for every collapsed group.
- No retired copy is reachable as if it were live — every old path leads to the archive or to a pointer.
- Nothing that was true in any copy is lost.
