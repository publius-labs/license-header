# license-header

Shared reusable GitHub Actions workflow for automated licence header management across Publius repos.

Uses [Apache SkyWalking Eyes](https://github.com/apache/skywalking-eyes) to add and verify proprietary licence headers on source files.

## Quick Start

Add one file to your repo:

**`.github/workflows/license.yaml`**

```yaml
name: License Headers

on:
  push:
    branches:
      - '**'
      - '!main'

permissions:
  contents: write

jobs:
  license:
    uses: publius-labs/license-header/.github/workflows/license-check.yaml@main
    secrets:
      push_token: ${{ secrets.LICENSE_PUSH_TOKEN }}
```

`push_token` is optional but recommended. Without it the bot commit is pushed with `GITHUB_TOKEN`, and GitHub holds that commit's `pull_request` runs at `action_required` (no jobs) until a maintainer approves them; unapproved, they turn to `failure` when the PR merges.

Use a **repository** secret holding a fine-grained PAT (Contents: read and write on that repo) or a GitHub App token. On the org's GitHub Free plan, private repos do not receive organization secrets, so an org-level secret arrives empty and the workflow silently falls back to `GITHUB_TOKEN`.

Callers pinned to a SHA do not receive fixes to this workflow. Pins at or before `2550349` (before the VEL-3898 merge `60bccf4`) force `--user` on the header fix and hide its failure with `|| true`, which breaks new-file fixes on rootless Docker runners. Pin to `@main` or a SHA at or after `60bccf4`.

That's it. On the next push to any non-main branch, the workflow will:

1. **Fix** — add missing licence headers and auto-commit them. The commit is pushed with `push_token` (falling back to `GITHUB_TOKEN`), so the PR's CI runs on it like on any other commit; there is deliberately no `[skip ci]`, which would leak into squash-merge messages on `main` and skip the deploy. The commit holds only files git already tracks, and never the root `.licenserc.yaml`: the job writes the merged config there, so a copy of your own is neither used nor changed
2. **Check** — verify all files have valid headers (fails the check if any are missing)

## Repo-Specific Ignore Patterns

The common config already ignores universal patterns: `.github/`, `.claude/`, `*.md`, `*.json`, `*.toml`, `requirements*.txt`, `.env*`, `.gitignore`, `.dockerignore`, etc.

If your repo needs **additional** patterns ignored, create `.licenserc.repo.yaml` in your repo root:

```yaml
header:
  paths-ignore:
    - '**/contracts/**'
    - '**/*.mako'
    - 'some/repo-specific/path/**'
```

These are merged with the common ignores at runtime via [yq](https://github.com/mikefarah/yq). If this file is absent, the merge step is skipped automatically.

## How It Works

```
push to non-main branch
  → caller workflow triggers
    → reusable workflow (this repo) runs in caller's context
      → checks out caller repo
      → fetches .licenserc.yaml from this repo
      → merges .licenserc.repo.yaml if present (yq)
      → skywalking-eyes header fix → auto-commit if changes
      → skywalking-eyes header check → fail if any missing
```

## Requirements

- **Self-hosted runner** with Docker (the workflow uses `runs-on: [self-hosted, ci]`, so the runner must carry the `ci` label)
- **`permissions: contents: write`** in the caller workflow (required for auto-commit)

## Common Ignore Patterns (built-in)

| Pattern | Reason |
|---------|--------|
| `.github/**` | Workflow files |
| `.claude/**`, `.n1/**` | AI tooling config |
| `**/*.md` | Documentation |
| `**/*.json`, `**/*.toml` | Config files |
| `**/requirements*.txt` | Dependency lists |
| `**/.env*` | Environment files |
| `.gitignore`, `.gitattributes`, `.dockerignore` | Git/Docker config |
| `LICENSE`, `NOTICE` | Legal files |
| `**/venv/**`, `**/.venv/**` | Virtual environments |

## Updating the Header

To change the licence header text or common ignore patterns, edit `.licenserc.yaml` in this repo. Consuming repos calling `@main` pick up the change on their next workflow run — no per-repo updates needed. SHA-pinned callers must bump the pin.
