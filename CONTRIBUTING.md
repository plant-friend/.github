# Contributing to PlantFriend

How we work together in all repositories of the PlantFriend organization:
issues, branches, commits, pull requests, reviews and the Definition of Done.

GitHub shows this file in every repository that has no `CONTRIBUTING.md` of its own.
Rules that apply to one repository only are listed under [Repository-specific rules](#repository-specific-rules).

> [!NOTE]
> **Draft.** Sections marked **Proposal** are not decided yet. We discuss them in the pull request
> that adds this file. Everything else describes how we already work.

## Issues

- Planning, epics and issues that concern more than one repository go to
  [plant-friend/plant-friend](https://github.com/plant-friend/plant-friend/issues).
  Issues for one repository go to that repository.
- Title prefix: `[Epic]` or `[Task]`.
- Tasks use the **Task** issue form: Area, What needs to be done?, Acceptance criteria, Notes.
  A task is small enough for one person to finish in 1–3 days. If it is bigger, split it or make it an epic.
- Every task is a **sub-issue of an epic**.
- Priority: exactly one MoSCoW label per issue: `must`, `should` or `could`. Epics also get the label `epic`.
- Milestones: we use the field **Target Milestone** in the org Project "PlantFriend",
  not the GitHub repository milestones. Tasks get a Target Milestone, epics don't.

## Branches

**Proposal**

- Every branch belongs to an issue. No branches without an issue.
- Create the branch from the issue on GitHub ("Create a branch" in the issue sidebar),
  or with `gh issue develop <number> --checkout`. The name is `<issue-number>-<issue-title>`,
  e.g. `9-build-the-pump-test-setup`.
- Don't push to `main` directly. Every change goes through a pull request.

## Commits

We use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[(scope)][!]: <description>

[optional body]

[optional footers]
```

Examples: `docs: add pin mapping`, `fix(pump): stop pump when tank is empty`, `feat(api)!: drop v1 endpoints`.

| Type | Use it for |
| --- | --- |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no change in behaviour |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` | Build system, dependencies |
| `ci` | CI configuration and workflows |
| `chore` | Other maintenance, e.g. `.gitignore` |
| `revert` | Reverts an earlier commit |

- **Description:** English, imperative ("add", not "added"), starts in lowercase, no period at the end.
  The whole first line has at most 72 characters.
- **Breaking change:** `!` before the colon.
- **Body (optional):** after one blank line. Explain what and why, not how.
- **Footers (optional):** e.g. `Refs: #12`.
- **One logical change per commit.** If a change fits two types, split it into two commits.

**Not decided yet** (see [.github#11](https://github.com/plant-friend/.github/issues/11)):

- **Scopes:** free text, or a fixed list per repository (e.g. `pump`, `sensor`, `api`)?
- **Sign-off:** do we require `Signed-off-by` ([DCO](https://developercertificate.org/)) in every commit?
- **Types per repository:** do all repositories allow all types above, or may a repository use fewer?

## Pull requests

- The **PR title** follows the same format as a commit message. The workflow
  `reusable-pr-checks.yml` checks it (see [README](README.md#reusable-pr-checksyml--pull-request-checks)).
- Fill in the PR template. The description contains `Closes #<issue>`, so the issue closes on merge.
- Open a **draft PR** if you want early feedback.
- We merge with **Squash and merge**. The PR title becomes the commit on `main` (plus ` (#<PR number>)`),
  so a clear PR title matters more than the single commits on the branch.

**Proposal: reviews**

- Every PR needs **at least one approval** from someone other than the author before it is merged.
- PRs that change interfaces between repositories (e.g. driver API, protocol) need an approval from each team involved.
- The **author merges** after approval and deletes the branch.
- Alternatives: two approvals for every PR; or reviews only within the same team.

**Proposal: assignee and labels**

- The author assigns the PR to themselves.
- The PR gets the same priority label as the issue.
- Alternative: no labels on PRs, because the linked issue already has them.

**Proposal: repository settings**

- Only allow "Squash and merge" in every repository.
- Protect `main`: no direct pushes, the PR checks must pass before merging.

## Definition of Done

**Proposal.** An issue is done when:

- [ ] All acceptance criteria of the issue are met
- [ ] The change is merged into `main` through a reviewed pull request
- [ ] All CI checks pass
- [ ] Code is tested: unit tests where possible, otherwise tested on the real hardware.
      The PR says how it was tested
- [ ] Docs are updated (repository `docs/`, or `plant-friend/docs/` for system-wide changes)
- [ ] No secrets in the code or the history (Wi-Fi passwords, tokens, keys)
- [ ] Follow-up work has its own issue

## Repository-specific rules

A repository may add rules in its own `README.md` or `CLAUDE.md`. Exceptions from this file are listed here:

| Repository | Exception | Why |
| --- | --- | --- |
| [HW](https://github.com/plant-friend/HW) | Files in `journal/` are pushed directly to `main`, without an issue or PR | The work journal should be visible right away and not mix with code changes |

**Not decided yet:** is the HW journal exception fine for everyone, or should journals go somewhere else?
