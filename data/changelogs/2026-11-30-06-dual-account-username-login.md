---
date: "2026-11-30"
title: "Dual-account admins can now sign in by username"
repo: len-attendance
product:
  - backend
additions: 70
deletions: 2
---

Admins who hold both an admin and an employee account under one email can now reach both accounts when signing in with their username.

- **Username logins find both accounts:** Previously, signing in by username only found the admin account and missed the linked employee account under the same email; both are now offered, with the same account-choice prompt as an email sign-in
- **Same security as before:** The password must still open whichever account is chosen, so a username login never reaches an account the caller cannot prove access to
