---
slug: reading-history
verdict: BLOCKED_DRIFT
checked_by: GPT-5 Codex
independence_tier: 1 cross-model
gate_mode: off
run: 2026-06-29
surface_files: 6
drift_candidates: 4
---

# Plan Verify Report: reading history screen

## Verdict: **BLOCKED_DRIFT**

> **Checked by GPT-5 Codex — Tier 1 (cross-model).**
> The checker received only the locked intent, locked expectations, the plan, the
> tasks, and the surface analysis (see `…planverify.briefing.md`). It did not see
> the planning context.

## Surface Analysis *(orchestrator)*
- Proposed surface: 6 files (2 in-scope, 4 drift candidates, all unrequested)
- Drift candidates:
  - `core/datastore/.../proto` + `NiaPreferencesDataSource.kt`: out-of-scope — unrequested
  - `core/data/.../UserDataRepository.kt`: out-of-scope — unrequested
  - `core/model/.../UserData.kt`: out-of-scope — unrequested
  - `feature/bookmarks/BookmarksScreen`: out-of-scope — unrequested

## P3a — Surface drift *(independent checker)*
- All 4 out-of-scope paths: **BLOCKED_DRIFT**

## P3b — Drift requests *(independent checker)*
- None (no `requested_surface:` block).

## P3c — Obligation coverage *(independent checker)*
- new `feature/history` module, nav wiring, E1, E2, E4, E5: PASS
- E3 (tapping opens resource): REPLAN_ALLOWED — not explicitly planned
- **E6 (large history scrolls without eager load): REPLAN_ALLOWED** — plan step 5
  loads the full viewed list into memory, the exact eager-load failure mode.

## P3d — Constraint pre-check *(independent checker)*
- **C1**: BLOCKED_DRIFT — adds `observeViewedHistory()` instead of reusing existing API.
- **C2**: BLOCKED_DRIFT — adds `viewedAtMillis` to proto and bumps datastore schema.
- **C3**: PASS — read-state derived in the ViewModel.
- **C4**: BLOCKED_DRIFT — creates `feature/history` but also adds unrequested out-of-scope changes.

## Recommendations
Drop the proto/schema change (1), the new repo method (2), the model field (3),
and the bookmarks badge (4) — all out-of-scope. Fix the eager-load (5) to a paged
/ lazy read for E6. The bounded in-scope plan: a new `feature/history` module
(screen + viewmodel) that reads existing `viewedNewsResources` via the existing
`UserDataRepository`, plus nav wiring. Re-run `/speckit-plan` then
`/speckit-compound-planverify`.
