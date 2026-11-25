---
name: concise-code
description: Write and refactor code with clear logic, minimal unnecessary comments, and proportionate error handling. Use when implementing features, simplifying verbose code, or reviewing code for unnecessary complexity.
---

# Concise Code

Optimize for correctness, readability, and simplicity. Follow explicit user requirements and project conventions.

## Approach

- Read the relevant implementation and understand its input contracts before editing.
- Make the smallest coherent change that solves the requested problem.
- Preserve behavior unless the task requires changing it.
- Prefer direct control flow, descriptive names, and focused functions.
- Avoid dense one-liners that make the logic harder to follow.

## Complexity

- Add abstractions when they clarify existing responsibilities or remove meaningful duplication.
- Avoid speculative configuration, extension points, wrappers, and fallback paths.
- Do not create helpers that merely rename an obvious expression unless they improve readability.
- Keep unrelated cleanup outside the requested change.

## Validation and errors

- Validate untrusted inputs and enforce necessary boundaries.
- Trust established internal contracts; avoid repeating checks already guaranteed upstream.
- Remove a defensive check only when its redundancy is supported by the code or a documented contract.
- Handle realistic failures with a defined recovery or reporting behavior.
- Catch specific exceptions where useful recovery, cleanup, or additional context is possible.
- Otherwise, allow errors to propagate to the appropriate handler.
- Do not silently swallow errors or replace invalid data with plausible-looking defaults.
- Preserve checks needed for security, data integrity, and safe device operation.

## Comments and documentation

- Explain non-obvious intent, constraints, units, or tradeoffs.
- Avoid comments that paraphrase the next line of code.
- Add docstrings when they clarify a meaningful interface or contract.
- Avoid boilerplate docstrings for trivial internal helpers.
- Remove stale comments when changing behavior.

## Verification and handoff

- Run relevant existing checks.
- Add focused tests for meaningful behavior changes or regressions.
- Avoid tests that only mirror implementation details.
- Review the diff for unnecessary branches, abstractions, comments, and scope expansion.
- Report the result and validation briefly; mention material limitations without repeating the diff.
