# Amen Interfaces

This document defines the architectural boundaries for `@dashkite/amen`.
For complete signatures, usage patterns, and execution semantics, read [Reference](reference.md) and [Technical Notes](technical-notes.md).

## Public Interface

The public interface contains the entry points exported to external consumers via `@dashkite/amen` (`package.json` `exports["."]`), the implicit public methods and async-iterator protocol exposed on returned test tree instances, and the callback execution protocol for runnable tests and lifecycle hooks.
Callers and external test callbacks at this boundary are untrusted.
Public entry points MUST validate preconditions and fail fast on contract violations, and the test runner MUST capture and classify untrusted errors or return values produced by test definitions and lifecycle hooks.

- **Root Builder & Reporter Exports (`src/index.coffee`)**:
  - `test` (`src/test/index.coffee`): Polymorphic `@dashkite/generic` function constructing `TestGroup`, `RunnableTest`, or `PendingTest` nodes across single-argument (`definition`, `description`, `options`), two-argument (`(options, definition)`, `(description, definition)`, `(description, options)`), and three-argument (`(description, options, definition)`) signatures. Rejects unsupported signatures with `Error("test: unsupported argument signature")` and rejects non-`AbstractTest` group elements with `Error("Invalid child test: must be an instance of AbstractTest")`.
  - `target` (`src/targets.coffee`): Convenience builder wrapper attaching `targets` tags to `test` options across `(targets, description, definition)`, `(targets, description, options, definition)`, and `(targets, options, definition)` call forms.
  - `print` (`src/print.coffee`): Minimal stderr tree reporter (`print(target, indent = "")`) that drains async-iterable test trees (or renders legacy `[description, result]` tuples) and sets `process.exitCode = 1` in Node.js when any leaf test fails.
- **Returned Test Instance & Composition Surface (Implicit Public Boundary)**:
  - Lifecycle and inspection members on returned `AbstractTest` instances (`TestGroup`, `RunnableTest`, `PendingTest`, `TestChain`): `before`, `after`, `run`, `count`, `promise`, `status`, `description`, `options`, `parent`, `error`, and `children` (on `TestGroup` and `TestChain`).
  - `and` (`src/test/chainable.coffee`, `src/test/chain.coffee`): Sequential composition method on `RunnableTest`, `TestGroup`, and `TestChain` that chains a follow-on `AbstractTest` (or non-string iterable of `AbstractTest` instances) into a `TestChain`, rejecting invalid step values with `Error("and: argument must be an instance of AbstractTest")`.
  - Async Iterator Event Stream (`[Symbol.asyncIterator]`): Yields `{ type, test, error? }` lifecycle events (`group:start`, `test:start`, `test:success`, `test:failure`, `test:skipped`, `test:pending`, `group:end`) consumed by external reporters such as `@dashkite/amen-console`. Note that external reporters also inspect `_hookError` on group and chain nodes when formatting suite-level `before` or `after` hook failures.
- **Test Callback & Hook Protocol**:
  - `definition` callbacks passed to `RunnableTest` and `callback` functions passed to `before` / `after` are untrusted external code invoked with `this` bound to the active test node. `RunnableTest` awaits thenable and reactive async-iterable return values (enforcing `options.wait` timeouts via `Error("Test timed out")`), drains synchronous iterables, maps `Symbol.for("skipped")` and `Symbol.for("pending")` sentinels to terminal statuses, and captures thrown or rejected errors onto `node.error` with `status = "failed"`.

## Internal Interfaces

Internal interfaces represent boundaries between internal modules inside `src/`.
Callers at these boundaries are trusted.
These classes and functions operate on contract trust and MUST NOT duplicate defensive guards.

- **Test Node Hierarchy & Mixin (`src/test/*`)**:
  - `AbstractTest` (`src/test/abstract.coffee`): Base class implementing idempotent `run` orchestration, `before` / `after` hook execution, `_pass` / `_fail` / `_skip` status transitions, `count`, and default leaf `_iterate` event emission.
  - `TestGroup` (`src/test/group.coffee`): Composite node factory (`TestGroup.make`) that runs child nodes via `Promise.all` and merges child async event streams concurrently through `@dashkite/river`'s `ReactorQueue`.
  - `RunnableTest` (`src/test/runnable.coffee`): Leaf executable test node factory (`RunnableTest.make`) applying target eligibility checks, timeout enforcement, and return-value classification.
  - `PendingTest` (`src/test/pending.coffee`): Placeholder test node factory (`PendingTest.make`) resolving immediately with `"pending"` status.
  - `TestChain` (`src/test/chain.coffee`): Sequential composite node skipping remaining steps after any failed or skipped step.
  - `chainable` (`src/test/chainable.coffee`): Subclass factory mixin adding `.and(resolve)` to `TestGroup` and `RunnableTest`.
- **Target Eligibility Evaluation (`src/targets.coffee`)**:
  - `shouldRun` (`src/targets.coffee`): Evaluates ancestor `active` target filters against node lineage `targets` tags, untargeted descriptions, and descendant matches for `RunnableTest.apply`.
  - `shouldRunHook` (`src/targets.coffee`): Evaluates ancestor `active` target filters and hook-level `{ targets }` options for `AbstractTest.run`.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries provided they update the Contract Triad in lockstep:
1. Code: Add boundary precondition checks (or callback/return validation for external protocols) when promoting to public, or remove defensive guards when demoting to internal.
2. Tests: Update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
