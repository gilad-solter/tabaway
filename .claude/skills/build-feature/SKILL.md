---
name: build-feature
description: End-to-end workflow for implementing a feature in Tabaway. Runs five phases: (1) requirement discovery via targeted questions, (2) implementation using the project stack (Rust/Tauri v2, axum, React+TS+Tailwind, ts-rs), (3) self-directed code review, (4) tests written and run locally, (5) targeted manual-test suggestions. Use when the user says "build feature", "implement X", or "add X to Tabaway".
---

# Build Feature — Tabaway

Five-phase workflow: gather requirements → implement → review → test → suggest
manual checks. Follow each phase fully before moving to the next. `CLAUDE.md` is the
architecture source of truth — read it (and any relevant `docs/milestones/<slug>.md`)
before starting.

> Tabaway is early — some crates/files below may not exist yet. When a target is
> missing, the feature includes **scaffolding** it per the planned repo layout in
> `CLAUDE.md` (keep that file's structure section updated as you scaffold).

---

## Phase 1 — Requirement Discovery

Before writing a single line of code, interview the developer until the feature is
fully understood. Ask **one question at a time**; for each, propose a concrete answer
from `CLAUDE.md` + the codebase, then ask the developer to confirm or correct. Do not
proceed to Phase 2 until every item is resolved.

### Questions to resolve (in order)

**Scope**
1. Which rollout phase (Phase 1 = Claude Code / Phase 2 = Cursor + Codex + Windows/Linux)? Which surface does it touch — the **CLI**, the **Rust backend** (axum server / session registry / tray / Tauri events), the **shared core**, the **frontend shell**, the **game SDK/host**, or the **remote catalog pipeline**?
2. Which crate(s) / package: `crates/tabaway-core`, `crates/tabaway-cli`, `app/src-tauri`, `app/src`? (If it spans Rust + TS, expect a shared-types change — see Q4.)
3. Is it new capability or a change to the core loop (`/game` → register → ping → `working`/`waiting` → notify → resume)?

**Contract & shared types**
4. Does it change the Rust↔TS contract (Session / catalog types, the wire/port/token contract)? If yes it lives in `tabaway-core` and the TS is **regenerated via ts-rs** — both sides consume the generated types; never hand-write a duplicate.
5. Does it add/change an HTTP endpoint (`/register`, `/ping?event=start|stop`, `/health`) or the **postMessage SDK** (host→game `init`/`pause`; game→host `ready`/`score`/`resumed`/`exited`)? The message *set* is settled — only payloads/version-compat are open. State the version-compat rule for any change.

**Security model (both axes — central to OSS trust; see CLAUDE.md)**
6. Does it touch downloaded/untrusted game code or the iframe host? Then **Axis 2 (runtime containment)** is law: the game iframe is denied Tauri `invoke`; all host↔game comms go **only** through the versioned postMessage SDK. A game can never reach the OS.
7. Does it touch catalog fetch / bundle loading? Then **Axis 1 (delivery integrity)** is law: verify `sha256` (+ optional signature) **before** loading a bundle; HTTPS only (`.app` is HSTS-preloaded). Signing ≠ safety — both axes must hold.
8. Does it touch the game memory budget? Respect `memoryBudgetMB` / `MAX_GAME_MEMORY_MB` (~256) as publish-time admission gate + UI display + soft runtime guardrail. Only one game iframe is mounted at a time (bounds peak RAM).

**Platform & filesystem**
9. Does it read/write OS paths (`~/.tabaway/runtime.json`, `~/.tabaway/config.json`, the game cache, the user's Claude `settings.json`)? **All path logic MUST go through `tabaway-core::platform`** — the single source of truth. Never hardcode an OS path anywhere else.
10. Does it touch the Claude Code `settings.json` merge/unmerge — the **highest-risk code**? Install must preserve foreign hooks; uninstall must remove **only** Tabaway's entries. This mandates fixture-based unit tests in Phase 4.

**Behavior**
11. Notifications: does it change **detection** (a session → `waiting`) or **reaction** (the `NotificationPolicy`)? Keep them decoupled. Default: focused → auto-pause-or-banner (default banner); unfocused → banner. The game-freeze (ends on first keypress → `resumed`) is independent of the "agent needs you" indicator (persists until the agent returns to `working`).
12. Session lifecycle: registry holds `Session { id, project, source, status, registeredAt, lastPing }`; stale cleanup after **60s** with no ping; multi-session/multi-agent aware; alert if **any** session is `waiting`. Does the change affect these?
13. Pause/resume is **agent-driven only** — no pause button, no Esc-to-pause; resume = first keypress in the focused game. Switching games = game emits `exited` → host tears down iframe → catalog. Does the change respect this?

**Constraints (hard — never violate; see CLAUDE.md "Hard constraints")**
14. Confirm the change keeps: **no LLM API calls**; **no backend service** (only the local axum instance + a static CDN catalog); **no in-app telemetry** (Phase 1); **non-destructive** Claude config merge; **keyboard-preferred** games declaring input type; **arcade-90s** identity; **sandbox every game + sign the catalog**; MIT/OSS readability.

**Edge cases**
15. Bad states: port `7373` already taken (lockfile records the actual port + pid → fallback); fresh install with **no network** (no games cached → nothing playable yet — accepted); stale `runtime.json` / dead pid; a bundle that fails integrity; multiple agents going `waiting` at once.

Do not proceed until every question is answered. Summarize the agreed spec in a brief
bullet list before moving on.

---

## Phase 2 — Implementation

Implement all layers together — do not defer tests to a follow-up (see Phase 4).

### Stack reference
- **Desktop shell / backend:** Tauri v2 (Rust + system webview); **axum** on tokio inside the Tauri backend; shell↔UI via **Tauri events**. Code in `app/src-tauri` (depends on `tabaway-core`).
- **Shared core:** `crates/tabaway-core` — Session + catalog types, wire/port/token contract, **platform path resolution**, runtime lockfile, **ts-rs** exports. Rust is the source of truth; TS is generated.
- **CLI:** `crates/tabaway-cli` — `register` / `ping` / `setup` / `uninstall`; fast cold start (spawned by high-frequency hooks). Shares `tabaway-core`.
- **Frontend:** React + TypeScript + **Tailwind** via **Vite**, in `app/src` — shell UI, sandboxed game host, theming. For React work use `/senior-frontend`. **Arcade early-90s pixel aesthetic**; light/dark multi-theming deferred.
- **Spec:** `CLAUDE.md` (architecture, security model, constraints) + `docs/milestones/<slug>.md` for the ticket's milestone.

### Implementation checklist

**Shared types / contract (if any)**
- [ ] Edit the Rust types in `tabaway-core`; derive ts-rs exports.
- [ ] Regenerate the TS bindings (the ts-rs export step) and commit the generated output — never hand-edit it.
- [ ] If a wire/SDK/endpoint shape changed, bump/version it and note the compat rule.

**Rust backend (`app/src-tauri`)**
- [ ] Implement axum handlers for affected endpoints; **bind `127.0.0.1` only**; **validate `Origin`/`Host`** (DNS-rebinding defense).
- [ ] Update the in-memory session registry; honor the 60s stale-cleanup and "any session `waiting` → alert" rule.
- [ ] Emit Tauri events to the UI rather than coupling backend logic to the view.
- [ ] On startup, write/refresh `~/.tabaway/runtime.json` (token + actual port + pid) via `tabaway-core::platform`.

**CLI (`crates/tabaway-cli`)**
- [ ] Parse **hook input as JSON on stdin** (`session_id`, `cwd`, …) — NOT `$SESSION_ID`/`$PWD` env vars. Verify the exact Claude Code hook schema before relying on a field.
- [ ] For `setup`/`uninstall`: **non-destructive** merge into the user's `settings.json` (`Stop` + `Notification` → `waiting`; `PreToolUse` → `working`/heartbeat; ignore `SubagentStop`; `SessionEnd` → clean removal). Uninstall removes only Tabaway's entries.
- [ ] Discover/launch the app via the runtime lockfile; survive port `7373` being taken.

**Frontend (`app/src`)**
- [ ] Build React/TS components per existing patterns; Tailwind for styling; arcade-90s identity.
- [ ] Game host: mount **one** sandboxed iframe at a time, **denied Tauri `invoke`**; communicate only via the versioned postMessage SDK; pass the persisted high score in `init`; update the per-game high score on `score`; tear down on `exited`.
- [ ] Pause overlay must be **non-focus-stealing** (keystrokes still reach the game so the first keypress resumes).
- [ ] Persist settings to `~/.tabaway/config.json` (tauri-store): `lastGame`, `notify.whileFocused`, `highScores[gameId]` — high scores **never** leave the device.

**Cross-cutting**
- [ ] Any OS path → `tabaway-core::platform` (no hardcoded paths elsewhere).
- [ ] Bundle integrity (`sha256` + optional signature) verified before any downloaded code runs.
- [ ] No new network calls beyond the static catalog/bundle host + the local axum server; no LLM calls; no telemetry.

---

## Phase 3 — Code Review

Before writing tests, do a self-directed review of what you just produced. Review
every file you touched plus any whose behavior changed indirectly. For each finding,
decide: **fix now**, **defer with reason**, or **not an issue**.

**Correctness (highest priority)**
- [ ] axum server binds `127.0.0.1` only and validates `Origin`/`Host` — no path that accepts a cross-origin/rebinding request.
- [ ] Session state transitions are correct: `working`↔`waiting`, lastPing updates, 60s stale cleanup, "any `waiting` → alert", multi-session correctness.
- [ ] The runtime lockfile is written atomically and the port-taken fallback actually works; a stale pid is detected, not trusted blindly.
- [ ] Race/edge cases: concurrent pings, two agents going `waiting` together, a game `exited` mid-pause, fresh install with no cached games.

**Security-model compliance (both axes — non-negotiable)**
- [ ] **Axis 2:** the game iframe genuinely cannot `invoke` Tauri; no host capability leaks through the postMessage bridge; the SDK only accepts the defined message set with validated payloads.
- [ ] **Axis 1:** every downloaded bundle is hash/signature-verified **before** execution; all catalog/bundle fetches are HTTPS; a tampered/oversized bundle is rejected (memory budget enforced).
- [ ] No untrusted input is trusted as a path, a command, or a capability.

**Platform-path centralization**
- [ ] Every OS path goes through `tabaway-core::platform`. Grep your diff for hardcoded `~`, `/Users`, `%APPDATA%`, `.tabaway` outside that module — each is a bug.

**Claude config merge (if touched)**
- [ ] Install preserves foreign hooks byte-for-byte; uninstall removes only Tabaway's entries and leaves the rest intact (including ordering and unrelated keys). This is the highest-risk code — be paranoid.

**Contract / ts-rs sync**
- [ ] Generated TS matches the Rust types (regenerated, not hand-edited); no drift between server, CLI, and UI; version-compat rule documented for any wire/SDK change.

**Clarity & docs (OSS trust)**
- [ ] Public/security-relevant code is readable and commented where the *why* isn't obvious — a developer auditing the repo can follow it. Update `CLAUDE.md` if structure/decisions changed; update the security-model docs if either axis changed.

**Dead code / stale references**
- [ ] Unused imports, dead `cfg`, leftover `println!`/`dbg!`/`console.log`, speculative deps in `Cargo.toml`/`package.json` never used.
- [ ] Comments referencing removed flags, renamed endpoints, or the previous SDK message set.

**Rust idiom & type safety**
- [ ] `unwrap()`/`expect()` only where a panic is truly correct; otherwise propagate `Result`. No silent error swallowing.
- [ ] No needless `clone`/allocation in hot paths (hooks are high-frequency); `cargo clippy` clean.
- [ ] TS: no unjustified `any`/`as`; props/types sound.

**Consistency**
- [ ] Rust: `cargo fmt`-clean; module/file naming matches the crate. TS: PascalCase components, camelCase utils. Error-message voice consistent.

### Output of this phase
Post a short review summary with three buckets — **Fixed** (what changed + why),
**Deferred** (what you left + the reason), **Not an issue** (looked suspicious, is
correct). Apply every "Fixed" item before Phase 4.

### When to skip
Almost never. Exceptions: a one-line fix, a typo, a content/copy-only change.

---

## Phase 4 — Tests

Write and run tests in the same pass as the implementation.

### What to write
**Rust unit tests** (`#[cfg(test)]` / `cargo test`)
- Pure logic: session-registry transitions, stale-cleanup timing, lockfile parse/port-fallback, catalog integrity verification, memory-budget gate, platform path resolution per OS.

**Rust fixture tests for the settings.json merge** (`cargo test -p tabaway-cli`) — **mandatory if you touched it**
- Fixtures: empty settings, settings with foreign hooks, settings already containing Tabaway's hooks. Assert: install merges without dropping foreign hooks; uninstall removes only Tabaway's; round-trip (install→uninstall) returns the file to its original state.

**Server/integration tests**
- Endpoints (`/register`, `/ping`, `/health`): happy path; rejected `Origin`/`Host`; non-loopback bind refused. Assert state changes in the registry.

**Frontend tests** (vitest, if the TS test harness exists)
- postMessage SDK: host→game and game→host message handling, version-compat behavior, high-score update on `score`, teardown on `exited`. Assert the iframe is denied `invoke`.

### Running tests locally
```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test                       # all Rust tests
cargo test -p tabaway-cli        # settings-merge fixtures
# Frontend (if configured):
npm test --prefix app            # or: pnpm -C app test  (vitest)
npx tsc --noEmit --project app   # TS typecheck
```
All checks must pass before the feature is complete. Fix the root cause of any
failure — never skip or suppress it. If a wire/SDK/type changed, confirm the ts-rs
output was regenerated (a stale binding is a failure).

### Coverage requirements per change type
| Change type | Required tests |
|---|---|
| New/changed axum endpoint | Integration test: happy path + rejected Origin/Host + loopback-only |
| Session registry logic | Unit test: transitions + 60s stale cleanup + any-`waiting` alert |
| `settings.json` merge/unmerge | Fixture tests: preserve foreign hooks, remove only ours, install→uninstall round-trip |
| Catalog/bundle loading | Unit test: rejects bad hash/signature + over-budget bundle |
| Platform path logic | Unit test per supported OS (table-driven) |
| postMessage SDK change | vitest: each message + version-compat + invoke-denied |

---

## Phase 5 — Manual Test Suggestions

After automated tests pass, surface a short list of manual flows to run in
`cargo tauri dev` — only what automation can't reach (real webview behavior,
focus/keyboard, multi-session timing, the actual sandbox boundary, "feel").

### How to choose flows
Suggest **up to 5** (fewer is fine, even one — no padding). Prefer flows that meet at
least one of:
1. **High blast radius** — a regression corrupts on-disk state (`runtime.json`, `config.json`, the user's Claude `settings.json`) or breaks the core `/game` loop.
2. **Multi-session / timing** — two agents registered; one goes `waiting` while the other is `working`; assert the indicator + policy fire correctly and clear only when all return to `working`. Stale cleanup after 60s.
3. **Real-webview concerns** — focus order, the non-focus-stealing pause overlay, first-keypress resume, keyboard input reaching the game, tray interaction.
4. **The sandbox boundary itself** — load a game and confirm it cannot reach Tauri/OS; a deliberately-bad bundle is rejected by integrity check.
5. **Integrations not stubbed** — the real `/game` slash command + hooks firing from a live Claude Code session; port `7373` taken → lockfile fallback launch.
6. **Visual / arcade feel** — pixel aesthetic correct, banner/tray rendering, latency of pause→resume.

Skip anything an automated test already covers end-to-end.

### Output format — one flow at a time, interactively
Do **not** dump the whole list. Reveal the **first** flow, then ask the developer to
**approve / skip / comment**. Wait for their response:
- **Approve** → next flow.
- **Skip** → drop it, next.
- **Comment / found a bug** → fix it; if code changed, **re-run the affected tests + `cargo clippy` + `cargo fmt --check` (+ TS checks)** before continuing, and **re-derive the remaining flows** in light of the change.

For each flow keep it to ~4 lines: **What** (action sequence), **As who/what**
(which session/surface), **Watch for** (the specific observable signal of a
regression — name it), **Why this and not a test** (what automation misses). Aim for
a <2-minute reproduction.

#### Example (present just this, then wait)
```
Manual flow 1 of up to 3 — Two agents, one goes waiting
- What: register session A and B; drive A to `waiting` while B stays `working`
- As: two Claude Code sessions pinging the local server
- Watch for: the "agent needs you" indicator appears; the game pauses per policy; it clears only when A returns to `working`, not while B is still working
- Why not a test: real Tauri-event + webview timing across two live sessions

Approve, skip, or tell me what to change — then I'll show the next.
```

### Changes after a flow (or any post-Phase-4 edit)
Any time you edit code after the automated tests ran, bring the checks back to green
before calling it done: re-run the relevant `cargo test` (full suite if broad),
`cargo clippy`, `cargo fmt --check`, and the TS checks. Never end on code edited since
its last test run.

### When to skip this phase
Skip only for pure refactors with no behavior change, type-only edits, or
comment/copy changes.

---

## Definition of Done
- [ ] All Phase 1 questions answered; spec confirmed by the developer
- [ ] Shared types changed in `tabaway-core` and ts-rs bindings **regenerated** (if applicable)
- [ ] Rust backend / CLI / frontend implemented together per the stack
- [ ] axum binds loopback-only and validates Origin/Host (if endpoints touched)
- [ ] Every OS path goes through `tabaway-core::platform`
- [ ] Sandbox + catalog-integrity invariants upheld (both security axes) where touched
- [ ] `settings.json` merge is non-destructive (if touched) and fixture-tested
- [ ] **Phase 3 review complete** — summary posted (Fixed / Deferred / Not-an-issue); every "Fixed" applied
- [ ] Rust tests + settings-merge fixtures + TS tests written and passing
- [ ] `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` pass; TS typecheck/tests pass — **re-run after any change made during Phase 5 or later**
- [ ] `CLAUDE.md` / security docs updated if structure, decisions, or either security axis changed
- [ ] **Phase 5 manual flows presented one at a time** — up to 5 (no padding), each awaiting approve/skip/comment, remaining flows re-derived when a flow triggers a code change
