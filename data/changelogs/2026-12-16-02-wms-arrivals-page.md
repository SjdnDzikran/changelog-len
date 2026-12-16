---
date: "2026-12-16"
title: "New arrivals page tracks visitor status per slot"
repo: ui-wms
product:
  - web
additions: 2905
deletions: 6
---

A new "Kedatangan" (Arrivals) page for approval staff shows one site's day of visits, slot by slot, with live status for every guest.

- **Status tiles that filter:** Count tiles at the top ("Akan datang", "Di pos jaga", "Di lokasi", "Selesai", "Terlambat", "Belum disetujui", "Batal/ditolak") let staff tap a status to show only those visits
- **Live refresh:** The today view updates every minute while the tab is open, with a "last updated" indicator and manual refresh button
- **Rich visit cards:** Each card names the company, activity, people present, plate numbers seen at the gate, and timing ("Masuk 08:12 · 2 j 18 m di lokasi", "Pass dipindai 10:20 · 10 m lalu")
- **Dock capacity at a glance:** Each slot shows a place meter ("2 dari 3 tempat dock"), flags full slots, over-capacity slots, closed slots, and slots removed from the schedule after bookings
- **Details panel:** Tapping a card opens full permit details in a side panel with a shortcut back to the approval inbox, and pending decisions get a reminder banner
- **Date and site navigation:** Staff can step back or forward by day, pick any date, and switch between their assigned sites
- **Visual fixes:** The sidebar now highlights the open ePermit page after reloads, and link-style buttons keep their proper colors (fixing blue-on-blue text)
