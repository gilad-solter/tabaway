---
name: whats-next
description: Pull the tickets in the Ready column of the Tabaway GitHub Project so the user can pick one to work on, then move it to In progress and dispatch to the right build/fix workflow. Use when the user asks "what's next", "what's on our list", "what should I work on", or "next ticket".
---

# What's Next — pull & start a ticket

Mechanics (project IDs, status option IDs, type-via-labels, gh recipes) are in the
`github-projects-integration` memory. The GitHub MCP server has NO project tools —
use `gh` for all board operations.

## Step 1 — List the Ready column

```
gh project item-list 1 --owner gilad-solter --format json
```

Filter to items where `.status == "Ready"`. The Ready column is capped at 5 by the
user. Do **not** claim any priority order — the API cannot read manual drag-order.
Present all Ready items as a numbered list: title, issue #, type (Feature/Bug — from
the `feature`/`bug` label), milestone (if any), and one line from the body. Then ask
which to work on.

If Ready is empty, say so and suggest the user drag tickets from Backlog → Ready.

## Step 2 — User selects a ticket

Once the user picks one:

0. **Sync to a clean `main` first.** All work is committed directly to
   `main` (no branches/PRs), so it must start from up-to-date `main`. Run:
   ```
   git switch main && git pull --ff-only origin main
   ```
   If the working tree is dirty or the pull isn't fast-forward, stop and
   surface it to the user — do not start the ticket on a stale base.
1. Move it to **In progress**:
   ```
   gh project item-edit --id <PVTI item id from step 1> \
     --field-id PVTSSF_lAHOAP2kts4BZc5ZzhUbcto \
     --project-id PVT_kwHOAP2kts4BZc5Z \
     --single-select-option-id 53869808
   ```
2. Read the full issue body **and its type label** in one call:
   ```
   gh issue view <n> --repo gilad-solter/tabaway --json title,body,labels,milestone
   ```
   The type is whichever of `feature` / `bug` appears in `.labels` — no GraphQL
   needed (Tabaway is a personal repo, so type is a label, not a native Issue Type).
3. If the issue has a milestone, read `docs/milestones/<kebab-slug>.md` for shared
   context. Always have `CLAUDE.md` in mind as the architecture source of truth.

## Step 3 — Dispatch to the right workflow

- Label **`feature`** → invoke the `build-feature` skill, seeded with the issue body
  + milestone doc as the requirements.
- Label **`bug`** → invoke the `fix-bug` skill, seeded with the issue body as the
  bug report.
- **No type label** (e.g. an old/test issue) → ask the user whether it's a Feature or
  Bug, set it with `gh issue edit <n> --repo gilad-solter/tabaway --add-label feature`
  (or `bug`), then dispatch.

Carry the issue number forward — `finish-ticket` needs it for the `Closes #n`
commit reference.

When the work is done, the user runs (or asks for) `finish-ticket`.
