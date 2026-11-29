# Language-Agnostic Test Design Principles

## 1. Test Public Behavior, Not Internal Structure
- Interact exclusively through the module's public interface or system entry boundary.
- **Refactor-resistance test:** If refactoring internals (renaming private functions, swapping an equivalent algorithm) breaks a test while the external contract remains unchanged, the test is poorly designed.
- Never expose private methods or widen visibility solely for testing.

## 2. Independent Oracles (Prevent Tautological Tests)
A test that computes expectations using the same formula as production code verifies nothing: if the formula is wrong, both agree on the wrong answer.

```text
// Anti-pattern: mirrors production logic
expected = price * (1 - rate)
assert(apply_discount(price, rate) == expected)

// Correct: concrete specification value or independent invariant
assert(apply_discount(100, 0.20) == 80)
```

## 3. Clean, Isolated Anatomy
- **Arrange / Act / Assert:** Keep setup, execution, and assertion clearly separated.
- **One behavior per test:** Each test must fail for one clear reason. Name tests after the observed behavior and condition, not internal function names (e.g., `rejects_expired_token`, not `test_validate_2`).
- **Strict isolation:** Tests must not depend on execution order or leak shared mutable state (temp files, database rows, globals).

## 4. High-Value Test Targets
Focus coverage where failure risk is real:
- Representative happy path of the contract.
- Boundary values (empty, zero, negative, max limits, null/absent, single-element collections).
- Error handling and recovery (malformed inputs, boundary I/O failures).
- Domain invariants via property-based testing (e.g., `decode(encode(x)) == x`, conservation of totals, ordering).

Avoid redundant tests covering the language's static type system, trivial getters, or internal behavior of well-tested third-party libraries.
