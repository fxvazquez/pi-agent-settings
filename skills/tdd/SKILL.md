---
name: tdd
description: >-
  Vertical-slice Test-Driven Development (Red-Green-Refactor) with reverse verification,
  behavior-focused tests, and strict mocking boundaries.
disable-model-invocation: true
---

# Vertical-Slice TDD

Implement changes through strict **Red → Green → Refactor** cycles, advancing **one verifiable behavior at a time**.

## On-Demand Reference Loading
Before writing the first test or introducing any test double (*mock*, *fake*, *stub*), load both auxiliary files from this skill directory via `read`:
- `references/tests.md` — behavior-driven test design and independent oracles.
- `references/mocking.md` — boundary rules, fakes, and prohibition of over-mocking.

## Mandatory Loop per Increment
1. **Slice vertically (never horizontally):** Do not write the entire test suite upfront or the entire implementation before tests. Pick the next smallest observable behavior from the specification.
2. **RED (Reverse Verification):**
   - Write a single test against the public interface capturing that behavior.
   - Run the test command via `bash` and **verify it fails for the expected reason** (not a syntax or import error). If it passes without touching production code, the test is invalid or the behavior already exists.
3. **GREEN (Minimal Code):**
   - Write only the minimal production code required to pass the new test while keeping existing tests green.
   - Do not add speculative generalizations or features belonging to future phases.
4. **REFACTOR (Only on Green):**
   - With all tests passing, remove real duplication, clarify names, and check for newly introduced shallow modules or tight coupling.
   - Re-run tests after each structural adjustment. If no clear structural improvement exists, advance to the next behavior.

## Non-Negotiable Integrity Rules
- **No weakening tests:** Never delete, relax, or skip an existing failing test to turn the build green without explicit user approval.
- **Independent oracles:** Derive expected values from the specification or an independent calculation—never by duplicating the production formula under test.
- **Properties for invariants:** When behavior involves mathematical laws, parser/serializer round-trips, idempotency, or domain invariants, add property-based tests if the repository includes a suitable library.

## Exit Gate
Before marking the task complete, execute all configured repository verification sensors via `bash` (full test suite, typechecker, linter, architecture checks) and report the actual results.
