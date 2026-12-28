## Context

The mode files hold the shared rules. Everything else a project needs is described in `README.md` and written by hand.

## Goals / Non-Goals

**Goals:** one source for each starter file, usable by hand now and by the setup script later.

**Non-Goals:** the script, the markers of the workflow block, GitHub settings, and permissions for agents other than Claude Code.

## Decisions

- **`templates/` mirrors the project's paths.** `cp -R templates/. <project>/` is then the whole copy. Renamed files such as `AGENTS.template.md` would need a mapping.
- **No workflow text in the `AGENTS.md` template.** A comment marks the place. A copy would be a third place to change with every rule; Issue #3 Add a setup and update script defines the marked block.
- **Both modes share the files.** Nothing in them depends on the mode.
- **Permissions are narrow and stack-neutral.** Allow: reading git and GitHub state, switching and pulling branches, staging, committing, pushing, opening a pull request, requesting its Copilot review (the agent still asks in chat first), deleting a merged local branch with `git branch -d` and `openspec`. Ask: `gh pr merge`. Deny: force-push and push to `main`. Build and test commands differ per project, so the project adds its own. `git branch -D` and `gh api` keep prompting: the first can discard unmerged work, and the second can change anything on GitHub.

## Risks / Trade-offs

- [Deny patterns match the command's text, so another form such as `git -C . push origin main` or a bare `git push` while on `main` gets through] → `README.md` says they are a guard against mistakes and that protecting `main` on GitHub is the enforcement.
- [After a squash merge, `git branch -d` can refuse the branch, and reading inline review comments takes `gh api`, so either may prompt] → accepted; a prompt is better than allowing those two.
- [Allow rules apply only after the developer trusts the folder] → `README.md` says so.
- [`openspec init` also writes `openspec/config.yaml`] → the setup steps run it first, then copy.
- [Claude Code may load `templates/CLAUDE.md` when working inside `templates/` here] → it holds only placeholders; accepted to keep the paths identical.
