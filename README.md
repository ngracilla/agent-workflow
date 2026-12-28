# agent-workflow

A written way of working for projects built with coding agents. GitHub Issues say what and why, [OpenSpec](https://github.com/Fission-AI/OpenSpec) changes say how, and pull requests implement them.

It answers the questions an agent would otherwise keep asking, such as "should I commit this now?" and "is this done?", while the developer keeps control of what gets built and merged.

The background is in my blog post, [Formalizing two ways of working with coding agents, OpenSpec, and GitHub](https://www.nickgracilla.com/posts/coding-agents-ways-of-working/).

**Status:** early. The workflow text is here; setup is by hand.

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

1. Run `openspec init` in the project.
2. Copy the `## Workflow` section of your mode file into the project's `AGENTS.md`.
3. Replace `{{CHECKS}}` with what must pass before a merge, such as "CI" or "the build and unit tests".
4. In `AGENTS.md`, also give the project's build and test commands, layout and conventions.
5. For Claude Code, add a `CLAUDE.md` containing `@AGENTS.md`.
6. Protect `main` on GitHub. The workflow assumes changes reach it only through pull requests.

## License

[MIT](LICENSE)
