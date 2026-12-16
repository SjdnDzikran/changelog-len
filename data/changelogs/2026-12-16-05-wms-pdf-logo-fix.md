---
date: "2026-12-16"
title: "PDF delivery notes now print reliably in production"
repo: api-wms
product:
  - backend
additions: 15
deletions: 15
---

Fixed a failure that blocked printing and downloading Goods Delivery Notes and other transaction PDFs after the move to the hardened production server.

- **Downloads no longer fail:** The company logo file is now opened in a way that works on the read-only production filesystem, so delivery notes and related PDF reports generate correctly again
