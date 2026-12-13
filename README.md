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

Scans commits for leaked secrets like API keys, access tokens and private keys using [TruffleHog](https://github.com/trufflesecurity/trufflehog).
It checks every commit of a pull request or push. A secret that was committed and deleted again later is still found.

TruffleHog's built-in detectors only find secrets with a recognizable format. Wi-Fi passwords have none, so the workflow adds a custom `WifiPassword` detector. It reports quoted values of 8 to 63 characters assigned to a name containing `pass`, e.g. `#define WIFI_PASSWORD "..."` or `const char* password = "...";`, in files that mention `wifi`, `wlan` or `ssid`. Placeholders containing e.g. `your`, `changeme` or `example` are ignored.

> [!WARNING]
> **The Wi-Fi check is a safety net, not a guarantee.** Other spellings, such as `WiFi.begin("MyNetwork", "secret123")` or a variable named `pw`, are not detected.
> Never write Wi-Fi credentials into source files. Keep them in a separate file (e.g. `secrets.h`) that is listed in `.gitignore`.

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

**Fixing a failed check:** treat the secret as **leaked**, even in a private repository. Revoke it and create a new one. Deleting it in a new commit doesn't help, because it's still in the git history.

The check also stays red after that: it scans every commit of the PR, so it still finds the secret in the commit that added it. `trufflehog:ignore` doesn't help either, because that old commit can't be changed. To get the check green, remove the secret from the branch history:

1. Revoke the secret first (see above).
2. Rebase your branch onto `main` interactively:

   ```sh
   git fetch origin
   git rebase -i origin/main
   ```

3. In the editor, change `pick` to `edit` for the commit that added the secret. If a later commit already deletes it, you can instead move that commit directly below it and change its `pick` to `fixup`, then skip step 4.
4. When the rebase stops at that commit, remove the secret, then run:

   ```sh
   git add <file>
   git commit --amend --no-edit
   git rebase --continue
   ```

5. Push the rewritten branch. `--force-with-lease` only overwrites the remote branch if nobody else has pushed to it in the meantime:

   ```sh
   git push --force-with-lease
   ```

The check then runs again on the new commits. This only works on your own feature branch, before merging. If the secret is already on `main`, don't rewrite it yourself and ask a maintainer.

If the finding is a false positive, add the comment `trufflehog:ignore` to that line.

### `reusable-rust-conventions.yml` – formatting and linting (Rust)

Checks that Rust code follows our code conventions. It only works for Rust projects (with a `Cargo.toml`); other languages need their own workflow. It runs two steps in one job; clippy also runs when formatting fails:

| Step | Command | Fails when |
|---|---|---|
| `cargo fmt` | `cargo fmt --all --check` | a file differs from the `rustfmt` style |
| `cargo clippy` | `cargo clippy -- -D warnings` | clippy reports any warning (or the code doesn't compile) |

Add a workflow file to your repository's `.github/workflows/` folder:

```yaml
name: Rust code conventions

on:
  pull_request:

permissions:
  contents: read

jobs:
  rust-conventions:
    uses: plant-friend/.github/.github/workflows/reusable-rust-conventions.yml@v1
```

The checks use the toolchain from your `rust-toolchain.toml`, or the latest stable Rust if there is none. `rustfmt.toml` and `clippy.toml` in your repository are respected.

Optional inputs:

```yaml
jobs:
  rust-conventions:
    uses: plant-friend/.github/.github/workflows/reusable-rust-conventions.yml@v1
    with:
      working-directory: firmware         # folder with Cargo.toml (default: repository root)
      clippy-args: "--all-targets"        # extra cargo arguments for clippy, without "--" (default: none)
```

Findings are shown as annotations on the affected lines in the PR's "Files changed" tab and on the summary page of the workflow run. The log shows the full `rustfmt` diff and clippy's complete messages.

**Fixing a failed check:**

- Formatting: run `cargo fmt --all` and commit the result.
- Clippy: fix the warnings. `cargo clippy --fix` fixes the ones that have a suggestion. For a false positive, add `#[allow(clippy::<lint>)]` to the affected item, with a comment explaining why.

Run both locally before pushing to avoid a red check:

```sh
cargo fmt --all
cargo clippy -- -D warnings
```
