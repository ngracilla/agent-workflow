# starter-files Specification

## Purpose
The files a new project starts from, and what each must provide.

## Requirements

### Requirement: Starter file set
The repository SHALL provide, under `templates/`, the files `AGENTS.md`, `CLAUDE.md`, `openspec/config.yaml` and `.claude/settings.json`, each at the path it has in a project. The files SHALL serve both modes.

#### Scenario: Copying into a new project
- **WHEN** the developer copies the contents of `templates/` into a new project
- **THEN** every file is where its tool reads it, with no renaming

### Requirement: Visible placeholders
Text a project must supply SHALL be written as `{{NAME}}`, and the templates SHALL contain no details of any particular project.

#### Scenario: Finding what is left to fill in
- **WHEN** the developer searches the copied files for `{{`
- **THEN** the results are all the places still to be filled in

### Requirement: Project instructions
The `AGENTS.md` template SHALL have places for the project's commands, checks, layout and conventions, and SHALL mark where the mode's Workflow section goes without containing a copy of it. The `CLAUDE.md` template SHALL import `AGENTS.md`.

#### Scenario: Adding the workflow
- **WHEN** the developer sets up `AGENTS.md`
- **THEN** there is one marked place for the Workflow section of the chosen mode

### Requirement: Planning context
The `openspec/config.yaml` template SHALL give a context stating that every task is marked (agent) or (you), and that archiving is the last (agent) task.

#### Scenario: Planning a change
- **WHEN** an agent creates a change in a project that uses the template
- **THEN** the context it receives says how tasks are marked and which task comes last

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
