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

### `pr-checks.yml` – pull request checks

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
    uses: plant-friend/.github/.github/workflows/pr-checks.yml@v1
```

The check only runs for pull requests. On any other event (push, tag, release …) it is skipped.

Optional input:

```yaml
jobs:
  pr-checks:
    uses: plant-friend/.github/.github/workflows/pr-checks.yml@v1
    with:
      types: "feat fix docs chore"   # allowed title types (default: feat fix docs style refactor perf test build ci chore revert)
```

**Fixing a failed check:** edit the PR title; the check runs again automatically.