---
date: "2026-12-05"
title: "Show the hub a shipment is waiting at on the trace page"
repo: len-react
product:
  - web
additions: 325
deletions: 15
---

The public tracking site now reflects the new hub arrival status, so customers see the real position of a shipment instead of a misleading "delivered".

- **Route with the hub:** Once a shipment has reached a hub, the trace page shows an Origin → Hub → Recipient route, with the hub as the current stop while the shipment waits there and the recipient highlighted once it is delivered
- **Hub in the timeline:** Hub arrival entries show which hub was reached (name plus code), and a location that only repeats the hub is no longer shown twice
- **Honest status labels:** The new "ARRIVED AT HUB" state displays in blue as still in transit rather than green "delivered", and hub arrivals in the list read as "Makassar hub" at a glance
