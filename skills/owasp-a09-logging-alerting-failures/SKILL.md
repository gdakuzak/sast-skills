---
name: owasp-a09-logging-alerting-failures
description: >-
  OWASP Top 10:2025 A09 Security Logging and Alerting Failures. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a09-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A09 or Security Logging and Alerting Failures.
---

# OWASP A09:2025 — Security Logging and Alerting Failures

Source: https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a09-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Without logging and monitoring attacks go undetected; without alerting, incident response is slow and ineffective.

## What to look for

- Auditable events not logged: logins and failed logins, access-control failures, server-side input-validation failures, high-value transactions, admin actions, security-control successes/failures (CWE-778, 223, 221)
- Log entries lacking context (user, source IP, timestamp, outcome) or unparseable format
- Log injection: user input written to logs without encoding/neutralization of CR/LF and control chars (CWE-117)
- Sensitive data in logs: passwords, tokens, session ids, card numbers, PII/PHI (CWE-532)
- Log integrity: logs only local, no backup/shipping, writable/deletable by app, no append-only audit trail for transactions
- No alerting/monitoring hooks: no thresholds, escalation, or integration (SIEM/ELK/observability); no honeytokens; no playbooks documented
- Errors and exceptions swallowed without logging (see A10)
- Logs exposed to users or attackers (log viewer endpoints, logs under web root, logs in error responses)
- Insufficient retention for forensics

Mapped CWEs: 117, 221, 223, 532, 778 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: none (static review only; runtime alerting needs ops-side verification).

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

## Output format — write to `sast/owasp-a09-results.md`

```markdown
# OWASP A09:2025 Security Logging and Alerting Failures Results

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
