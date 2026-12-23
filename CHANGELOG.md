# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [2.0.0] - 2026-12-23

Spellbook becomes an orchestrator: each spell keeps its gates and reports and delegates engineering steps to companion plugins when they are installed.

### Added

- `brainstorm` spell (`/spellbook:brainstorm`): idea or spec to agreed design, through `superpowers:brainstorming` with Spellbook overrides, or a built-in loop.
- `lean` spell (`/spellbook:lean`): over-engineering and AI-slop review of a diff or the whole repository (`--repo`), through `ponytail:ponytail-review` / `ponytail:ponytail-audit` and `pstack:deslop`, with a report in `./reports/` and approved cuts only.
- Companion plugins: [pstack](https://github.com/michael-denyer/pstack-claude), [Superpowers](https://github.com/obra/superpowers), and [Ponytail](https://github.com/DietrichGebert/ponytail). Rules in `references/companions.md`: user > Spellbook gates > companion skills, check before invoking, fallback when missing, and report what ran.
- Spec sources: Jira, GitLab, GitHub issues and project items, Notion, local Spec Kit folders, Markdown files, and pasted text (`references/spec-sources.md`).
- `implement` uses `pstack:how`, `pstack:blast-radius`, `pstack:architect`, `superpowers:writing-plans` (or Spec Kit `plan.md`/`tasks.md`), `pstack:tdd`, `pstack:deslop`, `ponytail:ponytail-review`, and `superpowers:verification-before-completion`, and now builds and verifies after the approval gate. Plans are saved to `./reports/plan-<spec-id>-<date>.md`.
- `review` runs companion lenses (`pstack:thermos`, `superpowers:requesting-code-review`, `ponytail:ponytail-review`) and merges their verified findings into its report. It also reviews GitLab merge requests.
- `qa` posts results back to any spec source that supports comments, after approval.

### Changed

- **Breaking:** spells renamed. `jira-ticket-workflow` → `implement`, `do-a-code-review` → `review`, `ticket-test-report` → `qa`.
- README, plugin README, CONTRIBUTING, manifests, and logo describe the new flow: spec → brainstorm → implement → lean → review → qa.
- README no longer describes the repository as private.

## [1.1.0] - 2026-10-14

### Added

- `do-a-code-review` writes a review document after every review (`./reports/code-review-<PR-or-branch>-<date>.md`). It explains each step performed and gives possible solutions, trade-offs, a recommendation, and a verification method for each finding. Template: `references/review-document.md`.

### Changed

- Documentation now describes each spell's workflow, stack support (deep checklists for PHP/Laravel and React/Vue/TypeScript, general review elsewhere), and per-spell integrations.
- Plugin README is now a file map. Manifest descriptions state the stack focus.
- README explains how the spells use Jira (tickets, acceptance criteria, test plans, write-back) and Git (worktrees, branches, baselines, traceability), and shows a stack badge row.
- Logo uses the Laravel-inspired red palette and shows the ticket-to-report flow.

## [1.0.0] - 2026-10-14

### Added

- `spellbook` marketplace and `spellbook` plugin.
- `do-a-code-review` spell (`/spellbook:do-a-code-review`): guided PR review with language selection, an optional temporary worktree, Jira requirements coverage, frontend, backend, and architecture checklists, static analysis and tests that report only new errors, severity-ordered output, and opt-in GitHub publishing.
- `jira-ticket-workflow` spell (`/spellbook:jira-ticket-workflow`): ticket and codebase analysis, a workspace choice, and an implementation plan behind an explicit approval gate.
- `ticket-test-report` spell (`/spellbook:ticket-test-report`): runs a ticket's test plan, builds an acceptance-criteria traceability matrix, and writes a self-contained HTML report (EN/PT).
- `scripts/validate.sh` and GitHub Actions validation.
