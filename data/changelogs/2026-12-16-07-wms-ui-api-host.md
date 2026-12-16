---
date: "2026-12-16"
title: "Web app switched to the new API address"
repo: ui-wms
product:
  - web
additions: 15
deletions: 17
---

The production web client now points at the WMS API's dedicated address instead of the old shared path.

- **Direct API connection:** All API requests, file downloads, and live updates use the dedicated API address, keeping the main website address purely for the app itself
