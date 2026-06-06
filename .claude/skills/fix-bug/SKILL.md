---
name: fix-bug
description: End-to-end workflow for diagnosing and fixing bugs in Tabaway. Runs three phases: (1) diagnosis via targeted questions to fully understand the failure, (2) root-cause fix using the project stack (Rust/Tauri v2, axum, React+TS, ts-rs), (3) a regression test that fails on the unfixed code and passes on the fix. Use when the user says "fix bug", "broken", "not working", "error in X", or "debug X".
---

# Fix Bug — Tabaway

Three-phase workflow: diagnose → fix → verify. Follow each phase fully before moving
on. `CLAUDE.md` is the architecture source of truth.

---

## Phase 1 — Bug Diagnosis

Before touching code, gather enough to locate the root cause with confidence. Ask
**one question at a time**; propose an answer from the codebase where possible, then
ask the developer to confirm or correct.

### Questions to resolve (in order)

**Symptom**
1. What is the exact failure? Rust panic / error / wrong UI / wrong behavior — paste the full stack trace, panic message, or console output verbatim.
2. Regression (worked before) or never-correct defect? If a regression, what changed recently (a commit, a dependency bump, a catalog change)?
3. Which surface triggers it — the **CLI** (a hook firing), the **Rust backend** (axum / session registry / tray / Tauri events), the **shared core**, the **frontend shell**, a **game in its iframe**, or the **catalog/bundle** path? Which OS?

**Reproduction**
4. Reproducible locally under `cargo tauri dev`? If yes, the exact steps. If no, what build/environment (a packaged build, a specific machine/OS)?
5. Is there a specific session id, game id, or on-disk state (`runtime.json`, `config.json`, the user's `settings.json`) that reliably triggers it?
6. Deterministic or intermittent? If intermittent, does it correlate with timing/load (concurrent pings, port `7373` taken, two agents going `waiting`, a slow/failed catalog fetch)?

**Scope**
7. Which layer is failing — CLI / `tabaway-core` / axum server / session registry / Tauri-event bridge / React UI / game-host postMessage SDK / catalog integrity?
8. Does it touch the **security model** (a sandbox-boundary weakness, a catalog/bundle integrity bypass), **on-disk data** (corrupt `runtime.json`/`config.json`, or — worst — the user's foreign Claude hooks clobbered by the merge), or **platform paths** (a hardcoded path that breaks on another OS)?
9. Is the failure silent (wrong state, no error) or loud (panic / 4xx-5xx from axum / crash / visible UI error)?

**Signals**
10. What's in the `cargo tauri dev` console / terminal output around the failure? (Phase 1 has no persistent server log file — the dev console is the primary signal.)
11. For a CLI/hook bug: what JSON arrived on stdin (`session_id`, `cwd`, …)? Confirm the CLI is parsing stdin, not `$SESSION_ID`/`$PWD` env vars, and that the hook event exists in Claude Code's schema.
12. For a game/iframe bug: what postMessage traffic crossed the host↔game bridge (`init`/`pause` ↔ `ready`/`score`/`resumed`/`exited`)?

Do not proceed until answers are confirmed. Write a one-paragraph root-cause
hypothesis before Phase 2.

---

## Phase 2 — Fix

Fix only what is broken. Do not refactor surrounding code or add unrelated features.

### Stack reference
- **Backend:** Tauri v2 (Rust), axum on tokio, Tauri events — `app/src-tauri`.
- **Shared core:** `crates/tabaway-core` — types, wire/port/token contract, **platform paths**, lockfile, ts-rs.
- **CLI:** `crates/tabaway-cli` — `register`/`ping`/`setup`/`uninstall`.
- **Frontend:** React + TS + Tailwind via Vite — `app/src` (for React fixes use `/senior-frontend`).
- **Spec:** `CLAUDE.md` + the relevant `docs/milestones/<slug>.md`.

### Fix checklist

**Fix the root cause, not the symptom**
- [ ] If state is wrong because a registry transition or stale-cleanup rule is wrong, fix the rule — not the caller that reads the bad state.
- [ ] If a value is wrong because a wire/SDK payload is mis-shaped, fix the type in `tabaway-core` and **regenerate the ts-rs bindings** (don't patch one side).

**Security-relevant bugs (treat as high severity)**
- [ ] Sandbox weakness (a game reaching a host capability, the iframe able to `invoke`): close the hole at the boundary; never widen the SDK surface to make a game "work".
- [ ] Catalog/bundle integrity bypass (a bundle running before `sha256`/signature verification, a non-HTTPS fetch, an over-budget bundle slipping through): restore the check **before** execution.

**Platform-path bugs**
- [ ] If the bug is a hardcoded OS path, move it into `tabaway-core::platform` and route all callers through it — don't sprinkle another special case.

**Claude `settings.json` merge bugs (highest-risk code)**
- [ ] If install dropped/duplicated a foreign hook, or uninstall removed more than Tabaway's entries, fix the merge logic and add the failing fixture (Phase 3). If a user's file was already corrupted, document what's unrecoverable — never fabricate the lost hooks.

**Frontend / game-host bugs**
- [ ] If a stale view: ensure the right Tauri event updates the UI rather than papering over it client-side.
- [ ] Pause/resume: pause is **agent-driven only**; resume is the **first keypress**; the overlay must be **non-focus-stealing**. Fix to honor this — don't add a manual pause control.
- [ ] Teardown: a game leaves via `exited` → host tears down the single iframe. Fix leaks by ensuring teardown actually frees the iframe.

**Concurrency / lifecycle**
- [ ] Races (concurrent pings, two agents `waiting`, port `7373` taken): prefer a correct lock/ownership model over retry hacks. The lockfile must record the **actual** port + pid and survive `7373` being taken.

### Logging at the fix site
- [ ] Add a structured log/trace at the failure point so the same bug is detectable next time (`session_id`, the surface, the bad state). If it was a silent failure, make it loud (an explicit error/trace) rather than swallowing it.

---

## Phase 3 — Regression Test

Write **one** test that would have caught this bug: it must fail on the unfixed code
and pass on the fix. No unrelated tests in this pass.

### What to write
- **Rust unit test** (`cargo test`) — for pure-logic bugs (registry transition, stale-cleanup timing, lockfile parse/port-fallback, catalog integrity, platform path). Reproduce the exact triggering input; assert correct output/state.
- **Rust fixture test** (`cargo test -p tabaway-cli`) — for any `settings.json` merge bug: add the exact settings fixture that triggered it; assert foreign hooks survive and only Tabaway's entries change; assert the install→uninstall round-trip restores the original.
- **Server/integration test** — for axum bugs: call the endpoint with the triggering request (e.g. a bad `Origin`, a non-loopback bind, a malformed ping) and assert the correct rejection/state.
- **vitest** — for a postMessage SDK / UI-logic bug: replay the message sequence that triggered it; assert correct handling (and that the iframe stays denied `invoke`).

### Running tests locally
```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test                       # all Rust tests
cargo test -p tabaway-cli        # settings-merge fixtures
npm test --prefix app            # frontend (vitest), if configured
npx tsc --noEmit --project app   # TS typecheck, if applicable
```
The regression test must pass after the fix. If it still fails, the root-cause
hypothesis was wrong — return to Phase 1. If the fix touched a wire/SDK/type,
confirm the ts-rs bindings were regenerated.

---

## Definition of Done
- [ ] Root-cause hypothesis written and confirmed
- [ ] Fix targets the root cause, not the symptom; no unrelated code changed
- [ ] Security invariants restored if the bug touched the sandbox or catalog integrity
- [ ] OS-path bugs routed through `tabaway-core::platform`
- [ ] `settings.json` merge correctness restored (if applicable); unrecoverable user data documented, never fabricated
- [ ] ts-rs bindings regenerated if a shared type/wire/SDK shape changed
- [ ] Structured log/trace added at the fix site so the failure is detectable in future
- [ ] Regression test written — fails on unfixed code, passes on the fix
- [ ] `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` pass; TS checks pass
