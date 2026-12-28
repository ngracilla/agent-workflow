## Why

Setting up a project is done by hand, and the copies drift: for example, some OpenSpec contexts say who does each task and others do not. The setup script (Issue #3 Add a setup and update script) also needs a fixed set of files to work from.

## What Changes

- Add `templates/`, holding the files a project starts from, laid out as they sit in the project:
  - `AGENTS.md`: the project's own sections, with placeholders to fill in.
  - `CLAUDE.md`: imports `AGENTS.md`.
  - `openspec/config.yaml`: the context every change is planned with, including who does each task.
  - `.claude/settings.json`: a baseline permissions list for Claude Code.
- `README.md` setup steps use these files.

Not included: the script and the marked workflow block (Issue #3 Add a setup and update script), and repository settings (Issue #4 Add a GitHub setup checklist).

## Capabilities

### New Capabilities
- `starter-files`: the files a new project starts from and what each must provide.

### Modified Capabilities

## Impact

New files under `templates/` and a changed setup section in `README.md`. The mode files do not change.
