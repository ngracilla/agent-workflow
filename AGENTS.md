# agent-workflow

The source of a way of working for projects built with coding agents. The product is text: `core/simple.md` and `core/complex.md`. Changes are planned with OpenSpec in `openspec/`.

## Checks

There is no build or CI yet. Before a commit, check that the two mode files differ only where the modes do:

    diff core/simple.md core/complex.md

## Conventions

- The repository is public: keep private details of other projects out of it.
- A change to a rule that both modes share goes into both mode files.
- This file's Workflow section is a copy of `core/simple.md`. Change the two together.

## Workflow

These rules apply to any coding agent. This project uses **simple mode: the plan and the build of a change share one pull request**.

Follow the table. Do not ask about a moment the table answers.

### Always

- The backlog is in GitHub Issues, one issue per small slice of behavior, in the order the project sets. An issue says what and why, an OpenSpec change in `openspec/changes/` says how, and a pull request implements it.
- Every time you mention an issue or pull request, write "Issue" or "PR", its number and its title, such as `Issue #12 Add user settings` or `PR #14 Propose the user-settings change`: they share one numbering, so a number does not say which it is. The keywords `Fixes #N` and `Refs #N` stay as they are.
- Do the tasks marked (agent) in the change's `tasks.md` and stop at those marked (you). Mark an (agent) task done only when its check has passed. Never mark a (you) task done on your own.
- A pull request body links the change folder and says `Fixes #N`, or `Refs #N` if part of the issue stays open. It also says what changed in `README.md`, or that nothing needed to change.
- Every pull request updates `README.md` where the change affects what the project does, its status, or how to set it up, run or use it.
- Never rename a branch that has an open pull request: GitHub closes the pull request. Never push to `main`, never force-push, and never rewrite pushed commits.
- Create a change with `openspec new change` only when its issue is named. Build one change at a time.
- Documentation and housekeeping that change no behavior need no OpenSpec change: one branch and one pull request, following the same commit, push, review and merge rules.

### The ten moments

| # | Moment | What the agent does |
| --- | --- | --- |
| 1 | Pick up | The developer names the issue. Start a change only for an issue the developer has named, and never start the next one on your own, even after a merge. Every change has an issue. |
| 2 | Plan | Write the plan on the change's branch. When the artifacts are done, stop and wait for the developer to approve the plan in chat. Do not start the build before that. |
| 3 | Build | Work on the change's own branch `<change>`, created from the latest `main`. |
| 4 | Commit | Commit without asking when the plan artifacts are written and after each (agent) task whose check has passed, with the task number in the message. Never commit work whose check is failing. |
| 5 | Push | Push the change's branch right after each commit, without asking. If a push fails, report the failure and stop. |
| 6 | Open PR | Normal pull requests, never drafts. Open one pull request when every (agent) task except archive is done. On opening, list the remaining (you) tasks and ask whether to request a Copilot review. |
| 7 | QA | Every (you) task done and the checks in this file passing. Request a Copilot review (`gh pr edit <n> --add-reviewer "@copilot"`) only on a yes, and address its comments. The developer reports each (you) check as passed or failed; mark it done, or fix the problem and ask for a recheck. |
| 8 | Archive | After QA passes, run `openspec archive` on the branch of the pull request that holds the build, commit, push, and tell the developer it is ready to merge. This is the last (agent) task in `tasks.md`. Never archive after merging: `main` is protected, so it would need a pull request of its own. |
| 9 | Merge | The developer says to merge. First check that every task is done, the checks in this file pass and any requested Copilot review is addressed; if anything is missing, say what and wait for the developer to confirm. Then squash merge and delete the branch. |
| 10 | After merge | Switch to `main`, pull, delete the local branch, and report whether the deploy succeeded if merging deploys. `Fixes #N` closes the issue; with `Refs #N` it stays open until the developer confirms the remaining checks. Do not start the next change. |
