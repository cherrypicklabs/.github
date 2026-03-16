# Org Repository Rules

This document is the single source of truth for organization-level repository rules.

## What belongs here

- contribution and review rules
- branch and release rules
- issue and PR intake rules
- automation boundaries
- exception handling

## Suggested sections to fill in next

### 1. Review and ownership

Define:

- who approves changes
- when CODEOWNERS is required
- which paths need stricter review

### 2. Branch and merge policy

Define:

- default branch name
- protected branch rules
- allowed merge methods
- release branch strategy

### 3. Issue and PR workflow

Define:

- required labels
- issue intake rules
- PR checklist expectations
- stale or duplicate handling

### 4. Automation and Actions

Define:

- what bots are allowed to do
- workflow approval boundaries
- secret handling rules

### 5. Exceptions

Record repository-specific exceptions in this format:

| Repository | Rule | Reason | Approved by | Review date |
| --- | --- | --- | --- | --- |
| example-repo | squash-only merge rule waived | legacy release tooling | platform team | 2026-06-30 |

## Operating rule

When a rule becomes stable and needs to be exposed to contributors through GitHub, copy the relevant part into a dedicated file such as `SECURITY.md` or `CONTRIBUTING.md`.
