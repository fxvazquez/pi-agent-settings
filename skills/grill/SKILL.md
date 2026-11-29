---
name: grill
description: >-
  Structured decision-tree interview to resolve requirements, domain vocabulary,
  and architectural ambiguities before planning or writing code.
disable-model-invocation: true
---

# Specification & Design Interview

Eliminate ambiguity before planning or writing code. Do NOT edit production code files during this phase.

## Strict Rules
1. **Facts are your responsibility, not the user's:** If a question can be answered by inspecting the repository (`read`, `rg`, `fd`), check the codebase first. Ask only about product intent, architectural boundaries, or design trade-offs.
2. **Map the decision tree:** Identify open branches of the problem and proceed in short rounds, asking only questions whose prerequisites are already resolved.
3. **Round format:** Number each question (maximum 3–5 per round) and always include a **recommended default** with a one-line rationale so the user can approve quickly or override exceptions.
4. **Ubiquitous language & governance:** Check `GLOSSARY.md` and `docs/adr/` if they exist. Flag ambiguous or overloaded domain terms and propose canonical definitions to record in `GLOSSARY.md` before closing.
5. **Closing gate:** Do not move to implementation or write code until all critical decision branches are closed and the user explicitly confirms the final summary of agreed decisions.
