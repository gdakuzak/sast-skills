---
name: sast-memory
description: >-
  Memory shared by sast-scan and owasp-report: compare with earlier archived runs
  in sast/, ask whether to analyze everything or only what changed, use the
  graphify code graph to find impact, mark findings as new, persisting,
  regression or fixed, and remember the user's decisions. Called by those two
  orchestrators after sast-analysis; not meant to be run on its own.
---

# Scan memory

The memory is local to this machine: the archived run folders (`sast/YYYYMMDD-HHMMSS/`) and `sast/decisions.md`. SAST and OWASP runs share it. Run everything at the project root and talk to the user in their language.

**Non-interactive run** (nobody can answer: CI, `claude -p`, scheduled): do a full analysis, ask nothing, install nothing, record no decisions.

## Step 1: Import reports from older versions

A `sast/final-report.md` or `sast/owasp-top10-report.md` lying directly in `sast/` comes from a version without history. For each one, move it and its results files into a folder dated by the report:

```bash
for r in sast/final-report.md sast/owasp-top10-report.md; do
  [ -f "$r" ] || continue
  d="sast/$(date -r "$r" +%Y%m%d-%H%M%S)"; mkdir -p "$d"
  if [ "${r##*/}" = final-report.md ]; then find sast -maxdepth 1 -name '*-results.md' ! -name 'owasp-*' -exec mv {} "$d"/ \; ; else find sast -maxdepth 1 -name 'owasp-a*-results.md' -exec mv {} "$d"/ \; ; fi
  mv "$r" "$d"/
done
```

Imported folders have no `manifest.txt`: their findings count as history, but they cannot be the baseline for "only what changed".

## Step 2: Record what this run analyzes

If `sast/manifest.txt` already exists (interrupted run), keep it.

```bash
[ -f sast/manifest.txt ] || { git ls-files -co --exclude-standard 2>/dev/null || find . \( -name .git -o -name node_modules -o -name vendor \) -prune -o -type f -print | sed 's|^\./||'; } | grep -vE '^(sast|graphify-out)/' | tr '\n' '\0' | xargs -0 sha1sum 2>/dev/null | LC_ALL=C sort > sast/manifest.txt
```

## Step 3: Read the history

```bash
ls -d sast/????????-??????/ 2>/dev/null | sort -r
```

- **Previous results** of a check = the newest copy of its results file in those folders. Its **baseline** = that folder, if it has a `manifest.txt`.
- Files changed since a baseline `<dir>`:

```bash
LC_ALL=C comm -3 "<dir>manifest.txt" sast/manifest.txt | sed -E 's/^\t?[0-9a-f]+  //' | sort -u
```

No folders: this is the first run. Do a full analysis without asking and skip to Step 5.

## Step 4: Ask what to analyze

Tell the user the date of the last run and how many files changed, then ask:

- Something changed: **full analysis** or **only what changed**. If more than a third of the files changed, recommend the full analysis; the user still chooses.
- Nothing changed: **full analysis** or **show the last report**. For the last report, give its path, run `rm sast/manifest.txt` and stop the whole scan.

"Only what changed" needs a baseline. A check without one (never run, or only imported) is analyzed in full; say which ones.

## Step 5: Code graph

The graph is used for impact and to read less code in both kinds of analysis. If `graphify` is not installed, ask whether to install it (`uv tool install graphifyy`, or `pipx install graphifyy`). If the user declines, or the run is non-interactive, continue without it and search imports and calls instead.

With graphify (add `graphify-out/` to `.gitignore` if it is not there):

```bash
graphify affected "path/to/changed_file" --depth 3   # each changed file, BEFORE updating: the old graph still knows deleted code
graphify update .                                     # AST only, no LLM; also builds the first graph
graphify affected "path/to/changed_file" --depth 3   # again, for new callers
```

On `No unique node match`, search for the files that import or call that one.

**Scope** (only what changed) = changed files + what they affect. The graph sees static links only: if a change touches middleware, auth, routing, DI, security config or anything applied globally, add every entry point it applies to.

Update `sast/architecture.md` if the changes add or remove entry points, roles or integrations.

## Step 6: Instruction for each check

Every check still runs, A03 always in full (new CVEs appear without code changes). Append to each subagent's instruction:

> If `graphify-out/graph.json` exists, use `graphify query`, `affected` and `path` to locate code before reading files.

When there is history, also append:

> Analyze: <all files | only these files: scope>. Previous results: <paths, or none>. Read them and `sast/decisions.md`. Re-verify every previous finding whose file or code path you are analyzing, including those under `## Fixed`; never mark one fixed just because this search did not surface it. After the skill finishes (even if it stopped early with zero candidates), merge into its results file, matching findings by file, endpoint and flaw, also against the other previous SAST and OWASP results:
> - outside the analyzed files: copy unchanged, `**Status**: Persisting (not re-analyzed)`
> - re-verified and still exploitable: `**Status**: Persisting`
> - listed as fixed and exploitable again: `**Status**: REGRESSION`
> - never seen before: `**Status**: New`
> - no longer exploitable: move to `## Fixed` (title, file, date). Keep earlier entries of that section so a return is detected.
> - with an entry in `sast/decisions.md`: if its code did not change since that run, apply it (`**Decision**: false positive | accepted risk | manual review`, plus the reason). If it changed or something that affects it did, re-analyze and, if still there, list it normally with `**Previous decision**: ... (confirm)`.

## Step 7: Report rules

When there is history, the report is a complete picture of the open findings, and also:

- header: `**Analysis**: full` or `only what changed (N files)`, and `**Compared with**: <folders>`
- each finding keeps its status; `REGRESSION` first
- `## Fixed Since Previous Run`
- `## Accepted Risks`, not counted in the severity totals; false positives only as a count
- `## History`: one row per earlier run (date, report type, Critical, High, Medium, Low), from each report's Executive Summary

## Step 8: Decisions (after the report, interactive only)

Ask whether the user wants to mark any finding as false positive, accepted risk, or record the outcome of a manual review. Append each to `sast/decisions.md` (create it if needed; never archive it):

```markdown
## <finding title>
- **File / endpoint**: ...
- **Check**: sast-sqli | owasp-a01 | ...
- **Decision**: false positive | accepted risk | manual review: <outcome>
- **Reason**: ...
- **Date**: YYYY-MM-DD
- **Run**: sast/YYYYMMDD-HHMMSS/
```

The user may also ask for this later in chat.
