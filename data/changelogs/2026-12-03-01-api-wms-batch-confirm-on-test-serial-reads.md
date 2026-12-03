---
date: "2026-12-03"
title: "Speed up the Confirm on test item list"
repo: api-wms
product:
  - backend
additions: 87
deletions: 17
---

The warehouse item list on the Confirm on test page now loads much faster on large delivery orders.

- **One lookup instead of hundreds:** Serial numbers for the items on screen are now fetched as a grouped batch instead of one request per item, so pages with hundreds of lines open in seconds rather than crawling
- **Smarter counting:** When the whole list fits on the first page, the system skips a redundant recount and just uses the results it already has
- **Paging stays correct:** Serial numbers stay attached to their own items even across batches and pages, verified with a 500-item test case
