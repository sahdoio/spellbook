# spellbook plugin

The installable plugin behind [Spellbook](../../README.md). Every spell runs under the `/spellbook:` prefix.

```text
/plugin install spellbook@spellbook
```

How each spell works, which stacks it covers, and which integrations it uses are documented in the [root README](../../README.md#workflows). This file maps the plugin's files.

## Files

| File | Purpose |
| --- | --- |
| [`references/companions.md`](references/companions.md) | Companion plugins (pstack, Superpowers, Ponytail), precedence over their instructions, and delegation rules. Every spell reads it |
| [`references/spec-sources.md`](references/spec-sources.md) | Detects and normalizes a spec from Jira, GitLab, GitHub, Notion, a local Spec Kit, a file, or pasted text |
| [`skills/brainstorm/SKILL.md`](skills/brainstorm/SKILL.md) | Idea or spec to agreed design, through `superpowers:brainstorming` or a built-in loop |
| [`skills/implement/SKILL.md`](skills/implement/SKILL.md) | Spec discovery, design shape, workspace choice, plan, approval gate, build, clean, and verify |
| [`skills/lean/SKILL.md`](skills/lean/SKILL.md) | Over-engineering and slop review of a diff or the repository, with a report and approved cuts |
| [`skills/lean/references/lean-checklist.md`](skills/lean/references/lean-checklist.md) | Fallback checklist when Ponytail and pstack aren't installed |
| [`skills/review/SKILL.md`](skills/review/SKILL.md) | Review workflow, safety rules, approval gates, and companion lenses. Loads the references below on demand |
| [`skills/review/references/backend-review.md`](skills/review/references/backend-review.md) | PHP/Laravel checklist, and PHPStan/Larastan and PHPUnit/Pest guidance |
| [`skills/review/references/frontend-review.md`](skills/review/references/frontend-review.md) | React/Vue/TypeScript checklist, and `tsc`/`vue-tsc`, lint, and test guidance |
| [`skills/review/references/architecture-review.md`](skills/review/references/architecture-review.md) | Stack-agnostic code quality, architecture, and test coverage |
| [`skills/review/references/output-format.md`](skills/review/references/output-format.md) | Review structure, finding format, and PR/MR comment format |
| [`skills/review/references/review-document.md`](skills/review/references/review-document.md) | Template for the review document written to `./reports/` after each review |
| [`skills/qa/SKILL.md`](skills/qa/SKILL.md) | Test-plan execution, statuses, traceability, and report generation |
| [`skills/qa/assets/report-template.html`](skills/qa/assets/report-template.html) | Self-contained HTML report template with English/Portuguese labels |

## Conventions

- `SKILL.md` orchestrates the workflow and keeps the safety rules and approval gates. Long checklists live in `references/`, and templates live in `assets/`.
- Stack-specific guidance goes in its own reference file, so you can add a stack without changing the workflow.
- References shared by several spells live in `references/` at the plugin root.
- Companion skills are called only at the step that names them, with a fallback, under the rules in `references/companions.md`.
