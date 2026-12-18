---
name: owasp-a02-security-misconfiguration
description: >-
  OWASP Top 10:2025 A02 Security Misconfiguration. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a02-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A02 or Security Misconfiguration.
---

# OWASP A02:2025 — Security Misconfiguration

Source: https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a02-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

A system, application or cloud service is set up insecurely: missing hardening, unnecessary features, default accounts, verbose errors, insecure framework settings or missing security headers.

## What to look for

- Debug/dev mode or active debug code enabled in production configs (DEBUG=true, ASP.NET debug builds, Flask/Django/Rails/Spring actuator or devtools exposed) (CWE-489, 11, 215)
- Default accounts/passwords, sample apps, admin consoles, unused ports/services/pages/test frameworks left enabled
- Verbose errors or stack traces returned to clients; no central error handler
- Missing or insecure security headers (CSP, HSTS, X-Content-Type-Options, frame protections); permissive CORS/cross-domain policy (CWE-942)
- Cookies without Secure/HttpOnly/SameSite, or sensitive data in cookies (CWE-614, 1004, 315)
- XML parsers with external entities or entity expansion enabled (CWE-611, 776)
- Passwords/secrets in config files or env exposure (CWE-13, 260, 526, 547); hardcoded security-relevant constants
- Framework/server/database settings left at insecure values (Struts, Spring, ASP.NET model validation CWE-1174, J2EE CWE-5)
- Cloud/IaC/container misconfig: public buckets, 0.0.0.0/0 security groups, privileged containers, root users, wildcard IAM, directory listing on
- Dev/QA/prod configured differently or sharing credentials; static long-lived keys instead of federation/short-lived credentials

Mapped CWEs: 5, 11, 13, 15, 16, 260, 315, 489, 526, 547, 611, 614, 776, 942, 1004, 1174 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-xxe, sast-hardcodedsecrets. If any of `sast/xxe-results.md`, `sast/hardcodedsecrets-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a02-results.md`

```markdown
# OWASP A02:2025 Security Misconfiguration Results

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
