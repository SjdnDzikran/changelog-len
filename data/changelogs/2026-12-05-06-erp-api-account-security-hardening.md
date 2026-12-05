---
date: "2026-12-05"
title: "Stop self-registration and profile edits from granting access"
repo: erp-len-api
product:
  - backend
additions: 490
deletions: 26
---

Two security holes in account handling are closed: anyone could previously create themselves an account with admin-level access, and a user editing their own profile could silently grant themselves broader data access.

- **Self-registration locked down:** Creating an account without logging in is now off by default; when enabled, it only ever creates a Basic account, no matter what the request asks for
- **Profile edits can't grant access:** Editing your own name, phone and photo no longer changes what you can see; global admin flags and branch, courier, driver or customer access can only be set by an admin editing the user
- **Stronger login key enforced:** The API now requires a private, sufficiently long login-token signing key in production and refuses to start with the development default, with the key supplied securely during deployment
- **Cleaner expired sessions:** Sessions that become invalid after a key change now send users back to the login page with a clear "please log in again" message instead of a server error
