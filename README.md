# LLM SAST Skills

A collection of agent skills that turn your LLM coding assistant into a fully functional SAST scanner to find vulnerabilities in your codebase. Works natively with Claude Code, Codex, Opencode, Cursor and any other assistant that supports agent skills. No third-party tools required.

The main goal of this project is to find as many vulnerabilities as possible at the lowest possible cost.

![Process in Claude Code](demo.gif)

## How It Works

The `sast-scan` skill (Claude Code plugin) or `AGENTS.md` (Opencode and other IDEs) orchestrates the entire assessment workflow automatically. The assessment runs in three steps:

1. **Codebase Analysis** -- The `sast-analysis` skill maps the technology stack, architecture, entry points, data flows, and trust boundaries. It writes its findings to `sast/architecture.md`.

2. **Vulnerability Detection (parallel)** -- All 14 vulnerability detection skills run in parallel as subagents. Each skill follows a two-phase approach: first a recon/discovery phase to find candidate sections, then a verification phase to confirm exploitability. Results are written to `sast/*-results.md`.

3. **Report Generation** -- The `sast-report` skill consolidates all findings into a single `sast/final-report.md`, ranked by severity with full remediation guidance and dynamic test instructions.

## What It Detects

| Skill | Vulnerability Class |
|---|---|
| sast-analysis | Codebase reconnaissance, architecture mapping, threat modeling |
| sast-sqli | SQL Injection |
| sast-graphql | GraphQL injection |
| sast-xss | Cross-Site Scripting (XSS) |
| sast-rce | Remote Code Execution (command injection, eval, unsafe deserialization) |
| sast-ssrf | Server-Side Request Forgery |
| sast-idor | Insecure Direct Object Reference |
| sast-xxe | XML External Entity |
| sast-ssti | Server-Side Template Injection |
| sast-jwt | Insecure JWT implementations |
| sast-missingauth | Missing authentication and broken function-level authorization |
| sast-pathtraversal | Path / directory traversal |
| sast-fileupload | Insecure file upload |
| sast-businesslogic | Business logic flaws (price manipulation, workflow bypass, race conditions, etc.) |
| sast-report | Consolidated final report ranked by severity |


## OWASP Top 10:2025

One skill per category from https://top10.owasp.org/2025/, plus `owasp-report`, which runs all ten in parallel and writes `sast/owasp-top10-report.md` organized by category. Where a category overlaps an existing `sast-*` check, its results are imported instead of re-scanned.

| Skill | Category |
|---|---|
| owasp-a01-broken-access-control | A01 Broken Access Control |
| owasp-a02-security-misconfiguration | A02 Security Misconfiguration |
| owasp-a03-software-supply-chain-failures | A03 Software Supply Chain Failures |
| owasp-a04-cryptographic-failures | A04 Cryptographic Failures |
| owasp-a05-injection | A05 Injection |
| owasp-a06-insecure-design | A06 Insecure Design |
| owasp-a07-authentication-failures | A07 Authentication Failures |
| owasp-a08-software-data-integrity-failures | A08 Software or Data Integrity Failures |
| owasp-a09-logging-alerting-failures | A09 Security Logging and Alerting Failures |
| owasp-a10-mishandling-exceptional-conditions | A10 Mishandling of Exceptional Conditions |
| owasp-report | Runs A01-A10 and consolidates the report |

Run with `/sast:owasp-report`.

## Installation

### Claude Code (plugin, recommended)

Install once, then run it from inside any project — no copying needed:

```bash
/plugin marketplace add gdakuzak/sast-skills      # or a local path to this repo
/plugin install sast@sast-skills
```

Then, in the project you want to assess:

> /sast:sast-scan

or just ask "Run vulnerability scan". Individual checks can be run on their own too (e.g. `/sast:sast-sqli`), after `/sast:sast-analysis`.

An interrupted run resumes where it stopped (steps whose output file already exists are skipped). A finished run is archived in its own date/time folder.

`sast-scan` and `owasp-report` share a local memory of those runs (`sast-memory`). When there is an earlier run they ask whether to do a **full analysis** or analyze **only what changed** (changed files and the code they impact; dependencies are always re-checked by `owasp-report`). The report marks each finding as new, persisting, regression or fixed, and after it you can mark false positives, accepted risks and manual reviews, which are remembered in `sast/decisions.md`. Without anyone to answer (CI) the analysis is full.

Impact and code navigation use [graphify](https://pypi.org/project/graphifyy/) (`graphify-out/`, AST only, no LLM); you are asked before it is installed, and without it the skills search imports and calls. Static analysis misses dynamic links, so run a full analysis before releases.

### Codex

```bash
codex plugin marketplace add gdakuzak/sast-skills
codex plugin add sast@sast-skills
```

Then, inside your project, run `codex` and ask "Run vulnerability scan" (or invoke the `sast-scan` skill).

### Cursor

```bash
git clone https://github.com/gdakuzak/sast-skills ~/.cursor/plugins/local/sast
```

Run **Developer: Reload Window**, then in your project ask "Run vulnerability scan". For the CLI: `cursor-agent --plugin-dir ~/.cursor/plugins/local/sast`.

### Other assistants (Opencode...)

Copy your project into the `sast-files` folder, then open `sast-files` as your workspace. `AGENTS.md` orchestrates the workflow using the skills in `sast-files/.agents/skills`.

```bash
cp -r /path/to/your/project sast-files/
```

> **Note:** If your project already contains an `AGENTS.md` file, remove it before running the assessment.

Then ask "Run vulnerability scan".

## Update

| Assistant | Command |
|---|---|
| Claude Code | `claude plugin marketplace update sast-skills && claude plugin update sast@sast-skills`, then restart |
| Cursor | `git -C ~/.cursor/plugins/local/sast pull`, then **Developer: Reload Window** |
| Codex | See `codex plugin --help`; re-running `codex plugin add sast@sast-skills` also works |

> **Maintainers:** bump `version` in `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and `.cursor-plugin/plugin.json` on every release, otherwise clients won't see the update.

## Output

All output is written to a `sast/` folder in your project root. When a report is finished, it is moved with its results files (plus a copy of `architecture.md`) into `sast/YYYYMMDD-HHMMSS/`:

| File | Description |
|---|---|
| `sast/architecture.md` | Technology stack, architecture, entry points, data flows |
| `sast/*-results.md` | Per-vulnerability-class findings with proof and remediation |
| `sast/<YYYYMMDD-HHMMSS>/final-report.md` | Consolidated report ranked by severity |
| `sast/<YYYYMMDD-HHMMSS>/owasp-top10-report.md` | OWASP Top 10:2025 report (from `owasp-report`) |
| `sast/decisions.md` | Your false positives, accepted risks and manual reviews |

## Releases

Current version: **v1.2.0**. See [GitHub Releases](https://github.com/gdakuzak/sast-skills/releases) for all versions. Versioning follows [SemVer](https://semver.org/).

## Changelog

### v1.2.0

- Each finished report is archived in `sast/YYYYMMDD-HHMMSS/`
- Added `sast-memory`: `sast-scan` and `owasp-report` compare with earlier runs, offer to analyze only what changed, flag regressions and remember your decisions
- Optional graphify code graph for impact analysis and navigation
- The skills add `sast/` to the analyzed project's `.gitignore`
- Fixed: `sast-report` now includes the hardcoded secrets results

### v1.1.0

- Added OWASP Top 10:2025 skills (`owasp-a01-*` to `owasp-a10-*`) and `owasp-report`, which runs all ten and writes `sast/owasp-top10-report.md`

### v1.0.1

- README: synced the project goal statement from upstream
- README: added Releases, Changelog and Credits sections

### v1.0.0

Changes compared to the upstream project:

- Packaged the skills as a Claude Code plugin (`.claude-plugin`), installable via `/plugin marketplace add`
- Added Codex (`.codex-plugin`) and Cursor (`.cursor-plugin`) plugin manifests
- Moved the skills from `sast-files/.claude/skills` to `skills/`; the `CLAUDE.md` orchestrator became the `sast-scan` skill
- Updated the installation and update instructions for each assistant

## Credits

This is a fork of [utkusen/sast-skills](https://github.com/utkusen/sast-skills) by [Utku Sen](https://github.com/utkusen), licensed under MIT. All vulnerability detection skills come from the original project.
