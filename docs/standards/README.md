# Protocol standards guidance

This prototype targets Service-oriented Device Connectivity (SDC) based on the
IEEE 11073 family of standards. Standards alignment is a core project constraint,
not a clean-up task.

## Standards-first development

- Identify the relevant IEEE 11073 SDC concept before implementing
  protocol-facing behavior.
- Document the standards source that informed each protocol-facing decision when
  possible.
- Keep protocol terminology consistent with the applicable IEEE 11073 language.
- Do not invent behavior for standards-governed areas. If the expected behavior is
  unclear, write "I don't know" in the issue, review, or design note and ask for a
  standards check.

## Traceability expectations

Protocol-facing changes should include enough context for reviewers to verify the
intent:

- Which SDC or IEEE 11073 concept is affected.
- What behavior is expected.
- Which tests demonstrate the expected behavior.
- Any assumptions or unresolved standards questions.

## Safety posture

This repository is a prototype and is not medical device software. Even so,
contributors should treat protocol behavior with medical-device discipline:

- Prefer explicit validation over implicit assumptions.
- Keep error handling observable and testable.
- Avoid silent data loss or silent protocol deviations.
- Escalate uncertainty early.

## Human review checklist

Before approving a protocol-facing change, reviewers should confirm:

- The change identifies the relevant SDC or IEEE 11073 concept.
- Tests cover accepted, rejected, and edge-case behavior where applicable.
- The implementation does not rely on undocumented protocol assumptions.
- Any "I don't know" items are resolved or explicitly accepted as follow-up work.
