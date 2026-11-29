---
description: Create a verifiable implementation plan before modifying production code
argument-hint: "<task description>"
---
Analyze the repository for the following task WITHOUT editing production code yet:

Task: $@

1. Identify the exact files affected, public interfaces, and constraints from `docs/ARCHITECTURE.md`, `docs/adr/`, and `GLOSSARY.md` (if present).
2. If two reasonable structural designs exist, briefly compare both and justify which yields deeper modules and lower coupling.
3. Write a concise plan to `PLAN.md` broken into small, vertical, verifiable steps. For each step, specify:
   - Target files.
   - Behavior tests or properties to write **before** or alongside implementation (including edge cases).
   - Exact command to verify the step.
4. Stop and wait for explicit user approval before modifying any code.
