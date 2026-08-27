# Strandline

**Agentic workflow patterns for minds that run many threads at once.**

Strandline is a set of 11 agent skills for people whose brains generate ideas faster than any task finishes — ADHD-style thinkers, chronic parallel-starters, anyone who has forty tabs open in their head. It does not try to fix the mind. It moves the juggling out of the mind and into the system.

한국어 문서: [docs/README.ko.md](docs/README.ko.md) · 방법론: [docs/METHOD.ko.md](docs/METHOD.ko.md)

## The principle

> **Let the head diverge. Let the system converge.**

Divergent thinking is the asset; the failure is asking the same head to also do the filing, the prioritizing, and the remembering. Each skill here takes over exactly one of those convergence jobs:

- Thoughts get **caught** the moment they appear, in one line, without derailing anything.
- Options get **collapsed** to one next action, grounded in what the files actually say.
- Files get **one home each**, so tidying is routing instead of judgment.
- Work gets **sized to the real day**, so finishing becomes a daily experience instead of a rare event.

## The four domains

| Domain | Job | Skills |
|---|---|---|
| **shelf** | Every file has exactly one home | [`shelfmap`](skills/shelf/shelfmap/SKILL.md) · [`sweepdock`](skills/shelf/sweepdock/SKILL.md) · [`singlecopy`](skills/shelf/singlecopy/SKILL.md) |
| **settle** | Thought overload → one action | [`strand`](skills/settle/strand/SKILL.md) · [`harvest`](skills/settle/harvest/SKILL.md) · [`only`](skills/settle/only/SKILL.md) |
| **orbit** | Parallel work without the anxiety tax | [`board`](skills/orbit/board/SKILL.md) · [`reentry`](skills/orbit/reentry/SKILL.md) · [`pulse`](skills/orbit/pulse/SKILL.md) |
| **ignite** | Starting, without the wall | [`firstcut`](skills/ignite/firstcut/SKILL.md) · [`daysize`](skills/ignite/daysize/SKILL.md) |

### shelf — files and artifacts

- **`shelfmap`** — defines the workspace's canonical address system in `SHELFMAP.md`: 5–9 homes by purpose, including a legal `scratch/` for mess. One address per kind of thing.
- **`sweepdock`** — sorts pile-ups into their mapped homes as a reviewed manifest: *move / ask / delete-candidate*. Never deletes; never moves on a guess.
- **`singlecopy`** — collapses `final_final_v3` sprawl into one living copy plus archive entries and pointers. Merges drift before retiring anything.

### settle — from too many thoughts to one action

- **`strand`** — the interrupt handler. Parks an intrusive thought as one line in `STRANDS.md` and returns you to the task, in under a minute.
- **`harvest`** — batch convergence in two strictly separated phases: receive everything without judging, then sort into **now** (max 3) / **later** / **drop**, one reason each.
- **`only`** — reads the board, the strands, git, and file times, and returns the **single** next action with its evidence. Never a menu. Read-only.

### orbit — parallel work, tracked instead of carried

- **`board`** — one screen of workstreams in `BOARD.md` with a hard work-in-progress cap of 3 active streams. A fourth means a trade: freeze one, finish one, or refuse the new one.
- **`reentry`** — rebuilds a paused stream's context from live state into a one-screen briefing ending with one small first step back in. Read-only.
- **`pulse`** — audits last *observable* forward motion and names the zombies — no guilt, just dated evidence and one proposed disposition each. Read-only.

### ignite — past the starting wall

- **`firstcut`** — defines the roughest useful version and builds it *now*, parking every quality thought as a strand until a draft exists.
- **`daysize`** — cuts a project-sized task down to a today-sized slice with a hard edge, and parks the remainder on the board in writing.

## Shared state

Skills coordinate through three plain-markdown files at the workspace root, readable by any human or agent:

| File | Holds | Written by |
|---|---|---|
| `SHELFMAP.md` | the address system — where each kind of file lives | `shelfmap` |
| `BOARD.md` | parallel workstreams, states, next steps, WIP cap | `board` |
| `STRANDS.md` | parked thoughts, dated, one line each | `strand`, `harvest` |

## How the skills chain

A typical overwhelmed morning:

```
brain full  →  /harvest   (dump, cluster, now/later/drop)
            →  /board     (the "now" items become streams, cap enforced)
            →  /only      (one action, start)
mid-task idea → /strand   (one line, back to work)
returning to a paused thing → /reentry  (one screen, one small step)
end of day  →  /sweepdock (the day's file residue goes home)
weekly      →  /pulse     (which streams actually moved?)
```

## Design rules every skill follows

1. **One failure mode, one reflex.** Each skill exists to break one specific, nameable pattern — not to "help with productivity".
2. **Evidence over memory.** Briefings and recommendations cite files, dates, and commits, never conversational recollection.
3. **Single outputs.** One next action, one reason, one screen. Menus are overwhelm with formatting.
4. **Restraint is built in.** A pass that finds nothing wrong changes nothing. Read-only skills (`only`, `reentry`, `pulse`) never mutate state; destructive moves are always *proposed*, never assumed.
5. **No guilt in the loop.** Frozen is honorable, dropped is archived not erased, a zombie stream is sizing feedback — the system never scolds.

## Install

As a Claude Code plugin (repository contains a `.claude-plugin/plugin.json`):

```bash
/plugin install strandline@jinseriouspark/agentic_patterns_for_ADHDs
```

Or with the cross-agent skills installer:

```bash
npx skills@latest add jinseriouspark/agentic_patterns_for_ADHDs --global --agent '*'
```

Skills invoke by name (`/only`, `/strand`, …) and many also fire automatically when their trigger situation appears in conversation.

## Lineage

Built on old, well-worn ground: ubiquitous capture and the trusted system (David Allen, *Getting Things Done*), work-in-progress limits (kanban), the Boy Scout rule (Robert C. Martin, *Clean Code*), timeboxing and body-doubling practices from the ADHD community, and the observation — older than all of them — that a finished small thing beats a planned big one.

## License

[MIT](LICENSE)
