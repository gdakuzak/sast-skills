---
name: owasp-a01-broken-access-control
description: >-
  OWASP Top 10:2025 A01 Broken Access Control. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a01-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A01 or Broken Access Control.
---

# OWASP A01:2025 — Broken Access Control

Source: https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a01-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Access control stops users acting outside their intended permissions. It only works when enforced in trusted server-side code, where the attacker cannot change the check or its metadata.

## What to look for

- Missing deny-by-default: routes, handlers or functions with no authorization check unless explicitly public
- IDOR / user-controlled keys: object fetched by request id without ownership or tenant scoping (CWE-639, 566)
- Missing authorization on POST/PUT/PATCH/DELETE while GET is protected
- Vertical privilege escalation: admin/privileged functions reachable by normal or anonymous users; role taken from client input
- Client-side-only enforcement (checks only in front-end JS or hidden UI)
- Forced browsing to authenticated/admin pages (CWE-425); unprotected alternate paths (CWE-424)
- Metadata tampering: JWT/cookie/hidden-field trusted without verification; JWTs never invalidated on logout; long-lived JWTs without refresh/revocation
- CORS: wildcard or reflected origins with credentials; permissive allow-lists
- CSRF: state-changing endpoints without anti-CSRF token or SameSite protection (CWE-352, 1275)
- SSRF (CWE-918), path traversal (CWE-22/23/36/59/61) and open redirect (CWE-601)
- Exposure: directory listing, .git/backup files or sensitive files under web root (CWE-219, 538, 548, 552), sensitive data in source/comments (CWE-540, 615)
- Insecure/incorrect file permissions or temp files (CWE-276, 732, 377, 379); exposed dangerous methods (CWE-749)
- No rate limiting on API/controller access; no logging of access-control failures

Mapped CWEs: 22, 23, 36, 59, 61, 65, 200, 201, 219, 276, 281, 282, 283, 284, 285, 352, 359, 377, 379, 402, 424, 425, 441, 497, 538, 540, 548, 552, 566, 601, 615, 639, 668, 732, 749, 862, 863, 918, 922, 1275 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-idor, sast-missingauth, sast-pathtraversal, sast-ssrf, sast-jwt. If any of `sast/idor-results.md`, `sast/missingauth-results.md`, `sast/pathtraversal-results.md`, `sast/ssrf-results.md`, `sast/jwt-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a01-results.md`

```markdown
# OWASP A01:2025 Broken Access Control Results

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
