---
name: owasp-report
description: >-
  Run a full OWASP Top 10:2025 assessment on the project in the current working
  directory: codebase analysis, all ten category skills (A01-A10) in parallel
  subagents, and a consolidated report in sast/owasp-top10-report.md organized by
  category. Resumes from existing sast/ files. Use when asked for an OWASP Top 10
  review, OWASP report, or OWASP 2025 assessment.
---

# OWASP Top 10:2025 Report

Source of the categories: https://top10.owasp.org/2025/

Assess the project in the current working directory against the OWASP Top 10:2025 and produce one report. All output goes to `sast/` at the project root. If your assistant namespaces plugin skills (Claude Code: `sast:owasp-a01-broken-access-control`), use the namespaced name and pass it to each subagent.

---

## Step 1: Codebase analysis

If `sast/architecture.md` does not exist, run `sast-analysis` in-session. Wait for it to finish.

Then run `sast-memory` in-session (Steps 1-6): it compares with earlier runs, asks the user what to analyze and says what to add to each subagent's instruction. Skip it only if it already ran in this session for this run.

## Step 2: Category checks (parallel)

Skip any category whose results file already exists. Start **one subagent per remaining category, all in parallel**, with this instruction:

> Read `sast/architecture.md` for context, then run the named OWASP skill. Write its findings to its results file. If `sast/*-results.md` files from the other SAST skills exist, they are inputs the skill imports; do not run those skills. Clean up intermediate files when done.

| Skill | Results file |
|---|---|
| owasp-a01-broken-access-control | `sast/owasp-a01-results.md` |
| owasp-a02-security-misconfiguration | `sast/owasp-a02-results.md` |
| owasp-a03-software-supply-chain-failures | `sast/owasp-a03-results.md` |
| owasp-a04-cryptographic-failures | `sast/owasp-a04-results.md` |
| owasp-a05-injection | `sast/owasp-a05-results.md` |
| owasp-a06-insecure-design | `sast/owasp-a06-results.md` |
| owasp-a07-authentication-failures | `sast/owasp-a07-results.md` |
| owasp-a08-software-data-integrity-failures | `sast/owasp-a08-results.md` |
| owasp-a09-logging-alerting-failures | `sast/owasp-a09-results.md` |
| owasp-a10-mishandling-exceptional-conditions | `sast/owasp-a10-results.md` |

Wait for all subagents to finish.

## Step 3: Write `sast/owasp-top10-report.md`

Skip if it already exists. Perform in-session. Read the ten `sast/owasp-aNN-results.md` files and `sast/architecture.md` (project name, context).

Include `[VULNERABLE]` and `[LIKELY VULNERABLE]` findings in the body; count `[NOT VULNERABLE]` and `[NEEDS MANUAL REVIEW]` only in the summary.

**Severity** — assign Critical / High / Medium / Low per finding, adjusting for context (data sensitivity, exposure, auth required). Baselines:

| Finding | Default |
|---|---|
| RCE, unsafe deserialization, SSTI, SQLi on auth, JWT alg confusion/none, webshell upload, hardcoded production keys/credentials with real access | Critical |
| Auth bypass, missing authorization on sensitive functions, SQLi/XXE/SSRF with impact, stored XSS, IDOR on PII/financial data, plaintext/weak password storage, known-exploited vulnerable dependency (e.g. RCE CVE), CI/CD secret exposure | High |
| Reflected/DOM XSS, weak session handling, missing MFA/rate limits on login, weak crypto on sensitive data, fail-open on non-critical paths, business-logic flaws, CSRF, misconfigured CORS/cookies | Medium |
| Missing headers, verbose errors, insufficient logging, unpinned dependencies, minor misconfig | Low |

Rank within a severity by confidentiality impact (user data, credentials, system internals first).

**Format** (exactly, plus the `sast-memory` report rules when there is history):

```markdown
# OWASP Top 10:2025 Assessment Report

**Project**: [name]
**Generated**: [date]
**Standard**: OWASP Top 10:2025 (https://top10.owasp.org/2025/)

## Executive Summary

| Severity | Count |
|---|---|
| Critical | N |
| High | N |
| Medium | N |
| Low | N |
| **Total** | **N** |

## Category Overview

| ID | Category | Status | Findings | Manual review |
|---|---|---|---|---|
| A01 | Broken Access Control | Findings / Clean / N/A | N | N |
| ... one row per A01-A10 ... |

Status: `Findings` if any confirmed, `Clean` if checked with none, `N/A` if the results file says nothing applied.

## Top Risks
[3-5 bullets: the highest-severity findings in plain language, with the category ID]

## Findings by Category

### A01:2025 Broken Access Control
[For each confirmed finding, highest severity first:]
#### [Severity] Title — `file/endpoint`
- **CWE**: ...
- **Issue / Impact / Proof / Remediation / Dynamic Test**: copied and tightened from the results file

[Repeat for A02..A10; for a clean category write one line: "No confirmed findings. Checked: ..."]

## Needs Manual Review
[Items from all categories with category ID and why they need runtime/ops verification]

## Scope Notes
[Categories or checks not statically verifiable (e.g. A09 alerting in production, A03 CVE lookups against live databases) and recommended tooling: SCA/SBOM, DAST, cloud config scanners]
```

**Runs with history** (findings carry a `**Status**` line): also apply the report rules in Step 7 of the `sast-memory` skill, on top of the format above.

## Step 4: Wrap up

Once the report is written, archive this run in a folder named with the current date and time, so earlier reports are never overwritten and the next run starts fresh. Run at the project root:

```bash
run="sast/$(date +%Y%m%d-%H%M%S)" && mkdir -p "$run" && mv sast/owasp-top10-report.md sast/owasp-a*-results.md $(ls sast/manifest.txt 2>/dev/null) "$run"/ && cp sast/architecture.md "$run"/
```

Tell the user where the report is (`sast/<YYYYMMDD-HHMMSS>/owasp-top10-report.md`) with the severity counts and the categories that had findings. Make sure `sast/` is in `.gitignore` (the analysis step may have been skipped on a resumed run): `grep -qxE '/?sast/?' .gitignore 2>/dev/null || { [ -z "$(tail -c1 .gitignore 2>/dev/null)" ] || echo >> .gitignore; echo 'sast/' >> .gitignore; }`

Finally, run Step 8 of `sast-memory` (decisions).
