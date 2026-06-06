# Tabaway — Technical Implementation Plan

> Companion to `CLAUDE.md`. `CLAUDE.md` is the *what* and *why* (locked decisions);
> this document is the *how* and *in what order*. Update both as the project moves
> from planning into code.

## Guiding approach

- **Vertical slice first.** Phase 1 builds the thinnest end-to-end path that proves
  the whole concept: `/game` → app launches → hooks ping → notification fires →
  a real game pauses and resumes. Every layer is touched, none is gold-plated.
- **Same code path at small scale.** Where a Phase-1 shortcut would diverge from the
  real architecture (e.g. game delivery), we run the *real* code path against a
  *local* backend rather than faking it. The CDN/signing is deferred, the
  fetch→verify→cache→sandbox pipeline is not.
- **Highest-risk code gets tests first.** The `settings.json` merge/unmerge and the
  Claude Code hook contract are the two things that can silently break a user's
  environment — they are built test-first against fixtures, and the hook schema is
  *verified against a live Claude Code install before any code depends on it*.
- **The two security axes are non-negotiable from day one.** Even the single demo
  game runs in the denied-`invoke` sandbox (Axis 2). Integrity hashing (Axis 1,
  sha256) is in from the start; bundle *signing* lands with the real CDN in Phase 2.

The two phases below map directly to the request:

| Phase | Deliverable | Proves |
|---|---|---|
| **1** | Claude Code integration + desktop app + notifications + **one demo game** | The whole loop works, end to end, on macOS. |
| **2** | **5 ship-ready games** + the real remote catalog/CDN pipeline | Tabaway is a product users actually want to launch. |

---

# Phase 1 — Foundation: integration, app, notifications, one demo game

### Goal

A developer can install Tabaway, run `/game` inside Claude Code, and have the app
launch, show the agent's live status, and play a real (sandboxed, downloaded) game
that **auto-pauses the moment the agent needs them** and **resumes on the first
keypress** when they come back.

### Definition of done (Phase 1 acceptance criteria)

1. `cargo tauri dev` runs the app; `cargo tauri build` produces an unsigned macOS `.app`/`.dmg`.
2. Fresh `/game` in Claude Code launches the app (or focuses it if running) and registers the session.
3. While the agent works, the UI shows `working`; on `Stop`/`Notification` it flips to `waiting` within one ping cycle.
4. `waiting` triggers the configured `NotificationPolicy` (default: in-app banner; optional auto-pause when focused).
5. The demo game runs in a sandboxed iframe with **no** access to Tauri `invoke`, communicating only over the versioned postMessage SDK.
6. Agent `waiting` → game freezes; first keypress → game resumes and emits `resumed`. The "agent needs you" indicator persists until the agent returns to `working` (independent of the game-freeze).
7. The demo game's high score persists across teardown and app restart, stored locally, never sent off-device.
8. `SessionEnd` cleanly removes the session; stale sessions are reaped after 60s with no ping.
9. **Uninstall removes only Tabaway's hooks** and leaves any foreign hooks in `settings.json` intact (proven by fixture tests).
10. The whole flow survives port `7373` being already taken (lockfile-based discovery).

### Architecture under construction (Phase 1 scope of `CLAUDE.md`)

```
Claude Code ──hook stdin(JSON)──► tabaway-cli ──HTTP──► axum (in Tauri backend)
   /game ─────────────────────────► register ──launch/focus──►  ▲
                                                                 │ Tauri events
                                          Session registry ──────┘
                                          NotificationPolicy ──► React UI ──► sandboxed game iframe
                                                                              ▲ postMessage SDK
                                                          local catalog ──fetch→verify→cache──┘
```

### Workstreams

Ordered by dependency. Items within a milestone can largely proceed in parallel.

#### M1 — Workspace & toolchain scaffolding
- Cargo workspace (`Cargo.toml`) with members `crates/tabaway-core`, `crates/tabaway-cli`, `app/src-tauri`.
- Tauri v2 app init under `app/`; Vite + React + TypeScript + Tailwind under `app/src/`.
- `ts-rs` wired so `cargo test` (or a dedicated `export_bindings` test) regenerates TS types into `app/src/bindings/`.
- Baseline CI (GitHub Actions): `cargo fmt --check`, `cargo clippy`, `cargo test`, `tsc --noEmit`, frontend build.
- Repo hygiene: `.github/FUNDING.yml` (Sponsors), MIT `LICENSE`, `installers/homebrew/` placeholder.
- **DoD:** `cargo tauri dev` boots an empty window; a sample Rust type appears as generated TS.

#### M2 — `tabaway-core` (the shared contract)
- **Domain types:** `Session { id, project, source, status, registered_at, last_ping }`,
  `SessionStatus { Working, Waiting }`, `Source { ClaudeCode, Cursor, Codex, VscodeAgent }`.
- **Catalog types:** `GameEntry` incl. first-class `memory_budget_mb`, `input_type { Keyboard, Mouse, Both }`, `sha256`, optional `signature`, bundle URL/version. `MAX_GAME_MEMORY_MB` const (~256).
- **Wire contract:** request/response structs for `/register`, `/ping`, `/health`; the token + port + pid lockfile shape.
- **`platform` module — single source of truth for all OS paths** (`~/.tabaway/`, Claude `settings.json` location, cache dir, config path). Nothing else in the codebase computes OS paths.
- **Runtime lockfile** read/write helpers for `~/.tabaway/runtime.json` (token, actual port, pid).
- **`ts-rs` derives** on every type that crosses the wire or hits the UI.
- **DoD:** `cargo test -p tabaway-core` green; generated TS compiles; one `platform` unit test per supported path.

#### M3 — Local server (axum, inside the Tauri backend)
- Endpoints: `POST /register`, `POST /ping` (`event=start|stop`), `GET /health`.
- **Bind `127.0.0.1` only.** Reject requests failing `Origin`/`Host` validation (DNS-rebinding defense).
- Bearer **token** auth (token minted at startup, written to lockfile).
- **Port fallback:** try `7373`, increment/seek a free port if taken; write the *actual* port + pid + token to the lockfile on bind.
- **DoD:** integration tests hit each endpoint over loopback; bad `Origin` is rejected; second instance picks a different port and rewrites the lockfile.

#### M4 — Session registry + Tauri event bridge
- In-memory registry (behind a `tokio` lock) keyed by session id; status transitions `working`/`waiting`.
- **Stale cleanup:** background task reaps sessions with no ping for **60s**.
- **Aggregate alert rule:** emit "needs attention" if **any** session is `waiting`.
- On every state change, emit a **Tauri event** to the UI (full session list snapshot, so the UI is multi-session aware).
- **DoD:** unit tests for transitions + stale reaping (with a controllable clock); UI receives events in `cargo tauri dev`.

#### M5 — `tabaway-cli` (native binary)
- Subcommands: `register`, `ping`, `setup`, `uninstall`.
- **Parse hook input as JSON on stdin** (`session_id`, `cwd`, …) — *not* env vars.
- **App discovery/launch:** read lockfile; if app running, focus + register; else launch the Tauri app then register (resolve the `/game` launch-vs-focus mechanic here — see Open Questions).
- **Cold-start sensitive** (spawned by high-frequency `PreToolUse`): keep dependencies lean, avoid heavy startup work; `ping` must be near-instant and fail silently if the app is gone.
- **DoD:** `cargo run -p tabaway-cli -- ping --event start` updates a running app; `register` launches a cold app.

#### M6 — Claude Code integration (highest-risk; build test-first)
- **VERIFY FIRST (blocker):** confirm the exact hook stdin schema and that `Notification` and `SessionEnd` hook events exist in the installed Claude Code version. No code merges hooks until this is confirmed against a live install. *(Open question in `CLAUDE.md`.)*
- `setup` writes the `/game` slash command and **non-destructively merges** hooks into the user's `settings.json`:
  - `Stop` + `Notification` → `waiting`
  - `PreToolUse` → `working` (doubles as heartbeat)
  - `SubagentStop` → ignored
  - `SessionEnd` → clean session removal
- `uninstall` removes **only** Tabaway's entries, preserving foreign hooks.
- **Test-first with fixtures:** `cargo test -p tabaway-cli` covers merge into empty config, config with foreign hooks, idempotent re-install, partial/corrupt config, and full round-trip (install then uninstall == original).
- **DoD:** all merge/unmerge fixtures pass; manual end-to-end `/game` works in a real Claude Code session.

#### M7 — Notification policy seam
- `NotificationPolicy` trait/enum decoupling **detection** (session→`waiting`) from **reaction**.
- Initial reactions: window **focused** → auto-pause game **or** in-app banner (configurable, **default banner**); **unfocused** → in-app banner.
- Structured so OS notification / sound / tray are **drop-in** later (each is just another reaction implementation).
- **DoD:** toggling `notify.whileFocused` changes behavior live; banner renders; auto-pause path drives the game `pause` message.

#### M8 — Desktop UI shell
- React shell: tray icon + menu, window show/focus, app lifecycle.
- **Session status view** (multi-session aware): list/count of sessions and which are `waiting`.
- **Tray dot** + **banner** components reflecting the aggregate alert; the indicator persists until the agent returns to `working`.
- Catalog view (single demo entry in Phase 1) + game host mount point.
- **DoD:** status updates live from Tauri events; tray reflects `waiting`; banner is non-focus-stealing (keystrokes still reach the game).

#### M9 — Game host + postMessage SDK v0
- **Sandboxed iframe** with **no Tauri `invoke`** (downloaded code is untrusted — Axis 2).
- **Versioned postMessage SDK:** host→game `init` (carries persisted high score) / `pause`; game→host `ready` / `score` / `resumed` / `exited`.
- **Resume-on-first-keypress** shim (emits `resumed`); game-over is internal to the game (no `gameover`/`reset`); `exited` tears down the iframe → back to catalog.
- **One game mounted at a time** (teardown bounds peak RAM).
- High-score handling: host updates per-game high score on `score`, persists locally, feeds it back via next `init`. **Never sent off-device.**
- **DoD:** host can `init`/`pause` the demo game; `score` updates the stored high score; `exited` returns to catalog with the iframe destroyed.

#### M10 — Local catalog + fetch/verify/cache pipeline (real path, local source)
- Minimal `catalog.json` with **one** entry, served from a **local static dev server** (or `file://`), exercising the production fetch path.
- **sha256 integrity check** on download (Axis 1 — signing deferred to Phase 2 CDN).
- On-disk cache under the `platform` cache dir; LRU scaffolding present (eviction policy specifics deferred — see Open Questions).
- `memory_budget_mb` honored as a soft runtime guardrail + shown in UI.
- **DoD:** app fetches the catalog, downloads + hash-verifies the demo bundle, caches it, and runs it sandboxed — with zero games bundled in the binary.

#### M11 — The demo game (one game, proves the SDK)
- One self-contained web bundle (recommend **snake-like**: trivial mechanics, pure-keyboard, exercises movement + scoring + resume-on-keypress cleanly).
- Implements the SDK contract: `ready`, `score`, responds to `pause`, resumes on keypress, `exited` via an in-game exit.
- Declares `input_type: keyboard` and a `memory_budget_mb`.
- Arcade early-90s pixel aesthetic (sets the visual bar for Phase 2).
- **IP rule applies even here:** original name + original art.
- **DoD:** the game is fun enough to validate the loop, passes the full pause/resume/score/exit cycle, and stays under its memory budget.

#### M12 — Persisted settings
- `~/.tabaway/config.json` via tauri-store: `lastGame` (resume-last on launch), `notify.whileFocused`, `highScores[gameId]`.
- **DoD:** settings survive restart; `lastGame` re-opens the cached demo game standalone.

#### M13 — Packaging (macOS, unsigned dev)
- Tauri bundler → `.app`/`.dmg`; **unsigned** (right-click → Open documented in README).
- Homebrew **cask source** authored in `installers/homebrew/` (the separate `gilad-solter/homebrew-tabaway` tap repo is created at release, not now).
- **DoD:** a teammate installs the unsigned build and completes the full `/game` flow.

### Phase 1 milestone sequencing

```
M1 ─► M2 ─┬─► M3 ─► M4 ─┐
          ├─► M5 ───────┼─► M6 (gated by hook-schema verification)
          │             └─► M7
          └─► M8 ─► M9 ─► M10 ─► M11 ─► M12 ─► M13
```

Critical path: **M6 (Claude integration)** and **M9–M11 (sandbox + game)** are the two
risk centers. Start the **hook-schema verification** and the **settings-merge fixtures**
on day one — they gate the riskiest code.

### Phase 1 testing strategy
- `tabaway-core`: type round-trips, `platform` path resolution, lockfile read/write.
- `tabaway-cli`: **settings.json merge/unmerge fixtures** (the priority), stdin JSON parsing, lockfile discovery.
- Server: loopback endpoint tests, `Origin`/`Host` rejection, port-fallback.
- Registry: status transitions + stale reaping with an injected clock.
- Frontend: SDK message contract (host↔game) unit tests; sandbox denies `invoke` (asserted).
- Manual E2E checklist mirroring the 10 acceptance criteria, run on the packaged build.

### Phase 1 risks & mitigations
| Risk | Mitigation |
|---|---|
| Hook schema/events differ from assumptions | **Verify against a live install before M6**; treat as a hard gate. |
| Settings merge corrupts user config | Test-first fixtures incl. foreign hooks + corrupt input; round-trip equality test. |
| Port `7373` taken / multiple instances | Lockfile with actual port+pid; discovery before launch. |
| Sandbox accidentally exposes `invoke` | Explicit deny + an automated assertion in the frontend test suite. |
| CLI cold-start too slow under `PreToolUse` frequency | Lean deps, no heavy init, silent-fast `ping`. |

---

# Phase 2 — Five ship-ready games + the real remote catalog

### Goal

Turn the proven loop into a product: a real signed catalog hosted on
`catalog.tabaway.app`, and **five polished, fun, IP-safe games** covering multiple
input types — enough variety that the launch experience feels like an arcade, not a demo.

> The Phase-1 demo (snake-like) may be **polished into** one of the five, or retired.
> Either way, Phase 2 ships **five production-quality games** total.

### Definition of done (Phase 2 acceptance criteria)
1. `catalog.json` + signed bundles are hosted on `catalog.tabaway.app` over HTTPS (mandatory — `.app` is HSTS-preloaded).
2. The app fetches the **live** catalog at runtime; **rotation needs no app update and no user action** (edit the active list, redeploy).
3. Every bundle is **sha256-verified and signature-verified** before it runs (both security axes fully live).
4. The `memory_budget_mb` **publish-time admission gate** rejects bundles over `MAX_GAME_MEMORY_MB`.
5. Five games ship, each: fun, polished, arcade-90s pixel aesthetic, **original name + original art (IP rule)**, declared `input_type`, within memory budget, full SDK lifecycle (`ready`/`score`/`pause`/`resumed`/`exited`), internal game-over, local high scores.
6. The catalog **launches with these as part of the 10**, with the **1/week rotation toward 50+** mechanism in place and documented.
7. Each game passes the QA matrix (pause/resume under real agent `waiting`, scoring, teardown/memory, input labeling).

### Workstreams

#### G1 — Finalize SDK v1 (lock the contract)
- Promote the Phase-1 SDK v0 to **v1**: finalize message **payloads** and **version-compat rules** (the message *set* is already settled).
- Publish the SDK as a small versioned package/spec that game authors target.
- **DoD:** a written SDK v1 spec + a conformance harness a game can be tested against.

#### G2 — Real catalog & CDN pipeline
- `catalog.json` schema finalized (`GameEntry` per `tabaway-core`); hosting + deploy flow for `catalog.tabaway.app`.
- **Bundle signing** + signature verification in the app (Axis 1 complete).
- **Publish tooling:** a script/CI that hashes, signs, runs the **memory-budget admission gate**, and updates the active list.
- App-side: LRU **cache eviction policy** finalized (resolve the Open Question), catalog-fetch resilience (offline → play cached; fresh install needs network — accepted tradeoff, surfaced in UI).
- **DoD:** publishing a game = run the tool + redeploy; the app picks it up live; tampered/over-budget bundles are rejected.

#### G3 — Asset & game-production pipeline
- **Rosebud.ai (paid tier)** project set up for consistent generation from one shared context/aesthetic.
- A repeatable **wrap step**: every generated game is packaged into the bundle format (SDK integration, `memory_budget_mb`, declared `input_type`, original name/art check).
- Shared arcade-90s pixel style guide so all five read as one family. (Light/dark theming stays deferred.)
- **DoD:** a documented "concept → generated assets → wrapped, budgeted, SDK-conformant bundle" pipeline.

#### G4 — Build the five games

Proposed slate — chosen to **cover every input type** and varied mechanics, validating
the SDK and the UI's input labeling. **Names are placeholders;** finalize IP-safe names
during production. **IP firm rule: clone mechanics only — original names, art, levels.**

| # | Mechanic (clone *mechanics only*) | Placeholder name | Input type | Why it's in the slate |
|---|---|---|---|---|
| 1 | Snake-like | *Coil* | keyboard | Graduates the demo; baseline movement+score. |
| 2 | Breakout/Arkanoid-like | *Brickfall* | both | Validates the **`both`** input path (paddle by key or mouse). |
| 3 | Space-Invaders-like | *Voidwave* | keyboard | Shooter; richer state, tests memory budget headroom. |
| 4 | One-button runner (dino-run / bouncing-line) | *Skipline* | keyboard | Single-key — stresses resume-on-keypress; lowest IP risk. |
| 5 | Minesweeper-like | *Sweep* | mouse | Validates the **`mouse`** path + UI input labeling; puzzle pacing. |

Per game (checklist applied to all five):
- Design doc: core loop, difficulty curve, scoring, fail state, exit/menu.
- Implement to **SDK v1**: `ready`, `score`, handle `pause`, resume-on-keypress → `resumed`, internal game-over, `exited`.
- Declare `input_type` + `memory_budget_mb`; pass the admission gate.
- Local high-score integration via `init`/`score`.
- Arcade-90s pixel art via the G3 pipeline; original name + art.
- **DoD per game:** fun in playtest, passes the QA matrix, under budget.

#### G5 — QA matrix (run per game)
- **Lifecycle:** `ready` fires; `score` updates host high score; `exited` tears down iframe (memory returns to baseline).
- **Pause/resume under real conditions:** drive an actual agent `waiting` → game freezes; first keypress resumes; the "needs you" indicator persists until `working`.
- **Memory:** stays under declared budget through a full session (the one-mounted-at-a-time invariant holds).
- **Input:** declared `input_type` matches reality; UI labels correctly; keyboard-preferred games are fully playable without a mouse.
- **Sandbox:** no `invoke` reachable; only postMessage crosses the boundary.
- **DoD:** a filled QA matrix per game before it enters the catalog.

#### G6 — Catalog launch & rotation
- Seed the live catalog with the launch set (these five among the **10**).
- Stand up the **1/week** rotation toward a **50+** pool; document the operational runbook (edit active list → redeploy).
- **DoD:** rotation demonstrated end-to-end (add a game live, confirm clients pick it up without an app update).

### Phase 2 milestone sequencing

```
G1 ─► G2 ─► G3 ─┬─► G4 (×5, parallelizable) ─► G5 (per game) ─► G6
                └─► (G4 games depend on G1 SDK + G3 pipeline; publish via G2)
```

### Phase 2 risks & mitigations
| Risk | Mitigation |
|---|---|
| "Fun" is subjective / games feel like filler | Game-design quality is a first-class requirement; gate each on playtest, not just "it runs". |
| IP exposure from clones | **Firm rule** enforced at the wrap step: original names/art/levels; review before publish. |
| Bundle bloat blows memory budget | Publish-time admission gate + per-game QA memory check. |
| Signing/CDN trust story unclear to OSS users | Document **both axes** prominently; "signing ≠ safety" called out in README/security doc. |
| Fresh install unplayable offline | Accepted tradeoff; surface a clear "needs network for first game" state in the UI. |

---

## Cross-cutting concerns (both phases)

- **Security (document prominently — central to OSS trust):**
  - *Axis 1 — delivery integrity/provenance:* hashed (Phase 1) + signed (Phase 2) catalog & bundles.
  - *Axis 2 — runtime containment:* every game sandboxed, `invoke` denied, postMessage-only.
  - **"Signing ≠ safety"** — a signed-but-buggy/poisoned bundle in the trusted webview would be full compromise; the sandbox is what prevents it. Both axes are kept and documented.
- **Cross-platform:** macOS-first, but **all OS path logic lives in `tabaway-core::platform`** — nothing else computes paths. Windows/Linux builds are Phase 2-era of the broader roadmap (CLAUDE.md Phase 2 rollout), enabled by keeping the rest platform-agnostic.
- **Hard constraints honored throughout:** no LLM API calls; no backend service (only the local axum server + a static CDN); no in-app telemetry in Phase 1 (passive CDN/GitHub/Homebrew signals only); non-destructive install; keyboard-preferred + arcade-90s identity; sandbox + sign; single source of truth for OS paths.
- **CI/CD:** Rust (`fmt`/`clippy`/`test`) + TS (`tsc`/build) on every PR; release workflow builds the Tauri bundle and (Phase 2) runs the catalog publish/sign tooling.

## Open-question resolution map

These are tracked in `CLAUDE.md`; here is *where each gets answered*:

| Open question | Resolved in |
|---|---|
| Verify hook stdin schema + `Notification`/`SessionEnd` availability | **M6 gate** (before any hook code) |
| Exact `/game` launch-vs-focus via lockfile | **M5** |
| Multi-session `waiting` banner behavior (list/count/recent) | **M7/M8** |
| postMessage SDK payloads + version-compat rules | SDK v0 in **M9**, locked as v1 in **G1** |
| Cache eviction policy specifics | scaffolded **M10**, finalized **G2** |
| Final launch-10 list + IP-safe names | **G4/G6** (this plan proposes a 5-game slate) |
| Telemetry (deferred) | out of scope both phases; revisit later |
