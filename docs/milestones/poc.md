# POC

> GitHub milestone: https://github.com/gilad-solter/tabaway/milestone/1
> Maps to: **Phase 1** in `IMPLEMENTATION_PLAN.md`
> Target date: TBD

## Goal

Prove the whole concept with the thinnest end-to-end vertical slice, on macOS: a
developer installs Tabaway, runs `/game` inside Claude Code, and the app launches (or
focuses), shows the agent's live status, and plays a real **sandboxed, downloaded**
game that **auto-pauses the moment the agent needs them** and **resumes on the first
keypress** when they return. Every architectural layer is touched; none is
gold-plated. Where a shortcut would diverge from the real architecture (game
delivery), the *real* code path runs against a *local* backend rather than being
faked — CDN/signing is deferred, the fetch→verify→cache→sandbox pipeline is not.

## Product requirements

Phase 1 acceptance criteria (from the plan — this is the Definition of Done):

1. `cargo tauri dev` runs the app; `cargo tauri build` produces an unsigned macOS `.app`/`.dmg`.
2. Fresh `/game` in Claude Code launches the app (or focuses it if running) and registers the session.
3. While the agent works the UI shows `working`; on `Stop`/`Notification` it flips to `waiting` within one ping cycle.
4. `waiting` triggers the configured `NotificationPolicy` (default: in-app banner; optional auto-pause when focused).
5. The demo game runs in a sandboxed iframe with **no** access to Tauri `invoke`, communicating only over the versioned postMessage SDK.
6. Agent `waiting` → game freezes; first keypress → game resumes and emits `resumed`. The "agent needs you" indicator persists until the agent returns to `working` (independent of the game-freeze).
7. The demo game's high score persists across teardown and app restart, stored locally, never sent off-device.
8. `SessionEnd` cleanly removes the session; stale sessions are reaped after 60s with no ping.
9. **Uninstall removes only Tabaway's hooks** and leaves any foreign hooks in `settings.json` intact (proven by fixture tests).
10. The whole flow survives port `7373` being already taken (lockfile-based discovery).

## Mock designs

None yet. (Arcade early-90s pixel aesthetic; the demo game sets the visual bar.)

## Technical design

Authoritative source: **`IMPLEMENTATION_PLAN.md` → Phase 1** (workstreams M1–M13,
sequencing, testing strategy, risks). Architecture decisions and constraints:
`CLAUDE.md`. Summary of the workstreams:

- **M1** Workspace & toolchain scaffolding (Cargo workspace, Tauri v2, Vite/React/TS/Tailwind, ts-rs, CI, repo hygiene).
- **M2** `tabaway-core` — domain + catalog types, the wire contract, the **`platform`** module (single source of truth for OS paths), the runtime lockfile, ts-rs derives.
- **M3** Local **axum** server — `/register`, `/ping`, `/health`; bind `127.0.0.1` only; `Origin`/`Host` validation; bearer token; port-`7373` fallback written to the lockfile.
- **M4** Session registry + Tauri event bridge — in-memory, 60s stale cleanup, "any session `waiting` → alert", full-snapshot events to the UI.
- **M5** `tabaway-cli` — `register`/`ping`/`setup`/`uninstall`; **stdin JSON** hook input (not env vars); lockfile-based launch-vs-focus; cold-start-lean.
- **M6** Claude Code integration (**highest risk; test-first**) — **verify the hook stdin schema + `Notification`/`SessionEnd` availability against a live install first**; non-destructive `settings.json` merge; uninstall removes only Tabaway's entries; fixture tests incl. foreign hooks + round-trip equality.
- **M7** Notification policy seam — `NotificationPolicy` decoupling detection from reaction; focused→auto-pause-or-banner (default banner), unfocused→banner; OS notif/sound/tray are drop-in later.
- **M8** Desktop UI shell — tray, multi-session status view, tray dot + non-focus-stealing banner.
- **M9** Game host + **postMessage SDK v0** — sandboxed iframe denied `invoke`; host→game `init`/`pause`, game→host `ready`/`score`/`resumed`/`exited`; resume-on-first-keypress; one game mounted at a time; local high-score handling.
- **M10** Local catalog + **fetch→verify(sha256)→cache→sandbox** pipeline (real path, local source; signing deferred).
- **M11** The **one demo game** (recommend snake-like) — full SDK lifecycle, `input_type: keyboard`, declared `memory_budget_mb`, original name + art.
- **M12** Persisted settings (`~/.tabaway/config.json`): `lastGame`, `notify.whileFocused`, `highScores[gameId]`.
- **M13** Packaging — unsigned macOS `.app`/`.dmg`; Homebrew cask source authored in `installers/homebrew/`.

Two security axes apply from day one: even the demo game runs in the denied-`invoke`
sandbox (Axis 2) and bundles are sha256-verified (Axis 1; signing lands in Tenner).

## Out of scope

The real CDN / `catalog.tabaway.app`, bundle **signing**, live rotation, more than
one game, the Rosebud.ai production pipeline, the publish-time admission gate,
Windows/Linux builds, Cursor/Codex sources, Apple signing/notarization — all of these
are **Tenner** (Phase 2).
