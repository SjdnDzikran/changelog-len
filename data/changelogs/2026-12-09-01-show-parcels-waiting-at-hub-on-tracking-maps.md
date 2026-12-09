---
date: "2026-12-09"
title: "Show parcels waiting at a hub on the tracking maps"
repo: erp-len-api
product:
  - backend
additions: 1170
deletions: 30
---

Tracking maps now know exactly where each hub is, and parcels that have arrived at their destination hub are drawn at the hub itself instead of at the vehicle's last reported position on the road.

- **Hub locations:** Every hub now has a map point, and all 36 hubs were pre-filled with their city-centre coordinates as a starting estimate. Admins can pick the exact warehouse location in Master > Hub to replace the estimate.
- **Parcels drawn at the hub:** A parcel that has arrived at its hub appears on the tracking map at the hub's point, and the remaining route runs from the hub to the recipient as not yet started, so it no longer looks like the delivery vehicle is still carrying it.
- **Honest estimates:** While a hub only has a city-centre estimate, the map presents it as an approximate area. A GPS point recorded by staff when the parcel was booked in takes its place when it falls within the hub's city.
- **Clearer counts:** Manifest tracking now shows how many parcels are waiting at each hub, delivery runs mark parcels taken to a hub as waiting there rather than still pending, and live monitoring reports when a parcel is at its hub while its manifest is still on the road.
