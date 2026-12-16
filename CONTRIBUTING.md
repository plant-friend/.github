# Contributing to PlantFriend

How we work together in all repositories of the PlantFriend organization:
issues, branches, commits, pull requests, reviews and the Definition of Done.

GitHub shows this file in every repository that has no `CONTRIBUTING.md` of its own.

## Issues

- Planning, epics and issues that concern more than one repository go to
  [plant-friend/plant-friend](https://github.com/plant-friend/plant-friend/issues).
  Issues for one repository go to that repository.
- Title prefix: `[Epic]` or `[Task]`.
- Tasks use the **Task** issue form: Area, What needs to be done?, Acceptance criteria, Notes.
  A task is small enough for one person to finish in 1–3 days. If it is bigger, split it or make it an epic.
- Every task is a **sub-issue of an epic**.
- Priority: every issue gets a value in the field **Priority** in the issue sidebar: `Urgent`, `High`, `Medium` or `Low`.
- Epics get the label `epic`. Only epics that describe product requirements also get a MoSCoW label
  (`must`, `should` or `could`). Tasks and all other epics don't.
- Milestones: we use the field **Target Milestone** in the org Project "PlantFriend",
  not the GitHub repository milestones. Tasks get a Target Milestone, epics don't.

## Branches

- Every branch belongs to an issue. No branches without an issue.
- The branch name starts with the issue number. The rest of the name is up to you,
  e.g. `9-pump-test-setup`.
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

All types are allowed in every repository.

- **Description:** English, imperative ("add", not "added"), starts in lowercase, no period at the end.
  The whole first line has at most 72 characters.
- **Breaking change:** `!` before the colon.
- **Body (optional):** after one blank line. Explain what and why, not how.
- **Footers (optional):** e.g. `Refs: #12`.
- **One logical change per commit.** If a change fits two types, split it into two commits.

### Scopes

Every repository keeps a list of its commit scopes in its `README.md`.

- The scope is optional. Use one from the list if it fits, and leave it out if the change concerns the whole repository.
- If no scope fits, you may use a different one. If it will be needed again, add it to the list in the same pull request.

Template for the `README.md` (replace the example rows):

```markdown
## Commit scopes

| Scope | Use it for |
| --- | --- |
| `pump` | Pump driver and safety limits |
| `sensor` | Sensor drivers and calibration |

How we use scopes: [CONTRIBUTING.md](https://github.com/plant-friend/.github/blob/main/CONTRIBUTING.md#scopes)
```

## Pull requests

- The **PR title** follows the same format as a commit message. The workflow
  `reusable-pr-checks.yml` checks it (see [README](README.md#reusable-pr-checksyml--pull-request-checks)).
- Fill in the PR template. The description contains `Closes #<issue>`, so the issue closes on merge.
- Open a **draft PR** if you want early feedback.
- The author assigns the PR to themselves. PRs get no labels.
- We only merge with **Squash and merge**. The PR title becomes the commit on `main` (plus ` (#<PR number>)`),
  so a clear PR title matters more than the single commits on the branch.
- The **author merges** the PR and deletes the branch.
- The PR checks must pass before merging.

### Reviews

A PR needs **one approval** from another person if at least one of these points applies:

- It changes logic or architecture.
- It strongly affects the work of other developers, e.g. a driver API or protocol they use.
  In this case, ask one of them for the review.

All other PRs can be merged without a review, e.g. documentation, formatting or cosmetic UI changes.
If you are not sure, ask for a review.

## Definition of Done

An issue is done when:

- [ ] All acceptance criteria of the issue are met
- [ ] The change is merged into `main` through a pull request, with an approval if the [review rules](#reviews) require one
- [ ] All CI checks pass
- [ ] Code is tested: unit tests where possible, otherwise tested on the real hardware.
      The PR says how it was tested
- [ ] Docs are updated (repository `docs/`, or `plant-friend/docs/` for system-wide changes)
- [ ] No secrets in the code or the history (Wi-Fi passwords, tokens, keys)
- [ ] Follow-up work has its own issue

## Work journals

Keeping a work journal is optional. Journals go into a separate repository, not into the code repositories.

## Repository-specific rules

A repository may add its own rules in its `README.md`.
