# 49351

Minimal reproduction for [renovatebot/renovate#49351](https://github.com/renovatebot/renovate/pull/49351).

## Current behavior

When Renovate prepares the PR body for an update spanning many releases of a package with a large `CHANGELOG.md` (`aws-cdk-lib` `2.50.0` -> latest `2.x`, whose repository `aws/aws-cdk` has a ~1.1 MB `CHANGELOG.md`), `getReleaseNotesMd()` re-parses the entire markdown file up to 7 times (once per heading level) on every release lookup. Because markdown parsing is synchronous, this blocks the event loop for many seconds.

## Expected behavior

Each changelog file is parsed once and its sections are reused across all release lookups, reducing changelog parsing time from seconds to sub-second while returning the same release notes.

## How to reproduce

Run Renovate in dry-run mode against this repository with a GitHub token (so changelog retrieval is enabled):

```bash
RENOVATE_TOKEN="$(gh auth token)" \
GITHUB_COM_TOKEN="$(gh auth token)" \
LOG_LEVEL=debug \
node lib/renovate.ts --dry-run=full markshields-tl/renovate-repro-49351
```

Compare `main` against PR #49351 with a fresh cache directory (`--cache-dir`).

## Link to the Renovate PR

https://github.com/renovatebot/renovate/pull/49351
