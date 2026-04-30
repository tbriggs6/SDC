# SDC

Project to prototype an SDC implementation for IEEE 11073 medical device
communication.

## Overview

This repository is currently initialized as a lightweight project skeleton for
exploring Service-oriented Device Connectivity (SDC) concepts in the IEEE 11073
family of standards.

Because this work relates to medical device communication, changes must be
approached with a strong bias toward correctness, traceability, reviewability,
and standards alignment.

## Repository layout

```text
.
|-- README.md
|-- CONTRIBUTING.md
|-- docs/
|   |-- quality/README.md
|   `-- standards/README.md
|-- .editorconfig
`-- .gitignore
```

## Getting started

1. Clone the repository.
2. Create a feature branch for your work.
3. Read the project rules in `CONTRIBUTING.md`.
4. Review the quality expectations in `docs/quality/README.md`.
5. Review the standards expectations in `docs/standards/README.md`.
6. Add project source code, tests, and tooling as the stack is selected.

## Development notes

- Keep generated files, local environment files, and dependency directories out of
  version control.
- Favor small, targeted changes that are easy for a human reviewer to inspect.
- Add setup, test, coverage, lint, and run commands here once the project has an
  implementation stack.
