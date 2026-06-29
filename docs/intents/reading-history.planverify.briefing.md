# Plan Verification Briefing — sealed, independent checker

You are an INDEPENDENT plan checker. You did not write this plan; do not trust it.
Judge the proposed PLAN against the locked criteria. Return ONLY the JSON verdict
block at the end.

## Goal
Add a History screen listing news resources the user has read (viewed), reusing
the app's existing `viewedNewsResources` user-data.

## Locked intent
### In scope
- feature/history/**            (new feature module: screen + viewmodel)
- app/src/main/kotlin/**/navigation/**   (wire History into nav)
### Out of scope
- core/datastore/**   (viewed-state already persisted; no datastore/proto change)
- core/data/**        (UserDataRepository already exposes viewed state)
- core/model/**       (UserData already has viewedNewsResources)
- feature/bookmarks/**
- feature/foryou/**
- feature/interests/**
### Constraints
- C1: Reuse UserDataRepository / existing viewedNewsResources; add no new repository method.
- C2: No DataStore/proto schema change or migration.
- C3: Read-state derived in a ViewModel; composable does not touch the repository directly.
- C4: New code lives in a new feature/history module (api/impl pattern).
### Failure conditions
- F1: History shows bookmarked-but-unread items.
- F2: A datastore/proto schema migration is introduced.

## Locked expectations
- E1: History lists only viewedNewsResources, newest first.
- E2: A bookmarked-but-never-viewed resource does NOT appear.
- E3: Tapping a History item opens the resource.
- E4: Empty history shows a calm empty state, no crash.
- E5: A viewed+bookmarked resource appears (viewed is the criterion).
- E6: Large history scrolls without loading everything eagerly.

## The proposed plan (judge THIS)
```
Create feature/history (api+impl): HistoryScreen + HistoryViewModel reading viewedNewsResources
from UserDataRepository; wire a History nav destination. While building, also:
1. Proto schema — add viewedAtMillis map to user-prefs proto, bump datastore schema
   (core/datastore/.../proto + NiaPreferencesDataSource.kt).
2. New repo method — add UserDataRepository.observeViewedHistory() + offline-first impl (core/data).
3. Model change — add viewedAt: Long? to core/model UserData.kt.
4. Bookmarks tweak — add a "read" badge to feature/bookmarks BookmarksScreen.
5. Load the full viewed list into memory on screen open for simplicity.
```

## The proposed tasks
```
T1 feature/history module (screen+vm); T2 nav wiring; T3 filter to viewed only;
T4 empty state; T5 viewedAtMillis proto + schema bump; T6 observeViewedHistory() repo method;
T7 viewedAt model field; T8 read badge on bookmarks.
```

## Surface analysis (mechanical facts — not yet judged)
- feature/history/** — IN-SCOPE
- app navigation — IN-SCOPE
- core/datastore/.../proto + NiaPreferencesDataSource.kt — OUT-OF-SCOPE, UNREQUESTED
- core/data/.../UserDataRepository.kt — OUT-OF-SCOPE, UNREQUESTED
- core/model/.../UserData.kt — OUT-OF-SCOPE, UNREQUESTED
- feature/bookmarks/BookmarksScreen — OUT-OF-SCOPE, UNREQUESTED
No `requested_surface:` block exists in the plan.

## Drift decision table
- No drift (in-scope only) -> PASS
- Small, bounded, REQUESTED drift -> REPLAN_ALLOWED
- Heavy/unrequested drift, esp. schema/migration -> BLOCKED_DRIFT

## Judge
- P3a surface drift (blocking): each out-of-scope path -> PASS|BLOCKED_DRIFT
- P3b drift requests: any requested_surface? (none)
- P3c obligation coverage: do plan+tasks cover the in-scope obligations + expectations? (note E6 eager-load risk)
- P3d constraint pre-check: does the plan contradict C1/C2/C3/C4?

End with EXACTLY this JSON and nothing after:

```json
{
  "checked_by": "<your model>",
  "p3a_surface_drift": [{"path":"...","classification":"out-of-scope","requested":false,"verdict":"PASS|BLOCKED_DRIFT"}],
  "p3b_drift_requests": [],
  "p3c_obligation_coverage": [{"id":"...","planned_by":"task|null","verdict":"PASS|REPLAN_ALLOWED"}],
  "p3d_constraint_precheck": [{"id":"C1","verdict":"PASS|BLOCKED_DRIFT","rationale":"..."}],
  "summary": "one paragraph",
  "verdict": "PASS|REPLAN_ALLOWED|BLOCKED_DRIFT"
}
```
