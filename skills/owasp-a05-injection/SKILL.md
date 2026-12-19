---
name: owasp-a05-injection
description: >-
  OWASP Top 10:2025 A05 Injection. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a05-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A05 or Injection.
---

# OWASP A05:2025 — Injection

Source: https://top10.owasp.org/2025/A05_2025-Injection/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a05-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Untrusted input reaches an interpreter (database, shell, browser, template/expression engine, LDAP, XPath, etc.) and parts of it are executed as commands.

## What to look for

- SQL/NoSQL/ORM/HQL injection: concatenated or formatted queries, unsafe raw ORM methods, user-controlled identifiers (table/column names must be allow-listed) (CWE-89, 564)
- OS command and argument injection (CWE-77, 78, 88)
- Code/eval injection, unsafe reflection, static code injection (CWE-94, 95, 96, 470)
- XSS: unescaped output, innerHTML/dangerouslySetInnerHTML/v-html, |safe, raw template output (CWE-79, 80, 83, 86)
- Template and Expression Language injection (SSTI, OGNL, SpEL) (CWE-917)
- LDAP, XPath, XML injection (CWE-90, 643, 91, 112); SSI (CWE-97); PHP file include (CWE-98)
- CRLF/header injection and HTTP response splitting (CWE-93, 113, 644)
- GraphQL operation documents built from user input
- Resource/process injection (CWE-99, 114, 610); weak input validation as the only defense (CWE-20, 74, 76, 116, 159)
- Absence of parameterization/escaping; stored procedures that concatenate input (EXECUTE IMMEDIATE, exec())

Mapped CWEs: 20, 74, 76, 77, 78, 79, 80, 83, 86, 88, 89, 90, 91, 93, 94, 95, 96, 97, 98, 99, 103, 104, 112, 113, 114, 115, 116, 129, 159, 470, 493, 500, 564, 610, 643, 644, 917 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-sqli, sast-xss, sast-rce, sast-ssti, sast-graphql. If any of `sast/sqli-results.md`, `sast/xss-results.md`, `sast/rce-results.md`, `sast/ssti-results.md`, `sast/graphql-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a05-results.md`

```markdown
# OWASP A05:2025 Injection Results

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
