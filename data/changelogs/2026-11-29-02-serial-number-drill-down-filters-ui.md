---
date: "2026-11-29"
title: "Step-by-step drill-down filter bar on the Serial numbers page"
repo: ui-wms
product:
  - web
additions: 555
deletions: 50
---

The Serial numbers page gains the cascading Telusuri filter bar, letting staff zero in on exact stock with far fewer clicks.

- **Cascading filters:** a new bar offers Material, then Plant, SLOC, and Bin as linked steps, plus Vendor and UoM; each choice shows the number of serial numbers it matches and automatically narrows the other filter options
- **Loads only what is needed:** each filter's options are fetched only when that filter is opened, one request at a time, so loading the page carries no extra cost and large serial lists stay responsive
- **Removable selection chips:** picked values appear as chips under the bar that can be removed individually or cleared all at once
- **Search fix:** searches containing special characters like `&`, `#`, or `+` now return correct results instead of misleading matches
