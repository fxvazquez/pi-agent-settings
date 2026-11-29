---
description: Generate a concise handoff document to resume work in a clean Pi session
argument-hint: "[optional focus for the next session]"
---
Summarize the current session state into a temporary `HANDOFF.md` file (or a concise response if no repository is open) so a fresh session (`/new`) can resume without reading this conversation history.

Intended focus for the next session: $@

Include only dense, verifiable facts:
1. **Objective & exact status:** What is completed (with commit hashes or modified file paths) and what remains pending.
2. **Closed decisions:** Settled design trade-offs and rejected approaches so they are not re-litigated.
3. **Active artifacts:** Exact paths to `PLAN.md`, specs, ADRs, `GLOSSARY.md`, failing tests, and verification commands.
4. **Concrete next step:** The single first verifiable action the next session must execute.
5. **Open risks or blockers:** Only observed issues (exact error messages or failing outputs, no speculation).
