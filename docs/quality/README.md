# Quality rules

This project is intended to prototype an SDC implementation related to medical
device communication. Quality rules are part of the design, not a final cleanup
step.

## Unit testing

- Add or update unit tests with every behavior change.
- Keep tests focused on the behavior changed in the same review.
- Prefer deterministic tests that avoid real network, clock, or device
  dependencies unless the test is explicitly an integration test.
- Include negative and boundary cases for protocol parsing, validation, and
  serialization behavior.
- Do not merge known failing tests unless the failure is documented and the
  change is explicitly scoped to expose that failure.

## Test coverage

- Treat coverage as evidence, not as the only quality signal.
- New protocol logic should include meaningful line and branch coverage.
- Coverage gaps around safety-relevant validation, error handling, and protocol
  conformance must be called out in the review notes.
- If coverage tooling is not yet configured, document how the change was tested
  and what coverage still needs automation.

## Code quality

- Keep changes small and targeted so human review remains practical.
- Prefer clear names and simple control flow over clever abstractions.
- Avoid broad refactors mixed with feature or behavior changes.
- Add comments only when they clarify protocol intent, safety implications, or
  non-obvious design constraints.
- Run the available formatter, linter, static checks, and tests before review.
- If tooling does not exist yet, say so in the review notes rather than
  implying checks were run.

## Review expectations

Each change should explain:

1. What changed.
2. Why it changed.
3. Which standard, protocol behavior, or project rule it relates to.
4. How it was tested.
5. Any uncertainty, including direct statements of "I don't know" where needed.
