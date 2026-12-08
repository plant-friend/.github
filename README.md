# .github – Shared templates and defaults for PlantFriend

This repository contains the files that apply to **all** repositories of the PlantFriend organization.
GitHub automatically uses them in every repo that does not define its own version, so we maintain them in one place only.

## What's inside

| File / folder | Purpose |
|---|---|
| `ISSUE_TEMPLATE/` | Forms for tasks, bugs, feature requests and epics |
| `pull_request_template.md` | Checklist shown when opening a pull request |
| `CONTRIBUTING.md` | How we work: branches, commits, reviews, definition of done |
| `SECURITY.md` | How to report security issues privately |
| `labels.yml` | Shared labels for all repositories |
| `.github/workflows/` | Reusable CI/CD building blocks (see below) |

## Reusable workflows

Files in `.github/workflows/` that start with `reusable-` are meant to be called from other repositories. The other files there only run for this repository.

### `reusable-pr-checks.yml` – pull request checks

Checks that the **PR title** follows [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat: add sensor` or `fix(firmware): debounce button`.

Add a workflow file to your repository's `.github/workflows/` folder:

```yaml
name: PR checks

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  contents: read

jobs:
  pr-checks:
    uses: plant-friend/.github/.github/workflows/reusable-pr-checks.yml@v1
```

The check only runs for pull requests. On any other event (push, tag, release …) it is skipped.

Optional input:

```yaml
jobs:
  pr-checks:
    uses: plant-friend/.github/.github/workflows/reusable-pr-checks.yml@v1
    with:
      types: "feat fix docs chore"   # allowed title types (default: feat fix docs style refactor perf test build ci chore revert)
```

**Fixing a failed check:** edit the PR title; the check runs again automatically.

### `reusable-secrets.yml` – secret scan

Scans commits for leaked secrets like passwords, API keys and private keys using [TruffleHog](https://github.com/trufflesecurity/trufflehog).
It checks every commit of a pull request or push. A secret that was committed and deleted again later is still found.

| Event | Scanned commits |
|---|---|
| `pull_request` | all commits of the PR |
| `push` | all pushed commits, or the whole branch history for a new branch |
| `schedule`, `workflow_dispatch` | the full history |

Pushes that delete a branch or tag are skipped.

Add a workflow file to your repository's `.github/workflows/` folder:

```yaml
name: Secret scan

on:
  pull_request:
  push:
  workflow_dispatch:      # optional: manual full-history scan
  schedule:               # optional: daily full-history scan
    - cron: "0 4 * * *"

permissions:
  contents: read

jobs:
  secrets:
    uses: plant-friend/.github/.github/workflows/reusable-secrets.yml@v1
```

No secrets or license keys need to be set up. The log and the job summary list each finding with file, line and commit.
TruffleHog tries to verify whether a found key actually works. The check fails for unverified findings as well.

**Fixing a failed check:** treat the secret as leaked, even in a private repository. Revoke it and create a new one. Deleting it in a new commit doesn't help, because it's still in the git history.

If the finding is a false positive, add the comment `trufflehog:ignore` to that line.