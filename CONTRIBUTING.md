# Contributing

This project is a prototype for an SDC implementation using IEEE 11073 family
standards. Treat all changes as work on a medical-device-related protocol: the
codebase must stay understandable, testable, and reviewable as it grows.

## Working principles

- Prefer small, targeted changes that a human reviewer can understand in one
  pass.
- Keep protocol behavior explicit. Do not hide standards-driven behavior behind
  vague helper names or undocumented assumptions.
- If you are unsure about a requirement, protocol interpretation, test
  expectation, or implementation detail, say: "I don't know." Then document the
  uncertainty and the evidence needed to resolve it.
- Do not guess at IEEE 11073 or SDC behavior. Link to the relevant standard,
  project decision, issue, or test fixture when possible.
- Separate unrelated changes into separate commits and pull requests.

## Change size and review expectations

Each change should have a narrow purpose. A pull request should normally focus on
one of the following:

- documentation
- protocol model or schema definitions
- parsing or serialization behavior
- validation behavior
- test infrastructure
- production code plus directly related tests
- refactoring with no behavior change

Avoid mixing broad refactors with behavior changes. If a refactor is needed to
support a feature, consider submitting the refactor first so reviewers can verify
that behavior is preserved.

## Required evidence for changes

Before requesting review, include the following in the pull request:

- what changed
- why it changed
- how it was tested
- any protocol-standard references used
- any known uncertainty, explicitly marked with "I don't know" when applicable

## Testing and quality gate

Protocol behavior must be covered by automated tests. New behavior should include
unit tests, and bug fixes should include regression tests that fail without the
fix.

Until the project selects a language and toolchain, every implementation pull
request must define the commands needed to run:

- unit tests
- coverage reporting
- formatting checks
- linting or static analysis

See [docs/quality/README.md](docs/quality/README.md) for the project quality
rules.

## Protocol standards

Protocol decisions must be traceable to IEEE 11073 SDC standards, documented
project decisions, or clearly named assumptions. See
[docs/standards/README.md](docs/standards/README.md) for standards-adherence
rules.
