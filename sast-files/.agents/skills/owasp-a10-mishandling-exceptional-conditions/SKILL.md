---
name: owasp-a10-mishandling-exceptional-conditions
description: >-
  OWASP Top 10:2025 A10 Mishandling of Exceptional Conditions. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a10-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A10 or Mishandling of Exceptional Conditions.
---

# OWASP A10:2025 — Mishandling of Exceptional Conditions

Source: https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a10-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

The program fails to prevent, detect or respond to unusual situations, causing crashes, fail-open behavior, inconsistent state or information leaks. This is a new category in 2025.

## What to look for

- Fail-open: auth/authorization/validation code that grants or continues on exception or error (try/catch that returns true/allows, default case that permits) (CWE-636)
- Empty or swallowed catch blocks, generic catches, unchecked return values or error codes, unexpected status codes ignored (CWE-390, 391, 396, 397, 252, 394, 703, 754, 755)
- Uncaught exceptions and no global exception handler; missing custom error pages (CWE-248, 756)
- Sensitive info in error messages or debug output: stack traces, SQL errors, paths, versions (CWE-209, 215, 550)
- Multi-step operations (payments, transfers, inventory, state machines) without transactional rollback on failure; partial recovery instead of fail-closed (CWE-460)
- Resource cleanup not performed on exceptions: files, connections, locks, memory (resource exhaustion DoS)
- Missing/extra parameter handling, null dereference, divide-by-zero, switch without default/break, array index validation (CWE-234, 235, 476, 369, 478, 484)
- Improper handling of insufficient privileges/permissions (CWE-274, 280)
- No rate limits, quotas, timeouts or throttling on paths that can fail repeatedly; unlimited retries
- Error handling inconsistent: no centralized handler, no logging/alerting of repeated errors

Mapped CWEs: 209, 215, 234, 235, 248, 252, 274, 280, 369, 390, 391, 394, 396, 397, 460, 476, 478, 484, 550, 636, 703, 754, 755, 756 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-businesslogic (race conditions, transaction abuse). If any of `sast/businesslogic-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

## Method

1. Read `sast/architecture.md`; pick only checks that fit the stack (skip what the technology cannot have).
2. Import relevant prior results as described above.
3. Search the code, config, IaC and CI files for each check in the list. Collect candidates with file and lines.
4. Verify each candidate: trace the real flow (entry point → sink/decision), look for a mitigation that neutralizes it (framework default, middleware, validation, policy), and decide.
5. Prefer fewer, well-evidenced findings. If something cannot be confirmed statically, mark it `[NEEDS MANUAL REVIEW]` rather than guessing.
6. Do not modify project code. Remove any scratch files when done.

## Classification

- `[VULNERABLE]` — confirmed exploitable or clearly insecure, no effective mitigation
- `[LIKELY VULNERABLE]` — insecure pattern, mitigation incomplete or unverifiable
- `[NOT VULNERABLE]` — candidate examined and safe (one line why)
- `[NEEDS MANUAL REVIEW]` — depends on runtime/ops/config not visible in the repo

## Output format — write to `sast/owasp-a10-results.md`

```markdown
# OWASP A10:2025 Mishandling of Exceptional Conditions Results

## Summary
Checked: [list of checks that applied to this stack]. Not applicable: [list].
Counts: VULNERABLE N, LIKELY VULNERABLE N, NOT VULNERABLE N, NEEDS MANUAL REVIEW N.

## Findings

### [VULNERABLE] Short title
- **File**: `path/to/file.ext` (lines X-Y)
- **CWE**: CWE-NNN
- **Source**: this skill | sast-<skill> (if imported)
- **Issue**: what is wrong
- **Impact**: what an attacker gains
- **Proof**: the code path / config that shows it
- **Remediation**: specific fix
- **Dynamic Test**: curl or step-by-step to confirm on the running app (use placeholders for tokens/ids); omit for config/dependency findings that cannot be tested dynamically

### [LIKELY VULNERABLE] ...
### [NOT VULNERABLE] ... (one line each)
### [NEEDS MANUAL REVIEW] ...
```

If nothing is found, still write the file with the Summary and "No findings."
