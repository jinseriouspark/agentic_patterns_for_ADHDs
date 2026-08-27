---
name: pulse
description: "Audit every workstream's last real forward motion and name the zombies — streams marked active that haven't moved. Use when doing a weekly review, when the board feels heavy or nothing seems to finish, or when the user suspects they're carrying dead projects. Read-only; it reports, it does not act."
---

"In progress" is a feeling. Last observable forward motion is a fact. Audit the facts.

## Trigger

Streams rarely die officially; they just stop moving while their board line still says active. Each zombie costs real attention — it gets simulated in every "what should I do?" moment — while producing nothing. Nobody notices, because the board records intentions and nobody audits motion.

## Move

1. For every stream on `BOARD.md` that is **active** or **waiting**, find the last observable forward motion: a commit, a meaningful file edit, a delivered artifact. Board dates and stated intentions are claims to verify, not evidence.
2. Classify by motion, not by mood:
   - **moving** — real motion within ~7 days.
   - **stalled** — active on paper, no motion for 7–21 days.
   - **zombie** — no motion for 21+ days, or twice re-entered without motion following.
   - **stuck-waiting** — waiting, where the named blocker has itself gone quiet long enough to need a nudge.
3. For each stalled or zombie stream, name the likely reason in one line, from the evidence: next step too big, blocked-in-disguise, interest moved on, or genuinely done-enough.
4. Report the census, worst first. For each zombie propose one honest disposition — freeze it, shrink it to a `daysize` slice, or declare it done-enough — as a proposal, not an action.
5. End with the single strongest signal, e.g. "three of five active streams have not moved in a month; the cap is fiction right now."

## Guardrails

- Read-only. The audit changes no board lines; acting on it is the user's move, usually via `board`.
- No guilt language. A zombie is information about fit and sizing, never a verdict on the person. "Interest moved on" is a legitimate, recordable reason.
- Every classification cites its evidence (last commit date, last edit date). No vibes-based demotions.
- Don't propose reviving anything. Pulse measures; wanting things is the user's department.

## Done when

- Every non-done stream has a motion class and a dated piece of evidence.
- Zombies are named with a reason and one proposed disposition each.
- The user knows which of their "in progress" is real — even if the answer stings.
