---
date: "2026-11-29"
title: "Filter the serial number list by warehouse drill-down levels"
repo: api-wms
product:
  - backend
additions: 811
deletions: 86
---

The Serial Number report now supports the same step-by-step filtering as the Data WMS page, on the API side.

- **Six filter levels:** serial numbers can be narrowed by Material, Plant, SLOC, Bin, Vendor, and Unit of Measure, with multiple values selectable at each level, mirroring the Data WMS experience
- **Option counts per level:** a new facet service returns each filter's choices together with how many serial numbers each would show, so users can see the impact of a filter before picking it
- **Keeps pace on large warehouses:** option counts are calculated per stock line instead of per individual serial, so opening a filter stays quick even when a warehouse holds tens of thousands of serial numbers
- **Search-aware filters:** the filter options automatically follow the active serial status, search term, and other chosen filters, so the counts always match what the list will actually display
