# AGENTS.md

This guide applies to Lab for Ferret v2. Lab owns test orchestration, adapter
selection, fixtures, and reporting. Ferret owns FQL and runtime semantics.
Keep built-in, HTTP, and Wire runtimes explicit. The runner owns execution
lifetime and releases case resources on failure, timeout, and cancellation.

- Read the [architecture](docs/development/architecture.md) and the relevant
  guide for [CLI](docs/development/cli.md),
  [test execution](docs/development/test-execution.md),
  [runtime adapters](docs/development/runtime.md), or
  [local services](docs/development/local-services.md).
- Follow [engineering guidance](docs/development/engineering.md#go-type-and-file-structure-rules) for Go style
  and ownership, and [verification](docs/development/engineering.md#verification)
  for test selection, native/Wire evidence, and prerequisites.
- Use `go.mod`, `Makefile`, and the [release guide](docs/development/release.md)
  for toolchain, command, and packaging details. Review the complete change
  using [REVIEW.md](REVIEW.md).

Keep user parameters distinct from Lab system values. Preserve test identity,
result ordering, and cleanup errors through runner and reporter boundaries.
