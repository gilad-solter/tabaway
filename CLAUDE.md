# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project management (GitHub Projects)

Work is tracked in the GitHub Project **"Tabaway"** (`gilad-solter`, project #1 —
https://github.com/users/gilad-solter/projects/1). Board flow:
`Backlog → Ready → In progress → Done` (the `In Review` column is unused — **no
branches, no PRs**). Tickets are GitHub issues typed by **label**: `feature` or
`bug`. (Unlike the FHV repo this is modeled on, `gilad-solter/tabaway` is a personal
repo, so native Issue Types aren't available — the **label is the type**.)

**Dev workflow:** all changes are committed **directly to `main` locally**. Claude
never creates branches or PRs and never pushes — the user pushes `main` from their IDE.

**Tooling split — important:**
- The **GitHub MCP server has no Projects tools.** Use MCP only for issues/PRs/comments.
- **All Project board operations go through the `gh` CLI** (`gh project …`). `gh` is
  required — do not remove it. Its token needs the `project` scope.

**Skills (use these, don't hand-roll the gh calls):**
- `whats-next` — list Ready tickets, user picks, move to In progress, dispatch to
  `build-feature` (`feature`) or `fix-bug` (`bug`).
- `new-feature` — file a `feature`-labeled issue with enriched context on the board
  (no type prompt; dispatches to `build-feature` when picked up).
- `new-bug` — file a `bug`-labeled issue enriched with codebase context on the board
  (no type prompt; dispatches to `fix-bug` when picked up).
- `finish-ticket` — commit to `main` with `Closes #n`; user pushes from the IDE.
- `milestone-status` — what's left on a milestone.

**Automation owned by GitHub (do not duplicate):** new issue → board as `Backlog`;
**issue closed → `Done`**. Claude moves `Ready→In progress` only. When the user
pushes `main`, the `Closes #n` commit auto-closes the issue and the built-in
**"Issue closed → Done"** workflow moves the ticket — Claude never sets `Done`
itself. The user prioritizes the Ready column (capped at 5) and pushes `main`.
(These built-in workflows are UI-configured; see the `github-projects-workflow-setup`
memory for the one-time setup state.)

Milestone context lives in `docs/milestones/<kebab-title>.md` — read the relevant one
when working a ticket. Exact IDs and `gh` command recipes are in the
`github-projects-integration` memory.

## Project status

Tabaway is in **planning / pre-implementation**. The architecture below was designed with the project owner, but **no code is scaffolded yet** — the repo contains only git and this file. Treat "Planned commands" and the structure below as the intended target, not existing reality. Update this file as you scaffold.

## What Tabaway is

A cross-platform **desktop companion app** for engineers who work with LLM coding agents. While the agent runs, the user plays a quick keyboard game; when the agent finishes or needs input, Tabaway notifies them. The user pauses, switches back to the terminal, handles it, and resumes on their own terms. The name is the gesture: you *tab away*, play, and tab back.

It is **open source**, **free**, and funded by **GitHub Sponsors** (no paid features, no payment backend). Because it is a developer-facing OSS tool, **clarity, documentation, and a trustworthy security story matter as much as features** — developers must be able to read the code and trust it.

## Core flow

1. User runs `/game` inside their agent (Phase 1: Claude Code).
2. Tabaway launches/focuses and registers the session.
3. Hooks ping Tabaway as the agent works (`working`) and when it finishes / needs input (`waiting`).
4. On `waiting`, Tabaway alerts per the user's notification policy.
5. User pauses, handles the agent, returns, resumes.

## Tech stack (decided)

| Layer | Choice | Notes |
|---|---|---|
| Desktop shell | **Tauri v2** (Rust + system webview) | chosen over Electron for footprint; backend is Rust |
| Local server | **axum** on tokio, inside the Tauri backend | replaces the original brief's Express |
| Shell ↔ UI | **Tauri events** | replaces Electron IPC |
| UI | **React + TypeScript + Tailwind**, via **Vite** | |
| CLI | **Rust** native binary | shares `tabaway-core`; fast cold start (spawned by high-frequency hooks) |
| Shared types | **Rust source of truth + `ts-rs`** generates the TS | one contract across server / CLI / UI |
| Packaging | **Tauri bundler** | dmg/app (mac first); msi/deb/rpm/AppImage later |
| Workspace | **Cargo workspace + a frontend package** | |

## Repository layout (planned)

```
tabaway/
├── Cargo.toml                  # workspace
├── crates/
│   ├── tabaway-core/           # shared: Session + catalog types, wire/port/token contract,
│   │                           #         platform path resolution, runtime lockfile, ts-rs exports
│   └── tabaway-cli/            # native binary: register / ping / setup / uninstall
├── app/
│   ├── src-tauri/              # Tauri backend (depends on tabaway-core): axum server, tray, IPC
│   └── src/                    # React + TS: shell UI, sandboxed game host, theming
├── installers/homebrew/        # cask source (copied to the separate tap repo at release)
├── .github/FUNDING.yml         # GitHub Sponsors
└── CLAUDE.md
```

## Key architecture

### Game delivery — remote, sandboxed, lazy
- Games are **not bundled** into the app. Each game is a **self-contained web bundle** (any engine: vanilla canvas / Phaser / WASM) published to a **static catalog** and **downloaded on demand**, then cached on disk (LRU-bounded). The app ships with **zero** games.
- **Rotation:** launch with **10 games**, add **1/week** until a **50+** pool. The catalog is a static `catalog.json` (+ signed bundles) hosted under **`tabaway.app`** (e.g. `catalog.tabaway.app`) — rotation = edit the active list and redeploy. The app fetches the catalog live at runtime, so **rotation needs no app update and no user action**. (Tradeoff: a fresh install needs network before anything is playable — accepted.)
- **Each game runs in a sandboxed iframe denied Tauri `invoke`** (downloaded code is untrusted). Shell ↔ game communicate only through a **versioned `postMessage` SDK**: host→game `init`/`pause`; game→host `ready`/`score`/`resumed`/`exited`. `init` carries the game's **persisted local high score** so it can display it; the game reports scores via `score`, and the host updates the **per-game high score** (stored locally, survives teardown + restarts, never sent off-device). The SDK shim resumes a paused game on the first keypress (emits `resumed`); a game manages its own game-over **internally** (no `gameover`/`reset` messages), and emits `exited` when the user chooses to leave → the host tears down the iframe and returns to the catalog.
- **Only one game is mounted at a time** — tearing down the previous iframe bounds peak RAM.
- Catalog `GameEntry` carries a first-class **`memoryBudgetMB`** (cap `MAX_GAME_MEMORY_MB`, ~256): used as a publish-time **admission gate** (reject memory hogs), for **UI display**, and as a soft **runtime guardrail**. Integrity via `sha256` + optional signature.

### Security model — two orthogonal axes (keep both; document prominently)
- **Axis 1 — delivery integrity / provenance:** the catalog and bundles are hashed/signed, so only authentic, untampered code loads.
- **Axis 2 — runtime containment / least privilege:** the sandbox ensures even a buggy, dependency-poisoned, or maliciously-injected bundle cannot reach the OS, regardless of how it arrived.
- **Signing ≠ safety.** A signed game with an XSS bug or a poisoned dependency, run in the trusted webview, would be a full-machine compromise — the sandbox is what prevents that. This story is central to OSS trust and must be clearly documented.

### Notifications — a configurable policy seam
- Detection (a session → `waiting`) is decoupled from reaction via a `NotificationPolicy`.
- Initial behavior: window **focused** → auto-pause the game **or** in-app banner (user-configurable, default banner); **unfocused** → in-app banner. Built so OS notification / sound / tray are drop-in additions later. (This revises the original brief's "no auto-pause".)

### Session registry (Rust backend, in memory)
- `Session { id, project, source, status, registeredAt, lastPing }`; status `working` | `waiting`; source `claude-code` | `cursor` | `codex` | `vscode-agent`.
- Stale cleanup after **60s** with no ping. Multi-session, multi-agent aware. Alert if **any** session is `waiting`.

### Local HTTP server (axum) + runtime lockfile
- Endpoints: `/register`, `/ping` (`event=start|stop`), `/health`.
- **Bind 127.0.0.1 only**; validate `Origin`/`Host` (DNS-rebinding defense). Write **token + actual port + pid** to `~/.tabaway/runtime.json` so the CLI can discover/launch the app and survive port `7373` being taken.

### Persisted settings
- `~/.tabaway/config.json` (tauri-store): `lastGame` (resume-last on launch; standalone-playable once a game is cached), `notify.whileFocused`, and **per-game high scores** (`highScores[gameId]` — persisted locally, survives game teardown and app restarts, never sent anywhere).

## Claude Code integration (Phase 1)
- `/game` slash command → `tabaway-cli register …` (launch/focus the app, register the session).
- Hooks merged **non-destructively** into the user's `settings.json`: `Stop` + `Notification` → `waiting`; `PreToolUse` → `working` (also acts as heartbeat); ignore `SubagentStop`; `SessionEnd` → clean removal.
- **Hook input is JSON on stdin** (`session_id`, `cwd`, …) — NOT `$SESSION_ID`/`$PWD` env vars; the CLI must parse stdin. **Verify the exact schema and that `Notification`/`SessionEnd` exist before building.**
- The `settings.json` merge/unmerge is the **highest-risk code** (install must preserve foreign hooks; uninstall must remove only Tabaway's) → unit-test with fixtures.
- `tabaway-cli` subcommands: `register`, `ping`, `setup`, `uninstall`. **`tabaway-core::platform` is the single source of truth for all OS path differences** — the rest of the codebase stays platform-agnostic.

## Games & design
- **Keyboard preferred, mouse allowed.** Each catalog entry **declares its input type** (`keyboard` / `mouse` / `both`) so the UI can label it and the user can choose accordingly.
- **Pause/resume is agent-driven — no manual controls.** A game never pauses itself; there is **no pause button and no Escape-to-pause**. The *only* pause trigger is the agent going **`waiting`** (Claude needs the user): the host sends `pause`, the game freezes, and the host may show a consistent "paused — press any key" overlay (non-focus-stealing, so keystrokes still reach the game). **Resume = the first keypress** in the focused game: the SDK shim unfreezes and emits `resumed`. The game stays paused while the user is away, so it never plays unattended. The game-freeze (ends on the keypress) is **independent of the "agent needs you" indicator** (tray dot / banner), which persists until the agent returns to **`working`**.
- **Switching games:** the user leaves a game (an in-game exit/menu, ideally standardized by the SDK) → the game emits `exited` → the host tears down the iframe (freeing its memory) and shows the **catalog**. A game's own game-over/restart is internal — not a host concern.
- Shared identity: **arcade, early-90s pixel aesthetic**. **Game-design quality / fun is a first-class requirement.** Single visual style for now; **light/dark multi-theming is deferred** until users ask for it.
- Asset pipeline: **Rosebud.ai** (paid tier — grants commercial rights) for consistent generation from one project/context. Each generated game must still be wrapped in the package format (SDK, memory budget, declared input type).
- **Candidate games (ideas — launch-10 not finalized):** snake, pinball, dino-run, **bouncing-line** (keep a ball alive through obstacles by making it jump above/below them), Supaplex-like, Qix/Volfied-like, Space-Invaders-like, pong, battleship (**single-player vs CPU — no multiplayer for now**), Queens, minesweeper, Pac-Man-like, Breakout/Arkanoid-like.
  - **IP (firm rule):** clone **mechanics only** — ship **original names + original art**. Many listed titles are trademarked/copyrighted; never reuse their names, characters, sprites, or level designs.

## Cross-platform & distribution
- **macOS-first**, but stay portable: never hardcode OS paths (all path logic in `tabaway-core::platform`).
- **Unsigned** dev builds for now (right-click → Open); Apple signing/notarization wired up at release.
- Build in this repo (`gilad-solter/tabaway`). The Homebrew tap must be a **separate** repo, `gilad-solter/homebrew-tabaway` (brew convention), created at release; cask source lives in `installers/homebrew/` meanwhile.
- License: **MIT**. Donations: `.github/FUNDING.yml` → GitHub Sponsors.
- Domain: **`tabaway.app`** (owned) — landing site + catalog/bundle host (e.g. `catalog.tabaway.app`) + Tauri updater endpoint. Note: `.app` is HSTS-preloaded, so **HTTPS is mandatory** at the TLD level — reinforces the catalog's Axis-1 integrity.

## Phased rollout
- **Phase 1:** Claude Code (`/game`, `Stop`/`Notification`/`PreToolUse`/`SessionEnd` hooks), the Tauri app, the remote game pipeline, macOS.
- **Phase 2:** Cursor (VS Code extension, `source=cursor`) and Codex (wrapper script, `source=codex`) — both ping the same local server, so the core app is unchanged. Windows + Linux builds.

## Planned commands (NOT yet scaffolded — confirm/replace once the workspace exists)
- App dev: `cargo tauri dev`
- App build: `cargo tauri build`
- CLI: `cargo run -p tabaway-cli -- <subcommand>` · build: `cargo build -p tabaway-cli`
- Rust tests: `cargo test` (CLI/settings-merge fixtures: `cargo test -p tabaway-cli`)
- TS types: regenerated from Rust via `ts-rs` (exact wiring TBD at scaffold time)

## Hard constraints
- **No LLM API calls** — Tabaway only receives pings; it never talks to any model.
- **No backend service** — fully client-driven (static catalog); the only servers are the local axum instance and a static CDN.
- **No in-app telemetry (Phase 1)** — the app sends no usage data off-device. Usage is measured **passively**: CDN/catalog-fetch logs (per-game popularity + active launches), GitHub release/traffic stats, Homebrew/winget install counts, and cookieless analytics on the landing site. A short privacy note discloses log use. Local high scores stay on-device (not telemetry). Opt-in telemetry is deferred — revisit if behavioral depth (retention/replays) is needed.
- **Non-destructive install** — always merge the user's Claude config, never overwrite; uninstall removes only Tabaway's entries.
- **Keyboard preferred** (games declare input type: keyboard/mouse/both), **arcade-90s** visual identity (multi-theme deferred).
- **Sandbox every game**; **sign the catalog**. Keep both security axes.
- **Single source of truth for OS paths** in `tabaway-core`.

## Open questions
- Final **launch-10** game list + IP-safe per-game names.
- Exact `/game` **launch-vs-focus** mechanics via the lockfile.
- **Verify** Claude Code hook stdin schema + `Notification`/`SessionEnd` availability.
- Multi-session **`waiting`** banner behavior (list? count? most-recent?).
- **postMessage SDK** message *payloads* + version-compat rules (the message set itself is settled: host→game `init`/`pause`; game→host `ready`/`score`/`resumed`/`exited`).
- **Cache eviction** policy specifics.
- **Telemetry (deferred — revisit later):** Phase 1 is telemetry-free (passive signals only); decide later whether to add opt-in telemetry for behavioral depth.
