## MODIFIED Requirements

### Requirement: Baseline permissions
The `.claude/settings.json` template SHALL allow the routine commands the workflow runs without asking, SHALL ask before a pull request is merged or a push deletes a remote branch, and SHALL deny the usual forms of force-push and of push to `main`.

#### Scenario: Committing and pushing a change branch
- **WHEN** the agent commits and pushes the change's branch in a trusted project
- **THEN** no permission prompt appears

#### Scenario: Requesting a review and cleaning up
- **WHEN** the agent requests a Copilot review, pulls `main`, or deletes a merged local branch with `git branch -d`
- **THEN** no permission prompt appears

#### Scenario: Pushing to main
- **WHEN** the agent runs `git push origin main`
- **THEN** the command is denied

#### Scenario: Merging
- **WHEN** the agent runs `gh pr merge`
- **THEN** the developer is asked first

#### Scenario: Deleting a remote branch
- **WHEN** the agent runs `git push` with `--delete`, `-d`, `--prune`, `--mirror` or a `:<branch>` argument for a branch other than `main`
- **THEN** the developer is asked first

#### Scenario: Pushing to a different branch name
- **WHEN** the agent runs a push such as `git push origin HEAD:<branch>`
- **THEN** no permission prompt appears
