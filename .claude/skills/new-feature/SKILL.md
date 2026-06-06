---
name: new-feature
description: Create a GitHub Feature issue for Tabaway and add it to the Project board so it can be picked up later (its `feature` label dispatches it to build-feature when started). Use when the user says "new feature", "file a feature", "create a feature ticket", "track this feature", or describes new functionality to build later.
---

# New Feature — create & file a Feature issue

Files a **`feature`-labeled** GitHub issue. The type is fixed — never ask Feature
vs Bug. When this ticket is later picked up via `whats-next`, its `feature` label
dispatches it to the `build-feature` workflow. For something broken, use `/new-bug`
instead.

Mechanics (IDs, gh recipes, type-via-labels) are in the `github-projects-integration`
memory.

## Step 1 — Gather content

Build a rich, self-contained body. Two cases:

- **Spawned from the live session** (an idea came up while working/testing): pull
  the relevant context automatically — what we were doing, the file paths, the
  desired behavior, decisions made, anything the future implementer needs. Don't
  make the user re-explain.
- **Fresh session, user describes it**: take the user's description, then enrich it
  by reading the relevant code and `CLAUDE.md` (Tabaway's architecture source of
  truth — stack, repo layout, game-delivery/security/notification model, hard
  constraints) so the ticket stands on its own.

Frame the body as a feature: the goal / user value, the proposed approach, which
crate or area it touches (`tabaway-core`, `tabaway-cli`, `app/src-tauri`, `app/src`,
the postMessage game SDK, the catalog, etc.), and acceptance criteria so
`build-feature` has a clear target. Respect Tabaway's hard constraints (no LLM calls,
no backend service, sandbox every game, single source of truth for OS paths in
`tabaway-core`).

Ask the user **which milestone** (offer the open milestones via
`gh api repos/gilad-solter/tabaway/milestones --jq '.[].title'`). Milestone is
optional — "none" is acceptable. (Tabaway's natural milestones are the phased
rollout, e.g. "Phase 1", "Phase 2".)

## Step 2 — Create the issue (with the `feature` label)

```
gh issue create --repo gilad-solter/tabaway \
  --title "<title>" --body "<body>" --label feature [--milestone "<title>"]
```

That's it for typing — Tabaway is a personal repo, so the type is the **label**, not
a native Issue Type. No GraphQL mutation needed (unlike FHV).

## Step 2b — Dependencies (if the ticket is blocked by another)

If the user says this ticket depends on / is blocked by another issue, set the
native dependency AND add a `**Blocked by #N**` line at the top of the body:

```
DBID=$(gh api repos/gilad-solter/tabaway/issues/<blocker#> --jq .id)
gh api -X POST repos/gilad-solter/tabaway/issues/<this#>/dependencies/blocked_by -F issue_id=$DBID
```

`issue_id` is the blocker's numeric **database id** (`.id`), NOT its issue number —
the number 404s.

## Step 3 — Confirm it's on the board

The Project "auto-add" workflow should add the new issue and set it to **Backlog**
automatically. Verify with `gh project item-list 1 --owner gilad-solter --format json`.
If it's not there (the built-in workflow may not be configured yet — see the
`github-projects-workflow-setup` memory), add it explicitly:

```
gh project item-add 1 --owner gilad-solter --url <issue url>
```

Report the issue number, URL, type (Feature), and milestone. The user drags it
Backlog → Ready when ready to prioritize it.
