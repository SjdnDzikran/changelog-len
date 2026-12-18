---
date: "2026-12-18"
title: "Manifest arrival notes are no longer overwritten"
repo: erp-len-api
product:
  - backend
additions: 37
deletions: 7
---

Recording that a manifest arrived no longer erases the notes staff typed into it.

- **What staff typed stays:** Previously, confirming a manifest's arrival replaced the manifest's own notes (Catatan) with an automatic arrival sentence or blank text, so hand-written instructions like handling warnings were silently lost. The typed notes are now kept untouched.
- **The arrival record still exists:** The arrival note remains fully captured in the manifest's status history and in each AWB's history and proof-of-delivery entries, so nothing is actually removed from the record.
