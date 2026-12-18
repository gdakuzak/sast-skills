---
name: owasp-a07-authentication-failures
description: >-
  OWASP Top 10:2025 A07 Authentication Failures. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a07-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A07 or Authentication Failures.
---

# OWASP A07:2025 — Authentication Failures

Source: https://top10.owasp.org/2025/A07_2025-Authentication_Failures/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a07-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

The system can be tricked into treating an invalid or incorrect user as legitimate: weak or missing credential, MFA or session handling.

## What to look for

- No protection against credential stuffing, password spraying or brute force (no rate limit / lockout / progressive delay, no logging of failures) (CWE-307)
- Default, weak, empty or hardcoded credentials (CWE-258, 259, 798, 1391, 1392, 1393); weak password policy or allowing breached/top-10,000 passwords; forced periodic rotation (CWE-521)
- Passwords stored plaintext, reversibly encrypted or weakly hashed (see A04)
- Missing or bypassable MFA; single-factor only for sensitive actions; weak MFA fallbacks (CWE-308, 309)
- Weak credential recovery: security questions, guessable/long-lived/reusable reset tokens, unverified password change, account enumeration via differing messages (CWE-640, 620)
- Session handling: session id in URL/hidden field, not regenerated after login (fixation CWE-384), no logout invalidation, missing idle/absolute timeout (CWE-613), SSO tokens not invalidated
- Authentication bypass: alternate path/channel, spoofable identity (IP, Referer, headers, reverse DNS), assumed-immutable data, missing critical step, incorrect algorithm (CWE-287, 288-291, 293, 294, 302-306, 346, 350, 940, 941)
- Improper certificate/host validation (CWE-295, 297-300)
- Credential audience/scope not checked: JWT aud, iss, scopes, exp (CWE-1390)
- Home-grown authentication instead of a well-tested library/identity provider

Mapped CWEs: 258, 259, 287, 288, 289, 290, 291, 293, 294, 295, 297, 298, 299, 300, 302, 303, 304, 305, 306, 307, 308, 309, 346, 350, 384, 521, 613, 620, 640, 798, 940, 941, 1390, 1391, 1392, 1393 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-jwt, sast-missingauth, sast-hardcodedsecrets. If any of `sast/jwt-results.md`, `sast/missingauth-results.md`, `sast/hardcodedsecrets-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a07-results.md`

```markdown
# OWASP A07:2025 Authentication Failures Results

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
