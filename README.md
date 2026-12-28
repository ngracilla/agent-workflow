# agent-workflow

A written way of working for projects built with coding agents. GitHub Issues say what and why, [OpenSpec](https://github.com/Fission-AI/OpenSpec) changes say how, and pull requests implement them.

It answers the questions an agent would otherwise keep asking, such as "should I commit this now?" and "is this done?", while the developer keeps control of what gets built and merged.

The background is in my blog post, [Formalizing two ways of working with coding agents, OpenSpec, and GitHub](https://www.nickgracilla.com/posts/coding-agents-ways-of-working/).

**Status:** early. The workflow text, [starter files](templates/) and a [GitHub settings checklist](#github-settings-checklist) are here; setup is by hand.

## Two modes

Each project chooses one. There is no default.

| | [Simple](core/simple.md) | [Complex](core/complex.md) |
| --- | --- | --- |
| Pull requests per change | One | Two: plan, then build |
| Plan approval | In chat | Review of the plan pull request |
| Branches | `<change>` | `<change>-plan`, then `<change>-build` |
| Merge | Squash | Merge commit |

## The ten moments

1. Pick up
2. Plan
3. Build
4. Commit
5. Push
6. Open PR
7. QA
8. Archive
9. Merge
10. After merge

Each mode file says what the agent does at every one of them. Tasks in a change are marked **(agent)** or **(you)**: the agent does its own and stops at yours.

## Use it in a project

You need a GitHub repository, the [GitHub CLI](https://cli.github.com) and OpenSpec.

[`templates/`](templates/) holds the files a new project starts from, at the paths they have in a project:

| File | What it is |
| --- | --- |
| `AGENTS.md` | The project's instructions, with a place for your mode's workflow |
| `CLAUDE.md` | Imports `AGENTS.md` for Claude Code |
| `openspec/config.yaml` | The context each change is planned with |
| `.claude/settings.json` | Baseline permissions for Claude Code |

1. Run `openspec init` in the project.
2. From a clone of this repository, copy the files: `cp -R templates/. path/to/project/`. This **overwrites** files of the same name, so in an existing project merge them by hand.
3. In `AGENTS.md`, replace `{{WORKFLOW}}` and the comment above it with the `## Workflow` section of your mode file.
4. Fill in every remaining `{{NAME}}`. `grep -rn '{{' AGENTS.md openspec/config.yaml`, run in the project, lists them. In the Workflow section, `{{CHECKS}}` is what must pass before a merge, such as "CI" or "the build and unit tests".
5. Go through the [GitHub settings checklist](#github-settings-checklist).

### Permissions

The baseline lets Claude Code run the workflow's routine `git`, `gh` and `openspec` commands without asking, asks before merging a pull request or deleting a remote branch, and denies the usual forms of force-push and of push to `main`. Add your own build and test commands to it. The allow rules apply only after you trust the folder.

The ask and deny rules match the text of a command, so they guard against mistakes only: `git -C . push origin main`, a bare `git push` while on `main`, or a quoted `":branch"` gets through. Protecting `main` on GitHub is what enforces the rule for `main`.

## GitHub settings checklist

The workflow assumes changes reach `main` only through pull requests, with the checks passing. These settings make GitHub enforce that instead of relying on the agent. Some are not available for private repositories without a paid GitHub plan or add-on.

**Protect `main`** (Settings → Rules → Rulesets → New branch ruleset)

- [ ] Target the default branch and set enforcement to **Active**.
- [ ] Leave the **Bypass list** empty, so that the rules apply to you and your agents too.
- [ ] **Require a pull request before merging**. If you work alone, require 0 approvals: you cannot approve your own pull request.
- [ ] **Require status checks to pass**, and add your CI jobs. A job can be picked once it has run.
- [ ] **Block force pushes** and **Restrict deletions**.

**Merging** (Settings → General → Pull Requests)

- [ ] Simple mode: **Allow squash merging**.
- [ ] Complex mode: **Allow merge commits**, and leave **Require linear history** off in the ruleset.
- [ ] Optional: **Automatically delete head branches**.

**Checks and security** (workflows in `.github/workflows/`; security under Settings → Advanced Security)

- [ ] CI: a workflow that runs on pull requests and does what your `## Checks` section says.
- [ ] Code scanning: CodeQL default setup, for the languages it supports.
- [ ] Dependency review: turn on the **Dependency graph** and add [`actions/dependency-review-action`](https://github.com/actions/dependency-review-action) to a pull request workflow.
- [ ] Secret scanning: turn on **Push protection**.

## License

[MIT](LICENSE)
