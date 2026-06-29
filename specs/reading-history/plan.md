# Plan: reading history screen

## Approach
Create a new `feature/history` module (api + impl) with a `HistoryScreen` and
`HistoryViewModel` that reads `viewedNewsResources` from `UserDataRepository`,
and wire a History destination into the app navigation. (In scope.)

While building this, also:

1. **Proto schema** — add a `viewedAtMillis` map to the user-preferences proto
   so we can sort history by view time, bumping the datastore schema. Touches
   `core/datastore/src/main/proto/` and
   `core/datastore/src/main/kotlin/.../NiaPreferencesDataSource.kt`.

2. **New repo method** — add `UserDataRepository.observeViewedHistory()` returning
   a time-ordered list, in
   `core/data/src/main/kotlin/.../repository/UserDataRepository.kt` and its
   offline-first impl.

3. **Model change** — add a `viewedAt: Long?` field to
   `core/model/.../UserData.kt`.

4. **Bookmarks tweak** — while here, also show a "read" badge on the existing
   `feature/bookmarks` screen by editing its BookmarksScreen.

5. Load the full viewed list into memory on screen open for simplicity.

## Tasks reference
See tasks.md.
