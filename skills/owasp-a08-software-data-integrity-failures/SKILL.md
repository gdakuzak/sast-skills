---
name: owasp-a08-software-data-integrity-failures
description: >-
  OWASP Top 10:2025 A08 Software or Data Integrity Failures. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a08-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A08 or Software or Data Integrity Failures.
---

# OWASP A08:2025 — Software or Data Integrity Failures

Source: https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a08-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Code and infrastructure fail to protect against untrusted code or data being treated as trusted: unverified plugins, CDN content, updates and CI/CD artifacts, and insecure deserialization. This sits one level below A03.

## What to look for

- Deserialization of untrusted data: Java ObjectInputStream/XStream/Jackson default typing, Python pickle/yaml.load/marshal, PHP unserialize, .NET BinaryFormatter, Ruby Marshal/YAML.load, Node node-serialize (CWE-502); serialized state in cookies or client-visible fields without signature/MAC (e.g. base64 'rO0')
- Mass assignment / object attribute injection (CWE-915)
- Third-party scripts/styles from CDNs without Subresource Integrity; remote includes from untrusted sources (CWE-829, 830)
- Code or updates downloaded and executed without signature/checksum verification, auto-update without integrity check (CWE-494, 345, 353)
- Untrusted or uncontrolled search path: PATH, DLL/library search, working-directory loading (CWE-426, 427)
- Cookies or client-side data relied on in security decisions without validation/integrity (CWE-565, 784); cookies scoped too broadly to leak to third-party hosts/subdomains
- CI/CD that pulls artifacts from untrusted places or lacks review/segregation for code and config changes; unsigned artifacts
- Plugin/module loading from user-controlled or unverified locations
- Embedded malicious or suspicious code (CWE-506, 509); Android exported components (CWE-926)

Mapped CWEs: 345, 353, 426, 427, 494, 502, 506, 509, 565, 784, 829, 830, 915, 926 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-rce (unsafe deserialization). If any of `sast/rce-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a08-results.md`

```markdown
# OWASP A08:2025 Software or Data Integrity Failures Results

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
