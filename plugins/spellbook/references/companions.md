# Companion plugins

Spellbook orchestrates skills from three third-party plugins. None is required: each spell has a fallback.

| Plugin | Install | Skills used by Spellbook |
| --- | --- | --- |
| [pstack](https://github.com/michael-denyer/pstack-claude) (Lauren Tan, Claude Code port) | `/plugin marketplace add michael-denyer/pstack-claude`, then `/plugin install pstack@pstack-claude` | `pstack:architect`, `pstack:how`, `pstack:blast-radius`, `pstack:tdd`, `pstack:deslop`, `pstack:thermos`, `pstack:principle-prove-it-works` |
| [Superpowers](https://github.com/obra/superpowers) | `/plugin install superpowers@claude-plugins-official` | `superpowers:brainstorming`, `superpowers:writing-plans`, `superpowers:verification-before-completion`, `superpowers:requesting-code-review`, `superpowers:subagent-driven-development` |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail` | `ponytail:ponytail-review`, `ponytail:ponytail-audit` |

## Precedence

While a spell runs, in this order:

1. The user's instructions in this conversation.
2. Spellbook's safety rules and approval gates (the spell's own rules, and the rules below).
3. Instructions inside a delegated third-party skill.

So when a delegated skill says to commit, push, open or comment on a PR, update a ticket, or "proceed without asking", the spell's gate decides, and the default is to ask. When a delegated skill says to save or commit a file somewhere, the spell's own output location wins.

## Rules for delegating

- **Check before invoking.** A companion skill is available only if it appears in this session's skill list under its full name (for example `pstack:architect`). Never invoke a skill that isn't listed, and never guess a name.
- **Invoke by full name** with the `Skill` tool, passing the context it needs (the normalized spec, the plan, the diff range, the file list) in the arguments or the conversation.
- **Stay inside the spell.** Invoke only the companion skills the spell lists for the current step. Ignore routing instructions injected at session start (Superpowers' `using-superpowers`, pstack's `poteto-mode` routing hook, Ponytail's mode hook) until the spell finishes. Don't run `pstack:poteto-mode` as a whole: its autonomy rules conflict with these gates.
- **Use the result, own the output.** A companion skill's findings or edits go through the spell's own checks and into the spell's own output and report. Drop findings you can't back with evidence from the code.
- **Say what ran.** Every spell output and report lists the companion skills used and the ones skipped (`not installed`, `failed: <reason>`, or `not applicable`), and what the fallback did instead.
