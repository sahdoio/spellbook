# Lean checklist

Fallback for when Ponytail and pstack aren't installed. Each item is something to delete or shrink. For every hit, name the location, what to cut, what replaces it, and the lines saved.

## Speculative structure

- Interface, contract, or abstract class with one implementation and no test double that needs it.
- Factory, builder, strategy, or registry for a single product.
- Config option, flag, or parameter that only ever takes one value.
- Layers that only forward calls (service → repository → model with no logic between).
- Generic helpers written "for later" with one caller.

## Reinvented platform

- Hand-written code for what the language's standard library does (array/collection helpers, date math, string formatting, path handling).
- Framework features rebuilt by hand. Laravel: validation (Form Requests), authorization (policies), casts, query scopes, collections, queues, events. Vue/React: computed values copied into state, effects that derive state, custom stores for local state.
- Native browser features replaced by JS or a library (`<input type="date">`, `<dialog>`, CSS for layout or animation).
- A new dependency for what a few lines or an installed dependency already do.

## Dead weight

- Unused code, exports, props, routes, config keys, migrations-in-waiting, feature flags that are always on.
- Duplicated logic that already exists elsewhere in the codebase.
- Compatibility shims for callers that no longer exist.

## AI slop

- Comments that narrate the code or restate names. Keep comments that explain *why*.
- Defensive checks on values the type system or an earlier guard already guarantees.
- `try/catch` that only rethrows or logs and continues.
- Needless casts, `as` assertions, `any`, and null checks on non-nullable values.
- Over-long names, verbose docblocks on obvious code, wrapper functions with one caller.

## Leave alone

- Validation at trust boundaries (requests, webhooks, CLI input, external APIs).
- Error handling that prevents data loss.
- Security measures and accessibility basics.
- Abstractions that exist for testing when tests actually use them.
