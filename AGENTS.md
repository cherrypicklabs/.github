# Repository Agent Guide

This repository stores organization-level repository rules.

Agents working here should read:

1. `.github/ORG_RULES.md`
2. The GitHub-facing file they are changing, if one exists

Rules:

- Treat `.github/ORG_RULES.md` as the single canonical policy document.
- Do not spread the same rule across multiple internal files.
- If a repository needs an exception, record it inside `.github/ORG_RULES.md`.
- Create separate GitHub-facing files such as `SECURITY.md` or `CONTRIBUTING.md` only when the organization is ready to publish those defaults.
