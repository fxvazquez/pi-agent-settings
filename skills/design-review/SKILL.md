---
name: design-review
description: >-
  Architecture, plan, and diff review combining A Philosophy of Software Design,
  module/seam vocabulary (Deep/Shallow, Seam, Adapter, Leverage, Locality, Deletion Test),
  mandatory ADR governance, and pragmatic stopping criteria.
disable-model-invocation: true
---

# Architecture, Boundary & ADR Design Review

Use this skill to audit a plan (`PLAN.md` / spec) before implementation or a code change (`git diff` / specific modules) after implementation. Do NOT perform unrequested cosmetic edits or speculative refactorings.

## Evaluation Vocabulary
Use these terms precisely in findings:
- **Deep Module:** Small, clear, stable public interface hiding substantial internal complexity or coordination.
- **Shallow Module:** Interface nearly as complex as its implementation; adds indirection without absorbing complexity.
- **Seam:** Clean boundary where external behavior or dependencies (I/O, network, clock, storage) can be substituted or tested without altering internal logic.
- **Adapter:** Thin boundary layer translating an external protocol, format, or SDK into the internal domain model to isolate external churn.
- **Leverage:** Ability of a well-placed abstraction to simplify multiple callers without accumulating boolean flags or special-case parameters.
- **Locality:** Proximity of code that changes together; if a small change forces edits across many disconnected files, locality is broken.
- **Deletion Test:** Imagine deleting a module, layer, or wrapper. If complexity decreases without losing real encapsulation or boundary isolation, it is a dispensable pass-through.

## Prioritized Audit Criteria

1. **Architectural Governance (Mandatory ADRs):**
   - Any change modifying public interface contracts, adding external dependencies, changing the persistence model, or altering major module boundaries **must be backed by an ADR** (`docs/adr/` or equivalent).
   - Verify whether an existing ADR covers the decision. If none exists—or the change diverges from an existing ADR—draft an ADR detailing alternatives considered, costs, and trade-offs before approving implementation.

2. **Hard-to-Reverse Decisions First:**
   - Prioritize data schemas, persistent formats, public contracts, and security boundaries over easily reversible internal details.

3. **Design It Twice:**
   - For any non-trivial interface or module split, contrast at least two structural alternatives before validating the current design.

4. **Depth Over Fragmentation (Deep vs. Shallow + Deletion Test):**
   - Flag pass-through wrappers, forwarding services, and micro-file fragmentation that destroys Locality.
   - **Pull complexity downward:** Prefer slightly denser internal logic over forcing callers to repeat validation or pass configuration flags.

5. **Information Hiding, Seams & Adapters:**
   - Keep volatile details (DB schema, HTTP client, disk format) behind an Adapter or inside the owning module.
   - Confirm clean Seams exist to test core logic without internal mocks.

6. **Define Errors Out of Existence & Explicit Contracts:**
   - Use types and invariants to make invalid states unrepresentable instead of scattering defensive checks.
   - Interface comments must document contracts, invariants, and non-obvious rationale—never paraphrase code.

7. **Vertical Slices & Orthogonality:**
   - For phased plans, verify each phase delivers a real vertical slice (*Tracer Bullet*) rather than disconnected horizontal layers.
   - Ensure modules share no hidden state that prevents independent modification.

8. **No Broken Windows (Security):**
   - If the change replicates an insecure pattern from neighboring code (missing boundary validation, injection risk, exposed secrets, lax permissions), mark it `BLOCKING` even if it matches existing repository style.

9. **Strict Stopping Criterion (Anti-Churn):**
   - Do not invent abstractions for hypothetical future requirements.
   - If the design is clear, boundaries are clean, and no real structural risks exist, **stop**.

## Mandatory Output Format
List only actionable findings using this format:
- **`[BLOCKING | IMPROVEMENT | ADR_REQ]` `[Vocabulary Tag]` `file:line` (or plan section):** Concise description of the structural defect, concrete impact, and proposed alternative design (or ADR action required).

Always close with a single verdict line:
- If `BLOCKING` or `ADR_REQ` items exist: list only the items required before proceeding.
- If no real structural defects exist, output exactly: `No structural changes required`.
