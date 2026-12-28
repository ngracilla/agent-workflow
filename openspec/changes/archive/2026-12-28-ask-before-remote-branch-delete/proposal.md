## Why

The baseline permissions allow `git push` without asking, which also lets the agent delete a remote branch. That closes an open pull request and can lose commits that exist nowhere else (Issue #6 Ask before deleting a remote branch).

## What Changes

- `templates/.claude/settings.json` asks before a push that deletes a remote branch: `--delete`, `-d`, `:<branch>`, `--prune` and `--mirror`.
- `README.md` says so in its permissions section.

## Capabilities

### New Capabilities

### Modified Capabilities
- `starter-files`: the baseline permissions also ask before a remote branch is deleted.

## Impact

One template and `README.md`. Projects already set up from the template keep their copy until they add the rules by hand.
