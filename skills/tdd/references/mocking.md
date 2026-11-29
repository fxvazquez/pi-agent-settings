# Language-Agnostic Mocking & Boundary Discipline

Over-mocking couples tests to implementation details, hides real integration defects, and creates false confidence. Follow this strict hierarchy:

## 1. Permitted Substitution Boundaries
Replace dependencies ONLY at **external, non-deterministic, or costly boundaries** outside your system's control:
- Network and third-party APIs (HTTP, payments, email, webhooks).
- System clock and timers.
- Random number generators and UUIDs.
- Paid external services or irreversible external side effects.

## 2. Prohibited Mocking Targets
- **Internal collaborators:** Domain services, validators, transformers, parsers, or sibling modules. Test them using real instances.
- **Persistence with lightweight real alternatives:** Prefer a real test database (in-memory/temporary SQLite, ephemeral container, or rollback transaction) over mocked repositories that fail to validate queries or schema constraints.

## 3. Test Double Hierarchy (Best to Worst)
1. **Real instance** (always the default for internal code).
2. **In-memory Fake** implementing the same boundary contract with simplified, faithful behavior (e.g., `InMemoryUserStore`, `FixedClock`). Verifies real state and outcomes without coupling to call sequences.
3. **Response Stub** solely to inject specific boundary responses or fault conditions (e.g., HTTP 503 timeout).
4. **Interaction Mock / Spy** as a last resort, strictly to verify an observable external side effect (e.g., confirming exactly one outbound webhook call).

## 4. Dependency Injection Over Monkey-Patching
- Expose **explicit seams** by passing clocks, HTTP clients, or stores via arguments/interfaces instead of runtime global patching.
- Needing more than 2–3 test doubles to test a single unit is a structural warning sign of excessive coupling or a shallow module.

```text
// Preferred: explicit seam with a deterministic fake
clock = FixedClock("2026-11-21T10:00:00Z")
service = SubscriptionService(repo=real_test_db, clock=clock)

result = service.renew(user_id)
assert(result.expires_at == "2026-12-21T10:00:00Z")
```
