---
slug: reading-history
---

# Expectations: reading history screen

## Positive
- E1: Opening History lists only resources in `viewedNewsResources`, newest first.
- E2: A bookmarked-but-never-viewed resource does NOT appear in History.
- E3: Tapping a History item opens the resource (same behavior as other feeds).

## Edge
- E4: Empty history (no viewed resources) shows a calm empty state, no crash.
- E5: A resource that is both viewed and bookmarked appears in History (viewed is the criterion, not bookmark).
- E6: Large history (hundreds of viewed items) scrolls without loading everything eagerly.
