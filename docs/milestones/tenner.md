# Tenner

> GitHub milestone: https://github.com/gilad-solter/tabaway/milestone/2
> Maps to: **Phase 2** in `IMPLEMENTATION_PLAN.md`
> Target date: TBD

## Goal

Turn the proven loop (POC) into a product worth launching: a real **signed** catalog
hosted on `catalog.tabaway.app`, and **five polished, fun, IP-safe games** covering
multiple input types — enough variety that the launch experience feels like an arcade,
not a demo. These five ship as part of the **10**-game launch catalog (hence
"Tenner"), with the 1/week rotation toward a 50+ pool in place. The POC demo game may
be polished into one of the five or retired; either way Tenner ships five
production-quality games.

## Product requirements

Phase 2 acceptance criteria (from the plan — this is the Definition of Done):

1. `catalog.json` + signed bundles hosted on `catalog.tabaway.app` over HTTPS (mandatory — `.app` is HSTS-preloaded).
2. The app fetches the **live** catalog at runtime; **rotation needs no app update and no user action** (edit the active list, redeploy).
3. Every bundle is **sha256-verified and signature-verified** before it runs (both security axes fully live).
4. The `memory_budget_mb` **publish-time admission gate** rejects bundles over `MAX_GAME_MEMORY_MB` (~256).
5. Five games ship, each: fun, polished, arcade-90s pixel aesthetic, **original name + original art (IP rule)**, declared `input_type`, within memory budget, full SDK lifecycle (`ready`/`score`/`pause`/`resumed`/`exited`), internal game-over, local high scores.
6. The catalog **launches with these as part of the 10**, with the **1/week rotation toward 50+** mechanism in place and documented.
7. Each game passes the QA matrix (pause/resume under real agent `waiting`, scoring, teardown/memory, input labeling, sandbox).

## Mock designs

None yet. Shared arcade-90s pixel style guide to be produced in G3 so all five games
read as one family. (Light/dark theming stays deferred.)

## Technical design

Authoritative source: **`IMPLEMENTATION_PLAN.md` → Phase 2** (workstreams G1–G6,
sequencing, risks). Constraints & security story: `CLAUDE.md`. Summary:

- **G1** Finalize **SDK v1** — lock message payloads + version-compat rules (the message set is settled); publish a versioned spec + a conformance harness games target.
- **G2** Real catalog & CDN pipeline — finalize `catalog.json` schema + `catalog.tabaway.app` hosting/deploy; **bundle signing** + verification (Axis 1 complete); publish tooling that hashes, signs, runs the **memory-budget admission gate**, updates the active list; app-side LRU **cache eviction** finalized + offline resilience (play cached; fresh install needs network — accepted, surfaced in UI).
- **G3** Asset & game-production pipeline — **Rosebud.ai (paid tier)** for consistent generation; a repeatable **wrap step** (SDK integration, `memory_budget_mb`, declared `input_type`, original name/art check); shared style guide.
- **G4** Build the **five games**. Proposed slate (names are placeholders; finalize IP-safe names in production; clone **mechanics only**):

  | # | Mechanic (mechanics only) | Placeholder | Input | Why in the slate |
  |---|---|---|---|---|
  | 1 | Snake-like | *Coil* | keyboard | Graduates the demo; baseline movement+score. |
  | 2 | Breakout/Arkanoid-like | *Brickfall* | both | Validates the `both` input path. |
  | 3 | Space-Invaders-like | *Voidwave* | keyboard | Shooter; richer state, memory headroom. |
  | 4 | One-button runner (dino/bouncing-line) | *Skipline* | keyboard | Single-key; stresses resume-on-keypress; lowest IP risk. |
  | 5 | Minesweeper-like | *Sweep* | mouse | Validates the `mouse` path + UI input labeling. |

- **G5** QA matrix per game — lifecycle, pause/resume under real agent `waiting`, memory under budget, input-type correctness, sandbox (`invoke` unreachable).
- **G6** Catalog launch & rotation — seed the live catalog with the launch set (these five among the 10); stand up the **1/week** rotation toward **50+** with an operational runbook.

## Out of scope

Telemetry (deferred — Phase 1/2 are telemetry-free; passive signals only), light/dark
multi-theming (deferred until users ask), multiplayer (battleship etc. are
single-player vs CPU), and the broader OS rollout work (Cursor/Codex sources +
Windows/Linux builds are the CLAUDE.md "Phase 2 rollout", tracked separately from this
games-and-catalog milestone).
