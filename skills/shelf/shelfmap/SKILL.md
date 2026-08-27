---
name: shelfmap
description: "Define and maintain the canonical address system for a workspace so every file has exactly one home. Use when a workspace has no agreed folder structure, when the user asks where something should live, when new file types keep appearing without a place, or before any large tidy-up so moves have a destination."
---

Give every file one address before anyone tries to tidy anything.

## Trigger

Files settle wherever they were born — the download folder, the desktop, the repo root — and stay there until nobody remembers why they exist. Tidying without an address system just shuffles the mess. The missing piece is not effort; it is a map that says where each kind of thing lives.

## Move

1. Scan the workspace top-down: folder names, file types, rough counts, obvious clusters. Do not open every file.
2. If `SHELFMAP.md` exists at the workspace root, read it first and treat it as the current law; this pass amends it, it does not restart it.
3. Derive the smallest set of top-level homes that covers what actually exists — by purpose (active work, reference, archive, scratch), not by file extension. Aim for a map a tired person can hold in their head: roughly 5–9 homes.
4. For each home, write one line in `SHELFMAP.md`: the path, what belongs there, and one example that currently exists.
5. Add a `scratch/` home explicitly. Half-thoughts and temporary files need a legal place to be messy, or they will colonize everything else.
6. Record unresolved cases in a short "Homeless" section with a one-line question each, instead of forcing a bad address.
7. Show the resulting map to the user before writing it if the workspace already had visible structure that the map would contradict.

## Guardrails

- This skill writes exactly one file: `SHELFMAP.md`. It never moves, renames, or deletes anything else — moving is `sweepdock`'s job.
- One address per kind of thing. If two homes could both claim a file type, merge the homes or split the type; never leave the tie.
- Prefer the structure that already half-exists over an ideal invented one. The map should feel discovered, not imposed.
- If the existing map already covers everything found, change nothing and say so.

## Done when

- `SHELFMAP.md` fits on one screen and names a home for every file type observed in the scan.
- Any file the user picks at random can be routed to exactly one address using the map alone.
- Open questions live in the "Homeless" section, not as silent gaps.
