---
name: owasp-a04-cryptographic-failures
description: >-
  OWASP Top 10:2025 A04 Cryptographic Failures. Reviews the codebase for this category (single pass: find, verify, classify) and writes findings to sast/owasp-a04-results.md. Requires sast/architecture.md (run sast-analysis first). Use when asked to check OWASP A04 or Cryptographic Failures.
---

# OWASP A04:2025 — Cryptographic Failures

Source: https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/

You are checking one OWASP Top 10:2025 category against the codebase in the current working directory. All output goes to `sast/owasp-a04-results.md`.

**Prerequisite**: `sast/architecture.md` must exist (run `sast-analysis` first). Read it for stack, entry points and trust boundaries.

---

## What this category is

Missing, weak or misused cryptography, or poorly managed keys, exposes sensitive data in transit or at rest.

## What to look for

- Cleartext transmission: http:// endpoints, TLS disabled or verification off (verify=False, rejectUnauthorized:false, InsecureSkipVerify), TLS < 1.2, CBC suites, no HSTS, FTP/STARTTLS for sensitive data (CWE-319, 523, 296, 295)
- Sensitive data at rest unencrypted (PII, health, card data, tokens), or kept longer than needed
- Password storage: plaintext, reversible encryption, MD5/SHA1/SHA256 without KDF, unsalted or predictably salted hashes, low work factor (CWE-261, 328, 759, 760, 916); acceptable: Argon2, yescrypt, scrypt, PBKDF2-HMAC-SHA-512, bcrypt with sound cost
- Broken/risky algorithms and modes: MD5, SHA1, DES/3DES, RC4, ECB, CBC without authentication, PKCS#1 v1.5 / RSA without OAEP, small keys (CWE-326, 327, 780, 1240)
- IV/nonce problems: static, reused or non-random IV/nonce (CWE-323, 329)
- Weak randomness for security values (tokens, session ids, reset codes, keys): Math.random, rand(), java.util.Random, time-seeded PRNG, fixed seeds (CWE-330, 331, 332, 334-338, 340, 342, 1241)
- Keys: hardcoded (CWE-321), committed to repo, expired keys in use (CWE-324), password used directly as key without KDF, no HSM/KMS for the most sensitive keys
- Signature verification missing or incorrect (CWE-347); algorithm downgrade during negotiation (CWE-757)
- Sensitive responses cacheable (missing Cache-Control: no-store at CDN/web/app layer)
- Error/side-channel leaks (padding oracle, non-constant-time comparison of secrets)

Mapped CWEs: 261, 296, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329, 330, 331, 332, 334, 335, 336, 337, 338, 340, 342, 347, 523, 757, 759, 760, 780, 916, 1240, 1241 (prefix `CWE-`; full names on the OWASP page).

## Existing results

Related existing checks: sast-jwt (signature/algorithm issues), sast-hardcodedsecrets (hardcoded keys). If any of `sast/jwt-results.md`, `sast/hardcodedsecrets-results.md` exist, read them first: import their `[VULNERABLE]` / `[LIKELY VULNERABLE]` findings that fall under this category (tag each "source: <skill>") and do not re-investigate those sites. Do **not** run those skills yourself; this skill covers only what they do not.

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

## Output format — write to `sast/owasp-a04-results.md`

```markdown
# OWASP A04:2025 Cryptographic Failures Results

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
