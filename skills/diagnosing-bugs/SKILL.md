---
name: diagnosing-bugs
description: >-
  Deterministic, hypothesis-driven debugging via red reproduction, minimization,
  falsifiable hypotheses, seam regression test, and minimal root-cause fix.
disable-model-invocation: true
---

# Systematic Bug Diagnosis

Do NOT modify production code by trial and error. Execute this 6-step protocol in strict order until the root cause is confirmed and eliminated.

## 6-Step Protocol

1. **Reproducible Red Signal:**
   - Before proposing fixes, reproduce the failure deterministically via `bash` (existing test, command, or minimal script).
   - Record the exact symptom: input, actual output, expected output, exit code, and stack trace.
   - If the failure cannot be reproduced locally with available data, stop and ask the user for missing logs, versions, or reproduction steps.

2. **Minimization & Boundary Localization:**
   - Strip the reproduction down to the minimal input, steps, and components that trigger the defect.
   - Identify the exact boundary where actual state first diverges from expected state.

3. **Ranked Falsifiable Hypotheses:**
   - Inspect relevant code (`read`, `rg`, `ast-grep`) and formulate **2–3 concrete root-cause hypotheses** ranked by probability.
   - For each hypothesis, explicitly state what evidence **confirms** it and what evidence **refutes** it.

4. **Experimental Root-Cause Verification:**
   - Test the top hypothesis via targeted code inspection or minimal temporary instrumentation (logs/assertions) and observe actual runtime output.
   - Never assume a root cause without direct execution evidence.
   - Remove all temporary instrumentation immediately after confirmation.

5. **Regression Test at the Right Seam:**
   - Write an automated test at the interface or seam closest to the affected contract that reproduces the exact defect.
   - Run it and **verify it fails** before applying the fix.

6. **Minimal Root-Cause Fix & Verification:**
   - Apply the minimal change that eliminates the root cause (never swallow exceptions or patch only the visible symptom).
   - Confirm the new regression test passes and run the repository's full test suite, typechecker, and linter.
   - Scan the codebase for sibling occurrences of the same defective pattern and report them.

## Stop & Escalation Rule
If **3 consecutive hypotheses** are refuted without isolating the root cause, **halt edits**. Present a structured summary with verified facts, ruled-out hypotheses plus evidence, and the next proposed diagnostic step.
