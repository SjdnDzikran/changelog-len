---
date: "2026-12-15"
title: "Route approvals by position and location"
repo: len-attendance
product:
  - backend
additions: 2652
deletions: 130
---

Who approves each kind of employee request is now configurable instead of automatic.

- **Approval routing rules:** for each request type (leave, permit, overtime, work report, visit) admins can name specific approvers for a position, a location, a position at one location, or as the default. The most specific matching rule decides, and an inactive approver or one whose role lost the permission is skipped automatically
- **Personal approval queues:** each approver sees only the requests routed to them, with a filter for their own queue, and approval requests and WhatsApp notifications go only to the resolved approvers instead of every eligible admin
- **Coverage at a glance:** the rules page shows how many active employees each rule decides for and how many employees of each kind have no rule yet
- **Fallback preserved:** employees without any matching rule keep the old behavior, where any admin with the approval permission decides
