---
date: "2026-12-05"
title: "Record the hub a shipment reaches with Sampai di Hub Tujuan"
repo: erp-len-api
product:
  - backend
additions: 1140
deletions: 82
---

The old "Sampai di Port Tujuan" status marked a shipment as delivered while it was actually still sitting at a hub waiting for the final delivery leg. This release replaces it with "Sampai di Hub Tujuan", which asks customer service to confirm exactly which hub the shipment reached.

- **New status, properly tracked:** "Sampai di Hub Tujuan" puts the shipment in a new "ARRIVED AT HUB" state that still counts as in progress on dashboards, live monitoring and manifest tracking, instead of wrongly closing it as delivered
- **Hub confirmed per shipment:** CS picks the hub the shipment actually reached; it defaults to the shipment's own hub, and picking a different one changes only that shipment, never the shared hub master data
- **Excel upload supported:** The POD upload template gains a Kode Hub column with a dropdown of active hubs, and old files that still say "Sampai di Port Tujuan" are automatically saved under the new status
- **Safe corrections:** Editing a hub arrival moves the shipment with it, and deleting one restores the shipment's previous hub and status without undoing anything that happened later
- **Works with the mobile app:** Older app versions that still send the port status are accepted and saved under the new status, so nothing breaks during the transition
