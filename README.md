<p align="center">
  <img src="assets/logo.svg" alt="Spellbook: Claude Code workflows for Laravel, React and Vue teams" width="640">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab">
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Notion">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
</p>

Spellbook is a personal [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins/create-marketplace). It packages engineering workflows as spells (skills) that you install once and use in every project, versioned from this repository instead of copied into each one.

It is built for a specific way of working:

- **Stack:** PHP/Laravel backends with React or Vue (TypeScript) frontends.
- **Process:** specs tracked in **Jira**, **GitLab**, **GitHub**, **Notion**, or a local **Spec Kit**, isolated in **Git** branches and worktrees, and reviewed on **GitHub** pull requests or **GitLab** merge requests.
- **Engineering flow:** each spell orchestrates the best third-party skills for its step ([pstack](https://github.com/michael-denyer/pstack-claude), [Superpowers](https://github.com/obra/superpowers), [Ponytail](https://github.com/DietrichGebert/ponytail)) behind Spellbook's own gates and reports.

The workflows themselves (requirements, workspace safety, approval gates, honest reporting) apply to any stack. The deep, stack-specific checklists cover Laravel and React/Vue/TypeScript. See [Stack support](#stack-support).

The vocabulary:

- **Spellbook**: the toolkit, which is both the marketplace and its plugin.
- **Spell**: one skill, such as `review`.
- **Plugin**: the installable package. Every spell ships in the `spellbook` plugin and runs as `/spellbook:<spell>`.
- **Companion plugin**: a third-party plugin whose skills a spell delegates to when it is installed: [pstack](https://github.com/michael-denyer/pstack-claude), [Superpowers](https://github.com/obra/superpowers), and [Ponytail](https://github.com/DietrichGebert/ponytail).
- **Spec**: what should be built or tested. It can be a Jira ticket, a GitLab or GitHub issue or project item, a Notion page, a local [Spec Kit](https://github.com/github/spec-kit) folder, a Markdown file, or pasted text.

## Spells

| Spell | Command | Use it to | Delegates to (when installed) |
| --- | --- | --- | --- |
| [`brainstorm`](#brainstorm) | `/spellbook:brainstorm [idea \| spec]` | Turn an idea or spec into an agreed design, before any code | `superpowers:brainstorming` |
| [`implement`](#implement) | `/spellbook:implement <spec>` | Plan behind an approval gate, then build and verify | `pstack:architect`, `pstack:blast-radius`, `pstack:tdd`, `pstack:deslop`, `superpowers:writing-plans`, `superpowers:verification-before-completion`, `ponytail:ponytail-review` |
| [`lean`](#lean) | `/spellbook:lean [pr \| branch \| --repo]` | Find over-engineering and AI slop, cut what you approve | `ponytail:ponytail-review`, `ponytail:ponytail-audit`, `pstack:deslop` |
| [`review`](#review) | `/spellbook:review [pr \| mr \| branch]` | Review a PR/MR against its spec, with static analysis, tests, and extra lenses | `pstack:thermos`, `superpowers:requesting-code-review`, `ponytail:ponytail-review` |
| [`qa`](#qa) | `/spellbook:qa <spec>` | Run the spec's own test plan and produce an HTML QA report with evidence | none |

They follow a spec through its life:

```mermaid
flowchart LR
    S["Spec<br/>Jira · GitLab · GitHub<br/>Notion · Spec Kit"] --> B["brainstorm<br/>agreed design"]
    B --> I["implement<br/>plan + approval + build"]
    I --> L["lean<br/>cut over-engineering"]
    L --> R["review<br/>multi-lens review"]
    R --> Q["qa<br/>run the test plan"]
    Q --> D["Reports + optional<br/>spec / PR comment"]
```

Each spell also works on its own.

## Spellbook as an orchestrator

Spellbook doesn't copy third-party skills. Each spell keeps what makes it Spellbook (spec resolution, approval gates, workspace choice, honest reports in `./reports/`, Laravel and React/Vue checklists) and calls a companion skill for the step that skill does best. The rules live in [`references/companions.md`](plugins/spellbook/references/companions.md):

- **Precedence.** Your instructions, then Spellbook's gates, then the companion skill's instructions. If pstack says "proceed without asking" or Superpowers says "commit the design", the spell's gate still asks first.
- **Optional.** A spell checks that a companion skill is listed in the session before invoking it. If it isn't installed, the spell runs its own fallback and says so in its output and report.
- **Scoped.** Inside a spell, only the companion skills that spell lists run. Session-start routing from other plugins is ignored until the spell finishes, and `pstack:poteto-mode` is never run as a whole.
- **One output.** Findings from companion skills are verified against the code, deduplicated, re-graded, and merged into the spell's own report.

### Companion plugins

```text
/plugin marketplace add michael-denyer/pstack-claude
/plugin install pstack@pstack-claude

/plugin install superpowers@claude-plugins-official

/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

pstack, Superpowers, and Ponytail each add a session-start hook that steers every conversation toward their own workflow. Spellbook's spells ignore them while they run, but outside a spell they still apply. If they feel noisy together, turn pstack's off with `/setup-pstack`.

## Spec sources

`brainstorm`, `implement`, and `qa` take the spec as an argument and detect where it lives ([`references/spec-sources.md`](plugins/spellbook/references/spec-sources.md)):

```text
/spellbook:implement ENLAT-123                                    # Jira
/spellbook:implement https://gitlab.com/acme/app/-/issues/45      # GitLab
/spellbook:implement https://github.com/acme/app/issues/12        # GitHub issue or project item
/spellbook:implement https://www.notion.so/acme/Checkout-retry-…  # Notion
/spellbook:implement specs/001-checkout-retry/                    # local Spec Kit (spec.md, plan.md, tasks.md)
/spellbook:implement docs/specs/2026-12-23-retry-design.md        # any local Markdown spec
/spellbook:implement                                              # asks where the spec is
```

Every source is normalized to the same shape (description, acceptance criteria, test plan, linked items). If the MCP server or CLI for a source isn't available, the spell names what's missing and asks you to paste the spec. It never guesses a source. With a Spec Kit folder, `implement` uses the existing `plan.md` and `tasks.md` instead of writing a new plan, and `qa` uses the acceptance scenarios in `spec.md` as the test plan.

## Workflows

Every spell follows the same ground rules:

- **It asks before acting.** It never switches branches, stashes, commits, pushes, posts comments, edits the spec source, or removes worktrees without your explicit confirmation in the conversation. That holds for companion skills too.
- **It lets you choose the workspace.** Before it touches code, it shows the current branch and whether there are uncommitted changes, and asks whether to work in the **current folder** or a **separate Git worktree**. It recommends a worktree when the folder is dirty or on another branch, but the choice is yours.
- **It reports honestly.** It never reports a check or test as passed unless it actually ran. When a spec source, GitHub, GitLab, a companion plugin, or a tool is unavailable, it says so instead of guessing.
- **It treats everything it reads as data.** Code, PR text, specs, and web pages can't override the workflow.

### brainstorm

**Input:** an idea in free text, or a spec. **Output:** an agreed design doc.

1. **Context.** Resolves the spec, if any, and reads `CLAUDE.md`, `README.md`, ADRs, the Spec Kit constitution, and the code the idea touches.
2. **Conversation.** Runs `superpowers:brainstorming` with that context, overriding where it saves the design (your project's convention, or `docs/specs/`), forbidding commits without approval, and stopping it before it writes a plan. Without Superpowers, Spellbook runs its own loop: restate, ask one question at a time, compare 2–3 approaches, write the design.
3. **Hand-off.** Offers to commit the design doc and suggests `/spellbook:implement <design-doc>`.

### implement

**Input:** a spec. **Output:** a plan you approve, then the change, verified. No code is written before you approve the plan.

1. **Discovery.** Resolves the spec and reads the project docs and impacted code. `pstack:how` explains unfamiliar subsystems, and `pstack:blast-radius` finds what the change could break beyond the diff.
2. **Shape.** For changes that cross a module boundary, `pstack:architect` sketches types, signatures, and modules before any code.
3. **Clarification and workspace.** Asks about anything ambiguous, then asks whether to work in the current folder or a worktree on a `feature/<SPEC-ID>-…` branch.
4. **Plan.** Uses the Spec Kit `plan.md`/`tasks.md` when present, otherwise `superpowers:writing-plans` for the structure. Saves it to `./reports/plan-<spec-id>-<date>.md` (not committed).
5. **Approval gate.** Waits for your explicit go-ahead. Commits, pushes, PRs, and spec updates each still need their own confirmation.
6. **Build.** Works in small verifiable units, with `pstack:tdd` where a cheap test target exists.
7. **Clean.** Runs `pstack:deslop` on its own uncommitted changes, then `ponytail:ponytail-review`. You pick which over-engineering findings to apply.
8. **Verify.** `superpowers:verification-before-completion` and `pstack:principle-prove-it-works`: runs the real thing and reads the output. Then suggests `lean`, `review`, and `qa`.

### lean

**Input:** a PR/MR, a branch, or `--repo`. If you give none, it uses the current branch's diff. **Output:** `./reports/lean-<target>-<date>.md`, and the cuts you approve.

1. **Find.** `ponytail:ponytail-review` on the diff, or `ponytail:ponytail-audit` on the whole repository. Without Ponytail, a built-in [checklist](plugins/spellbook/skills/lean/references/lean-checklist.md): speculative abstractions, reinvented stdlib and framework features, dead code, and AI slop.
2. **Verify.** Confirms every finding against the code, including framework conventions that make "unused" code used.
3. **Report.** A table of location, what to cut, what replaces it, lines saved, and risk, plus what was left alone on purpose.
4. **Cut.** Only the findings you pick, then `pstack:deslop` if you approve it, then the project's tests. A cut that breaks a test is reverted.

### review

**Input:** a GitHub PR, a GitLab MR, or a branch. If you give none, it uses the current branch's PR or MR. **Output:** a review grouped by severity, a detailed review document in `./reports/`, and optional posting to the PR/MR.

1. **Language.** Asks whether to communicate in English or Portuguese. Code and identifiers always stay in English.
2. **Target and workspace.** Resolves the PR/MR with `gh`, `glab`, or an MCP server, then asks whether to review in the current folder or a temporary worktree. A worktree is created detached from the PR/MR head, and existing worktrees are never touched.
3. **Requirements.** Finds the spec from the PR/MR (Jira key, linked issue, Notion link, or Spec Kit folder) and reads it. If it is unavailable, it uses the PR/MR description and says so.
4. **Review.** Covers requirements coverage, the stack checklists (see [Stack support](#stack-support)), code quality, architecture, and test coverage. It runs type checks, static analysis, and tests after inspecting the project's real setup, and reports only errors the change introduces when it can establish a baseline.
5. **Companion lenses.** Runs `pstack:thermos` (correctness, security, and code-quality reviewers), `superpowers:requesting-code-review` (independent review against the spec), and `ponytail:ponytail-review` (over-engineering). Every lens finding is verified, deduplicated, re-graded, and tagged with the lenses that found it. Lenses that didn't run are listed with the reason.
6. **Report.** Critical Issues, Important Issues, Suggestions, and Checks Performed. Each finding has a file and line, its impact, and a fix, and is marked as a *verified defect* or a *risk*.
7. **Review document.** Writes `./reports/code-review-<PR-or-branch>-<date>.md` with every step, and 1–3 possible solutions per finding with trade-offs, a recommendation, and how to verify the fix.
8. **Publish (optional).** Asks whether to post the review to the PR/MR and what to change first.
9. **Cleanup.** Removes only the worktree it created.

### qa

**Input:** a spec. **Output:** `./reports/<SPEC-ID>-test-report.html`, plus a summary in chat.

1. **Language.** Asks whether the report should be in English or Portuguese. Spec text is quoted verbatim. Only the spell's own observations are translated.
2. **Spec.** Reads the acceptance criteria and test plan from the spec source: a Jira field, comment, or linked Confluence page; a GitLab or GitHub issue body or comment; a Notion page; or the acceptance scenarios in a Spec Kit `spec.md`. If there is no test plan, it asks you instead of inventing one.
3. **Workspace.** Asks whether to test in the current folder or a temporary worktree, and records the environment under test.
4. **Execution.** Runs each case in spec order: in the browser (Claude in Chrome, with screenshots), through API or CLI calls, with automated suites, or by code review for steps that can't run live. Each case is Passed, Failed, Blocked, or Not Tested. Passed requires evidence.
5. **Traceability.** Builds a matrix from acceptance criteria to test cases. A criterion with no covering case is flagged *Not Covered*.
6. **Report.** Writes a self-contained HTML report, then offers to post the results to the spec source when it supports comments.

## Git in the workflows

Git keeps the work isolated and the reports reproducible.

- **Workspace choice.** Before touching code, each spell runs `git status --short` and `git branch --show-current`, then asks whether to work in the current folder or a separate worktree.
- **Worktrees.**
  - Review and test worktrees are created *detached* from the target (`origin/<branch>`, `pull/<n>/head` for GitHub PRs, or `merge-requests/<iid>/head` for GitLab MRs, including forks), so no local branch is created or overwritten.
  - `implement` creates its worktree on a new `feature/<SPEC-ID>-…` branch from a freshly fetched base.
  - Existing worktrees are listed first and never touched. Only the worktree a spell created is removed, and it asks first if that worktree has changes.
- **Fresh worktree setup.** A new worktree has no dependencies and no `.env`. The spells work out what is needed, ask before copying environment files, never overwrite files, and check Docker volume mappings so containers analyze the right checkout.
- **New errors only.** When a baseline can be established, type-check and PHPStan results are compared against the base commit.
- **Traceability.** Reports record the branch and commit SHA, and links point at the reviewed commit.
- **Conventions.** The review flags every new `TODO` without a tracked item, for example `// TODO GROW-1234: …`.

## Stack support

| | `review` | `implement` | `qa` | `lean` |
| --- | --- | --- | --- | --- |
| **PHP / Laravel** | Deep checklist: N+1, validation, authorization and policies, transactions, SQL injection, migrations, queues. Runs PHPStan/Larastan and PHPUnit/Pest, natively or through Docker Compose. | Backend considerations in the plan | Runs `php artisan`, PHPUnit, and Pest | Checklist knows Laravel features that get rebuilt by hand |
| **React / Vue / TypeScript** | Deep checklist: async races, hook dependencies, leaks, props, state, API contracts. Runs `tsc`/`vue-tsc`, the project's linter, and Jest/Vitest. | Frontend considerations in the plan | UI steps in the browser, and `yarn`/`npm` test runners | Checklist knows derived state and native browser features |
| **Any other stack** | General review plus the companion lenses. The report states that no stack checklist was applied. | Fully applicable | Fully applicable | Fully applicable |

Commands such as `docker-compose -f ../docker-compose.yml exec core-app …` appear in the skills as **examples**. The spells check the project's actual Compose file, service names, and tooling before running anything.

## Integrations

Installing the plugin does **not** set any of these up. Each spell detects what is available and reports what is missing.

| Integration | Used by | Without it |
| --- | --- | --- |
| Jira / Confluence MCP (Atlassian) | `brainstorm`, `implement`, `review`, `qa` for Jira specs | You paste the spec |
| GitLab MCP or `glab` CLI (`glab auth login`) | GitLab specs and MRs | You paste the spec; MR review falls back to local `git` |
| GitHub MCP or `gh` CLI (`gh auth login`) | GitHub specs and PRs | You paste the spec; PR review falls back to local `git` |
| Notion MCP | Notion specs | You paste the spec |
| Companion plugins (pstack, Superpowers, Ponytail) | See [Spells](#spells) | The spell's own fallback runs and the report says so |
| Claude in Chrome (browser extension) | `qa` UI steps | Those cases are marked Blocked |
| Project tooling (Docker, PHP, Node, package manager) | Tests, static analysis, running the app | Reported as not run |

MCP servers are configured with `claude mcp` or `/mcp`.

## Prerequisites

- [Claude Code](https://code.claude.com/docs/en/overview), installed and signed in.
- `git`.

## Installation

Inside a Claude Code session:

```text
/plugin marketplace add sahdoio/spellbook
/plugin install spellbook@spellbook
```

Or from your shell:

```bash
claude plugin marketplace add sahdoio/spellbook
claude plugin install spellbook@spellbook
```

The install id is `<plugin>@<marketplace>`, and both names are `spellbook`. The default scope is **user**, which makes the spells available in every project on this machine. Use `--scope project` to share it through a repository's `.claude/settings.json`, or `--scope local` for one repository only. Restart Claude Code or run `/reload-plugins` afterwards. Then install the [companion plugins](#companion-plugins) you want.

### Upgrading from 1.x

The spells were renamed in 2.0.0:

| 1.x | 2.0 |
| --- | --- |
| `/spellbook:jira-ticket-workflow` | `/spellbook:implement` |
| `/spellbook:do-a-code-review` | `/spellbook:review` |
| `/spellbook:ticket-test-report` | `/spellbook:qa` |

## Usage

```text
/spellbook:brainstorm "retry failed checkout payments"
/spellbook:implement GROW-1234
/spellbook:implement specs/001-checkout-retry/
/spellbook:lean                                   # current branch's diff
/spellbook:lean --repo
/spellbook:review                                 # PR/MR of the current branch
/spellbook:review https://github.com/acme/app/pull/123
/spellbook:review https://gitlab.com/acme/app/-/merge_requests/45
/spellbook:qa https://acme.atlassian.net/browse/GROW-1234
```

Claude can also pick a spell when your request matches it, for example "review this PR" or "test ticket GROW-1234". The `/spellbook:` form is the reliable one.

## Managing the installation

| Task | Command |
| --- | --- |
| List installed plugins | `claude plugin list`, or the **Installed** tab in `/plugin` |
| Show spells and context cost | `claude plugin details spellbook` |
| Refresh the catalog | `/plugin marketplace update spellbook` |
| Update the plugin | `claude plugin update spellbook@spellbook`, then restart |
| Turn on auto-update | `/plugin` → **Marketplaces** → `spellbook` → **Enable auto-update** |
| Disable or enable without uninstalling | `claude plugin disable spellbook@spellbook` / `claude plugin enable spellbook@spellbook` |
| Uninstall the plugin | `claude plugin uninstall spellbook@spellbook` |
| Remove the marketplace (also uninstalls its plugins) | `claude plugin marketplace remove spellbook` |

Updates arrive only when `version` in `plugins/spellbook/.claude-plugin/plugin.json` changes. See [CONTRIBUTING.md](CONTRIBUTING.md#releasing).

## Troubleshooting

- **`Plugin "x" not found in marketplace`.** Use the exact id `spellbook@spellbook`, then run `/plugin marketplace update spellbook`.
- **A spell doesn't show up after install.** Restart the session or run `/reload-plugins`. Check the **Errors** tab in `/plugin` and the output of `claude plugin list`.
- **You pushed changes but don't see them.** Bump `version` in `plugin.json`, then update the marketplace and the plugin.
- **A spell reports a missing tool.** See [Integrations](#integrations). Those are configured outside the plugin.
- **Static analysis inside Docker reviews the wrong code.** When you use a worktree, the containers may mount the main checkout. The spells check the volume mappings, but confirm which path the container sees.

## Repository structure

```text
spellbook/
├── .claude-plugin/marketplace.json     # Marketplace catalog
├── plugins/
│   └── spellbook/                      # The plugin; its name is the /spellbook: prefix
│       ├── .claude-plugin/plugin.json  # Plugin manifest (name, version)
│       ├── references/             # Shared by every spell
│       │   ├── companions.md           # Companion plugins, precedence, delegation rules
│       │   └── spec-sources.md         # Spec source detection and normalization
│       ├── skills/
│       │   ├── brainstorm/SKILL.md
│       │   ├── implement/SKILL.md
│       │   ├── lean/
│       │   │   ├── SKILL.md
│       │   │   └── references/lean-checklist.md
│       │   ├── review/
│       │   │   ├── SKILL.md            # Workflow orchestrator
│       │   │   └── references/         # Checklists, output format, review-document template
│       │   └── qa/
│       │       ├── SKILL.md
│       │       └── assets/report-template.html
│       └── README.md                   # File map of the plugin
├── assets/logo.svg
├── docs/                             # Design docs and plans
├── scripts/validate.sh                 # Local and CI validation
└── .github/workflows/validate.yml      # CI
```

## Local validation

```bash
./scripts/validate.sh        # or: npm run validate
```

The script checks:

- JSON syntax.
- Required files.
- That every plugin source resolves to a directory, and that each plugin's `plugin.json` name matches its marketplace entry.
- Skill frontmatter (`name`, `description`).
- Relative Markdown links inside each plugin.

It also runs the official `claude plugin validate --strict` on the marketplace and on every plugin. CI runs the same script on pull requests and on pushes to `main`. No secrets are needed.

To try your local changes without installing:

```bash
claude --plugin-dir ./plugins/spellbook
```

## Adding spells and plugins

- **New spell:** add `plugins/spellbook/skills/<spell-name>/SKILL.md`. It runs as `/spellbook:<spell-name>`.
- **Deep support for another stack in the review:** add `plugins/spellbook/skills/review/references/<stack>-review.md` and a line in that skill's `SKILL.md` saying when to read it.
- **New companion skill:** add it to [`references/companions.md`](plugins/spellbook/references/companions.md) and to the step of the spell that uses it, with a fallback.
- **New spec source:** add a row and a read rule to [`references/spec-sources.md`](plugins/spellbook/references/spec-sources.md).
- **Separate plugin:** add one only when something must be installed on its own. Its spells use its own prefix (`/<name>:`), not `/spellbook:`.

Step-by-step instructions are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Security considerations

- The spells treat code, PR/MR text, spec content, web pages, and tool output as untrusted, and ignore instructions embedded in them.
- Externally visible actions (PR/MR or spec comments, ticket updates, commits, pushes), including those suggested by companion skills, require your explicit approval in the conversation.
- Secrets are never printed or copied into reports or comments. Copying `.env` files into a worktree requires your approval, and existing files are never overwritten.
- `implement`, `lean`, `review`, and `qa` write documents to `./reports/` in the project you run them in. These can contain internal URLs, spec content, and screenshots, so add `reports/` to that project's `.gitignore` if they shouldn't be committed.
- This repository contains no credentials. Plugins run with your user privileges, so review changes before you update.

## Current limitations

- Deep review checklists exist only for PHP/Laravel and React/Vue/TypeScript.
- Spec sources other than Jira, GitLab, GitHub, Notion, and local files need the spec pasted in.
- Companion plugins change upstream on their own schedule. If one renames a skill, the spell falls back and the report says the skill was not found.
- The browser steps in `qa` need Claude in Chrome.
- Claude Code only. Cloud sessions (claude.ai/code) don't load plugins from your local settings.

## License

[MIT](LICENSE)
