## Context

`Bash(git push *)` is allowed. Claude Code checks deny rules first, then ask, then allow, so an ask rule narrows that allow.

## Goals / Non-Goals

**Goals:** a prompt for the usual ways a push deletes a remote branch, with no new prompt for ordinary pushes.

**Non-Goals:** a security boundary, and other destructive commands such as `git switch -f`.

## Decisions

- **Ask, not deny.** Deleting a branch is sometimes wanted, so the developer decides.
- **The colon form is written `Bash(git push * :**)`.** The obvious `Bash(git push * :*)` does not work, because a trailing `:*` is read as a wildcard. Tried in Claude Code 2.1.352: with `:*`, `git push origin :branch` ran without asking; with `:**`, it asked, and `HEAD:topic` and `HEAD:refs/heads/other` did not.
- **`--prune` and `--mirror` are included,** since both can delete remote branches.

## Risks / Trade-offs

- [`:**` relies on how Claude Code parses a pattern, which the documentation does not describe] → the build repeats the test against the final file.
- [Other spellings get through, such as a quoted `":branch"`, combined flags such as `-qd`, or `git -C . push`] → the rules guard against mistakes only, as `README.md` already says of the deny rules.
- [`gh pr merge --delete-branch` also deletes a branch] → it already asks as a merge.
