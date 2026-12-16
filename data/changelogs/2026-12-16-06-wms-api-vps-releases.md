---
date: "2026-12-16"
title: "WMS API now runs on its own address with automatic releases"
repo: api-wms
product:
  - backend
additions: 372
deletions: 40
---

The WMS API moved to its own dedicated address on the production server, and releases to that server are now fully automated with built-in safety checks.

- **Dedicated API address:** The web client now talks to the API at its own dedicated address (wms-api.lenlogistics.co.id) instead of a path under the main WMS site, simplifying routing and future maintenance
- **One-click releases:** Every merge to master now builds, verifies, and deploys the API to the production server automatically, with manual triggering also available
- **Automatic rollback:** If the new release fails public verification after going live (wrong version, missing assets), the previous working release is restored on its own, with backups kept for every release
- **Safety checks before cutover:** Each release verifies available memory, disk, and server load before deploying, and locks out simultaneous deployments
- **Cleaner web address:** The old API path under the main WMS website was removed now that cached clients have moved on
