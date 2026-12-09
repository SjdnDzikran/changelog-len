---
date: "2026-12-09"
title: "Give parcels waiting at a hub their own look on the monitoring maps"
repo: erp-len-ui
product:
  - web
additions: 1561
deletions: 80
---

The monitoring maps now give parcels that have reached their hub a distinct visual treatment, so staff can tell at a glance that a parcel is parked at a hub rather than still travelling.

- **AWB tracking map:** The parcel appears as a navy warehouse marker at the hub with a "Di hub, menunggu diantar" tag. The leg to the recipient is drawn as a dashed line that has not started, and the progress bar is replaced by three steps: origin, now at hub, recipient.
- **Manifest map:** Each hub on the route shows how many parcels are waiting there, and clicking its marker lists the waiting parcel numbers.
- **Delivery run map:** Parcels taken to a hub are drawn as navy squares instead of the usual round dots, and the completion summary counts them separately from delivered and failed parcels.
- **Hub setup:** Master > Hub gains a map location field, and the hub list shows each hub's location status, so admins can replace the seeded city-centre estimates with exact warehouse points.
- **Polished map labels:** Labels now shift beside their marker when there is no room above it, so they are no longer cut off at the edge of a fitted map view.
