# 49351

Minimal reproduction for [renovatebot/renovate#49351](https://github.com/renovatebot/renovate/pull/49351).

## Current behavior

When Renovate fetches changelogs for an update spanning many releases of a package with a large `CHANGELOG.md` (`aws-cdk-lib` `2.180.0` -> `2.280.1`, whose repository `aws/aws-cdk` has a ~1.1 MB `CHANGELOG.md`), `getReleaseNotesMd()` re-parses the entire markdown file up to 7 times (once per heading level) on every release lookup. Because markdown parsing is synchronous, this blocks the event loop for ~90 seconds on this single dependency.

`renovate.json` sets `"fetchChangeLogs": "branch"` so `--dry-run=full` exercises the changelog lookup path without requiring write access to push a branch or open a pull request.

## Expected behavior

Each changelog file is parsed once and its sections are reused across all release lookups, cutting post-fetch changelog processing from ~92 s to ~2 s while returning the same release notes.

## Measured timings

Running against this repository with a fresh `--cache-dir` and `GITHUB_COM_TOKEN` set:

| Branch | Post-blob changelog processing | Total `Repository finished` (`durationMs`) |
| --- | --- | --- |
| `main` (`7415fee`) | 91.68 s | 106.85 s |
| PR #49351 (`fix/changelog-parse-once`) | 2.25 s | 17.50 s |

## How to reproduce

```bash
RENOVATE_TOKEN="$(gh auth token)" \
GITHUB_COM_TOKEN="$(gh auth token)" \
LOG_LEVEL=debug \
node lib/renovate.ts --dry-run=full --cache-dir="$(mktemp -d)" markshields-tl/renovate-repro-49351
```

Compare `main` against PR #49351 using a fresh cache directory for each run.

## Link to the Renovate PR

https://github.com/renovatebot/renovate/pull/49351
