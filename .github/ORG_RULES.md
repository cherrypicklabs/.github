# Org Repository Rules

This document is the canonical operating guide for repositories managed under this organization.

It exists to keep work fast, predictable, and understandable for both humans and agents.

## 1. Scope

These rules apply by default to repositories managed by the organization unless a repository-specific exception is documented in this file.

This document is intended for:

- human maintainers
- repository-managing agents
- automation that proposes or applies repository changes

## 2. How To Use This Document

Use this document as the policy layer.

- Write organization rules here first.
- Move a rule into GitHub enforcement only after it is stable and repeatedly useful.
- If a GitHub setting later enforces a rule, this document should still explain the intent and exception model.
- If documentation and GitHub enforcement diverge, treat the GitHub-enforced behavior as the active rule and update this document.

## 3. Working Principles

Use these principles when a case is not fully covered below:

- Prefer simple changes over broad redesign.
- Prefer explicit documentation over tribal knowledge.
- Prefer small, reviewable diffs over large mixed changes.
- Prefer safe defaults for permissions, automation, and release-related changes.
- Do not make incidental changes outside the requested scope unless they are required to complete the task correctly.
- When automation makes a decision, the reason should be easy for a human to understand from the commit or PR.

## 4. Change Classification

Classify work before changing a repository.

### Small changes

Examples:

- typo fixes
- small documentation edits
- comment cleanup
- narrow config updates with obvious impact

Handling:

- can be done directly
- should stay focused to one concern
- should still leave a clear commit message

### Normal changes

Examples:

- adding or updating scripts
- changing CI steps
- updating templates
- refactoring a bounded area

Handling:

- describe intent clearly in the commit or PR
- avoid combining unrelated cleanup
- mention behavior impact when relevant

### Sensitive changes

Examples:

- permissions or access control
- secrets or credential handling
- release or deployment workflows
- branch protection related files
- automation that can write, merge, delete, or publish
- changes that affect many repositories at once

Handling:

- be conservative
- explain the operational impact
- prefer explicit human review before rollout

## 5. Rule Format

When adding a new organization rule, write it in a format that can later be promoted into GitHub enforcement.

Use this structure:

- `Rule`: the actual requirement
- `Why`: why the rule exists
- `Scope`: which repositories or situations it applies to
- `Exceptions`: when deviation is allowed
- `Future enforcement`: `document only`, `candidate for GitHub enforcement`, or `GitHub enforced`

## 6. Organization Rules

### 6.1 Commit Convention

- `Rule`: Use `type(scope): summary` when possible. Scope is optional, so `type: summary` is also valid.
- `Why`: consistent history helps humans and automation understand intent.
- `Scope`: all repositories unless a repository-specific convention is explicitly approved.
- `Exceptions`: imported history, bulk migration, or vendor sync commits may use a different format when needed.
- `Future enforcement`: candidate for GitHub enforcement.

Allowed types:

- `feat`: new behavior or capability
- `fix`: bug fix or corrective change
- `docs`: documentation only
- `refactor`: internal improvement without intended behavior change
- `chore`: maintenance or housekeeping
- `test`: test changes
- `ci`: CI or automation related changes

Commit notes:

- Write summaries in imperative style.
- Keep the first line short and specific.
- Do not mix multiple unrelated concerns in one commit.
- If squash merge is used, the PR title should also satisfy this convention.

Examples:

- `docs: define org repository rules`
- `ci(actions): tighten workflow permissions`
- `fix(template): correct issue form links`

### 6.2 Pull Request Convention

- `Rule`: A PR should explain what changed, why it changed, what impact it has, and how it was checked.
- `Why`: another human or agent should be able to continue the work without reconstructing intent from diffs alone.
- `Scope`: repositories that use pull requests as the normal integration path.
- `Exceptions`: emergency fixes may use a shorter PR description if the follow-up context is added immediately after.
- `Future enforcement`: document only.

PR expectations:

- summarize the change
- explain why it is needed
- mention user, maintainer, or operational impact
- state how the change was checked
- mention follow-up work if the change is intentionally incomplete

Open a draft PR when:

- the design is not settled
- feedback is needed before implementation is complete
- the change is sensitive and early review is useful

### 6.3 Documentation Update Rule

- `Rule`: Update documentation in the same change when a shared workflow, convention, automation behavior, or exception changes.
- `Why`: policy that only exists in commit messages or discussions is not durable.
- `Scope`: all repositories that rely on shared conventions or shared automation.
- `Exceptions`: trivial internal refactors that do not change expected behavior do not need doc updates.
- `Future enforcement`: document only.

### 6.4 Automation Boundaries

- `Rule`: Automation may perform repetitive, low-risk maintenance, but it must not silently change governance, permissions, or release behavior.
- `Why`: automation should speed up work without hiding risk.
- `Scope`: bots, scripts, workflows, and repository-managing agents.
- `Exceptions`: none by default; sensitive automation changes should be explicitly reviewed.
- `Future enforcement`: partially enforceable through GitHub settings and workflow permissions.

Automation notes:

- automation that writes across multiple repositories should follow a traceable pattern
- automation should be deterministic and easy to roll back
- if a bot or agent changes policy, the change must update this document or another canonical file

### 6.5 Repository Hygiene

- `Rule`: Keep one canonical document for each rule set and avoid duplicate instructions across multiple files.
- `Why`: humans and agents should be able to find the active rule without ambiguity.
- `Scope`: all organization repositories.
- `Exceptions`: a short GitHub-facing summary may duplicate a canonical rule when needed for contributors.
- `Future enforcement`: document only.

Repository hygiene notes:

- use stable file names for shared organizational guidance
- prefer incremental edits to existing files over creating new top-level docs
- keep templates and automation readable
- remove placeholders that no longer serve an active purpose

## 7. Agent Operating Rules

Agents working in organization repositories should follow these rules:

- Read `AGENTS.md` first when present.
- Read this document before changing repository conventions, automation, or shared files.
- Do not invent new rules in individual repositories when an organization rule already exists.
- Do not rewrite large areas of a repository unless the task explicitly requires it.
- Do not mix policy changes with unrelated implementation work in the same change.
- If a request conflicts with an existing rule, surface the conflict clearly instead of guessing.
- If the correct action is ambiguous, choose the safer and narrower change.
- When changing a shared convention, update the relevant documentation in the same change.

## 8. Future GitHub Enforcement

Rules should move into GitHub settings only when they are stable, frequently reused, and machine-checkable.

Typical candidates:

- protected branch behavior
- direct push restrictions
- required reviews
- code owner review requirements
- merge method restrictions
- commit or PR title patterns

Until a rule is enforced in GitHub, this document remains the source of truth.

## 9. Exceptions

Repository-specific exceptions must be recorded here until a more formal registry is needed.

Use this format:

| Repository | Rule | Reason | Approved by | Review date |
| --- | --- | --- | --- | --- |
| example-repo | squash-only merge rule waived | legacy release tooling | platform team | 2026-06-30 |

Exception rules:

- exceptions should be narrow
- exceptions should have a reason
- exceptions should name an owner or approver
- exceptions should be reviewed periodically

## 10. How To Extend This Document

Add a new section only when:

- the rule applies to multiple repositories
- the rule is stable enough to be reused
- documenting it reduces repeated human or agent judgment

Move a section into a dedicated file such as `CONTRIBUTING.md`, `SECURITY.md`, or a PR template only when it needs to be published more broadly through GitHub.
