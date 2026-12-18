---
name: owasp-a06-insecure-design
description: >-
  OWASP Top 10:2025 A06 Insecure Design. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a06-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A06 or Insecure Design.
---

# OWASP A06:2025 — Insecure Design

Source: https://top10.owasp.org/2025/A06_2025-Insecure_Design/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a06-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Missing or ineffective control design. A perfect implementation cannot fix a design where the needed control was never created; examples are business-logic flaws, missing threat modeling and absent secure-design patterns.

## What to look for

- Business-logic flaws: price/quantity/discount manipulation, workflow step skipping (CWE-841), unlimited coupons/rewards, no business limits in domain models, race conditions / double-spend (CWE-362)
- Client-side enforcement of server-side rules; trusting hidden fields or assumed-immutable parameters (CWE-602, 472, 642, 807, 454)
- No interaction-frequency control: missing rate limiting, anti-automation or bot protection on sensitive flows (login, signup, checkout, high-demand purchases) (CWE-799)
- Unsafe credential recovery (security questions / knowledge-based answers), unprotected or cleartext credential storage (CWE-256, 522, 311, 312, 313, 316)
- Privilege design: incorrect privilege assignment or management, no tenant segregation, weak compartmentalization (CWE-266, 269, 286, 653)
- Trust boundary violations (CWE-501); no plausibility checks between tiers; excessive attack surface (CWE-1125)
- Unrestricted upload of dangerous file types; reliance on file name/extension (CWE-434, 646)
- Sensitive data in GET query strings, persistent cookies or browser cache (CWE-598, 539, 525)
- Clickjacking / UI redress and window.opener links (CWE-1021, 1022, 451); request smuggling interpretation conflicts (CWE-444, 436)
- Security through obscurity, violation of secure design principles (CWE-656, 657, 693)
- No tests for misuse cases of critical flows

Mapped CWEs: 73, 183, 256, 266, 269, 286, 311, 312, 313, 316, 362, 382, 419, 434, 436, 444, 451, 454, 472, 501, 522, 525, 539, 598, 602, 628, 642, 646, 653, 656, 657, 676, 693, 799, 807, 841, 1021, 1022, 1125 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-businesslogic, sast-fileupload. If any of `sast/businesslogic-results.md`, `sast/fileupload-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a06-results.md`

```markdown
# OWASP A06:2025 Insecure Design Results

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
