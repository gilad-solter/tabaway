---
name: new-bug
description: Create a GitHub Bug issue for Tabaway — enriched with the relevant codebase context you dig up — and add it to the Project board (its `bug` label dispatches it to fix-bug when started). Use when the user says "file a bug", "new bug", "log this bug", "track this bug", or reports something broken they want ticketed rather than fixed right now.
---

# New Bug — capture & file a Bug issue

Files a **`bug`-labeled** GitHub issue. The type is fixed — never ask Feature vs
Bug. When this ticket is later picked up via `whats-next`, its `bug` label
dispatches it to the `fix-bug` workflow.

The point of this skill is to make it cheap to **capture** a bug as a tracked
ticket instead of silently fixing it and pushing with no ticket. So spend the
effort up front: investigate the codebase and write a body that gives `fix-bug`
Phase 1 a running start. **Do not fix the bug here** — this skill only files it.

Mechanics (IDs, gh recipes, type-via-labels) are in the `github-projects-integration`
memory.

## Step 1 — Investigate, then write the body

Start from the user's report (or what we just observed in-session). **Before
writing the ticket, dig into the codebase** to locate the likely failure site —
don't just transcribe the symptom. Tabaway spans a few layers; read whichever the
bug touches:

- **Rust backend** (`app/src-tauri`): the axum server (`/register`, `/ping`,
  `/health`), the in-memory session registry, the tray/IPC, Tauri events.
- **Shared core** (`crates/tabaway-core`): Session/catalog types, the wire/port/token
  contract, **platform path resolution** (single source of truth for OS paths), the
  runtime lockfile (`~/.tabaway/runtime.json`), ts-rs exports.
- **CLI** (`crates/tabaway-cli`): `register` / `ping` / `setup` / `uninstall`, and
  the highest-risk code — the **`settings.json` merge/unmerge** for Claude Code hooks
  (must preserve foreign hooks; uninstall removes only Tabaway's).
- **Frontend** (`app/src`): React/TS shell UI, the **sandboxed game iframe host** and
  the versioned **postMessage SDK** (`init`/`pause` → `ready`/`score`/`resumed`/
  `exited`), high-score persistence (`~/.tabaway/config.json`).
- Where applicable, the **catalog** (`catalog.tabaway.app`) integrity/signature path
  and the game memory-budget guardrail.

Capture as much of the following as the evidence supports. Mark anything you can't
determine as **TBD** rather than guessing:

- **Symptom** — the exact failure: panic / error message / wrong UI / wrong behavior.
  Paste any stack trace, Rust panic, or console line verbatim.
- **Reproduction** — steps, which surface (tray / shell window / a specific game /
  the CLI / a hook firing), and any specific session or game id that reliably
  reproduces it. Note local dev (`cargo tauri dev`) vs a packaged build.
- **Suspected location** — the file paths, function, or message handler you found that
  most likely owns the bug, with `file_path:line` references.
- **Scope & blast radius** — which layer is failing (CLI / core / Rust backend /
  axum / frontend / game SDK / catalog), and whether it touches the **security model**
  (sandbox escape, catalog integrity) or **data on disk** (`runtime.json`,
  `config.json`, the user's Claude `settings.json`).
- **Signals** — relevant log lines from the `cargo tauri dev` console / terminal
  output to check when fixing. (Tabaway has no persistent server log file in Phase 1.)

This structure mirrors `fix-bug` Phase 1, so the diagnosis is half-done before the
ticket is ever picked up.

Ask the user **which milestone** (offer the open milestones via
`gh api repos/gilad-solter/tabaway/milestones --jq '.[].title'`). Milestone is
optional — "none" is acceptable.

## Step 2 — Create the issue (with the `bug` label)

```
gh issue create --repo gilad-solter/tabaway \
  --title "<title>" --body "<body>" --label bug [--milestone "<title>"]
```

The type is the **label** (personal repo → no native Issue Types). No GraphQL needed.

## Step 2b — Dependencies (if the bug is blocked by another)

If the bug is blocked by another issue, set the native dependency AND add a
`**Blocked by #N**` line at the top of the body:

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

Report the issue number, URL, type (Bug), and milestone. The user drags it
Backlog → Ready when ready to prioritize it.
