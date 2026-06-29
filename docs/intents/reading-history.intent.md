---
slug: reading-history
---

# Intent: reading history screen

## Goal
Add a "History" screen that lists news resources the user has actually read
(viewed), distinct from bookmarked/saved ones — reusing the existing
`viewedNewsResources` user-data the app already tracks.

## In scope
- feature/history/**                                   (new feature module: screen + viewmodel)
- app/src/main/kotlin/**/navigation/**                 (wire the History destination into nav)

## Out of scope
- core/datastore/**          (viewed-state already persisted; no datastore/proto change)
- core/data/**               (UserDataRepository already exposes viewed state)
- core/model/**              (UserData already has viewedNewsResources; no model change)
- feature/bookmarks/**       (do not modify the existing saved screen)
- feature/foryou/**
- feature/interests/**

## Constraints
- C1: Reuse `UserDataRepository` / existing `viewedNewsResources`; add no new repository method.
- C2: No DataStore/proto schema change or migration.
- C3: Read-state is derived in a ViewModel; the composable does not touch the repository directly.
- C4: New code lives in a new `feature/history` module, following the existing api/impl module pattern.

## Failure conditions
- F1: History shows bookmarked-but-unread items (confuses "saved" with "read").
- F2: A datastore/proto schema migration is introduced.
