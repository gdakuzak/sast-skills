---
name: owasp-a03-software-supply-chain-failures
description: >-
  OWASP Top 10:2025 A03 Software Supply Chain Failures. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a03-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A03 or Software Supply Chain Failures.
---

# OWASP A03:2025 — Software Supply Chain Failures

Source: https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a03-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Breakdowns or compromises in how software is built, distributed or updated, usually via vulnerable or malicious third-party code, tools or dependencies, including build systems, CI/CD and developer tooling.

## What to look for

- Dependency manifests and lockfiles (package.json/lock, requirements/poetry, pom/gradle, go.mod, Gemfile, composer, Cargo, NuGet): missing lockfile, unpinned or wildcard versions, floating tags (latest)
- Components with known vulnerabilities (CWE-1395, 1035) or end-of-life/unmaintained/deprecated ones (CWE-1104, 1329, 447): check versions against known CVEs you are confident about; mark uncertain ones for SCA tooling
- Dependencies from untrusted sources: git URLs without commit pin, custom/unauthenticated registries, typosquat-looking names, dependency-confusion exposure (internal names without scoped registry)
- Install/postinstall scripts, curl|bash installs, downloaded binaries without checksum or signature
- CI/CD weaknesses: workflows with unpinned third-party actions/orbs/images, secrets exposed to untrusted PRs (pull_request_target), overly broad tokens, no branch protection or review requirement visible in config, unsigned builds, rebuilding per environment
- Dockerfiles: unpinned or untrusted base images, running as root, secrets in layers
- IaC (Terraform/Helm/K8s) pulling unpinned modules/charts
- No SBOM/SCA/dependency-update tooling configured (Dependabot/Renovate/Dependency-Check/Dependency-Track)
- Unused dependencies that widen attack surface

Mapped CWEs: 447, 1035, 1104, 1329, 1357, 1395 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: none directly (sast-hardcodedsecrets covers secrets committed to repos). If any of `sast/hardcodedsecrets-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a03-results.md`

```markdown
# OWASP A03:2025 Software Supply Chain Failures Results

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
