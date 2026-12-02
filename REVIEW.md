# Reviewing changes

## Review the change

- Inspect the complete diff, including new and generated files. For docs-only
  changes, check links, anchors, command examples, and `git diff --check`.
- For behavior changes, inspect ownership, compatibility, failure paths, and the
  tests that exercise the touched contract. Fix material findings and rerun
  checks affected by the fix.
- Use a fresh independent review when compatibility, lifecycle, security, or
  unresolved uncertainty makes a change material. Use the trusted base's
  policy for that review. Carry forward unresolved findings and reassess the
  scope and evidence after about three unresolved review rounds.

## Checks by risk

- **Case behavior.** Check invalid suites, exact parameters and source
  identity, query/assertion boundaries, expected errors, and reporter outcomes.
  Use the [test execution guide](docs/development/test-execution.md).
- **Adapter contracts.** Verify the selected built-in, HTTP, or Wire path,
  including output settlement and cleanup. Use the
  [runtime guide](docs/development/runtime.md) for capabilities.
- **Runner and local services.** Check partial startup, timeout, retries,
  cancellation, deterministic ordering, and ownership of plans and services.
  Distinguish case results and cleanup failures from aggregate runner output.

## Report evidence

Record the candidate revision, review policy revision when applicable, affected
contract, exact commands and environment, and the observed outcomes. Separate
passes, failures, empty selections, skips, blocked checks, and checks that did
not run. A successful package exit cannot prove that a named test ran. For
significant performance changes, include comparable baseline and candidate
measurements. Follow the [local verification guide](docs/development/engineering.md#verification).

## Detailed implementation checklist

After implementation and initial validation for any non-trivial task, review the complete resulting diff before considering the task finished. This is a second pass over the actual implementation, not a generic reminder.

Review the final change for:

- **Correctness:** confirm the requirements are complete; inspect boundaries, failure paths, error handling, cancellation, cleanup, state transitions, and lifecycle behavior.
- **Code clarity:** remove unnecessary complexity, duplication, excessive nesting, awkward control flow, misleading names, and obsolete implementation artifacts.
- **Repository and Go practices:** check the mandatory structure and spacing rules, error handling, concurrency, ownership, and API design.
- **Architecture:** verify responsibilities remain in the correct package and dependency direction; reject misplaced semantics, duplicated ownership, unwanted coupling, and leaked implementation details.
- **Organization:** ensure files, types, methods, and helpers have clear responsibilities without creating unnecessary fragmentation. Verify related package-level types use grouped declarations where appropriate and files containing methods do not mix in non-constructor package-level functions.
- **Tests:** look for missing negative and boundary cases, brittle or redundant tests, implementation-coupled assertions, and tests too weak to catch plausible regressions.
- **Performance:** for significant changes, inspect allocations and repeated work and compare the required benchmark evidence without sacrificing clarity or correctness for speculative optimization.
- **Documentation:** verify affected repository and public documentation has been updated, or any unavailable external documentation dependency is explicitly reported.

When the review finds an actual problem:

1. Fix correctness issues and regressions.
2. Fix meaningful architectural, ownership, lifecycle, or maintainability problems.
3. Simplify unnecessarily complicated code when that clearly improves the implementation.
4. Add or improve tests when the review exposes a behavioral coverage gap.
5. Update documentation when the review exposes stale contracts, examples, or guidance.
6. Rerun validation affected by the correction.
7. Rerun relevant benchmarks if the correction affects benchmarked code.

Do not use self-review to justify unrelated cleanup, speculative refactoring, API redesign, or stylistic churn. Distinguish actual problems from optional preferences. The first working implementation is not automatically the final implementation.

Immediately before finishing, inspect the complete final diff and verify that:

- every changed line belongs to the task or a necessary supporting change;
- unrelated user work remains untouched;
- no temporary or abandoned code remains;
- no accidental behavior, API, dependency, generated-file, or documentation change slipped in;
- tests and comments express current contracts;
- grouped type declarations and function/method organization follow the [Go conventions](docs/development/engineering.md#go-type-and-file-structure-rules);
- affected documentation is current;
- the final result is the smallest complete and coherent change.

If self-review causes an edit, rerun every validation or benchmark whose result may have been invalidated.
