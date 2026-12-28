## 1. Templates

- [x] 1.1 (agent) Add `templates/AGENTS.md` and `templates/CLAUDE.md`. Check: `CLAUDE.md` imports `AGENTS.md`, and `AGENTS.md` has the commands, checks, layout, conventions and workflow places
- [x] 1.2 (agent) Add `templates/openspec/config.yaml`. Check: in a scratch copy, `openspec instructions proposal --json` returns the context
- [x] 1.3 (agent) Add `templates/.claude/settings.json`. Check: it parses as JSON and each rule follows the Claude Code permissions documentation

## 2. Documentation

- [ ] 2.1 (agent) Update the setup steps and status in `README.md`. Check: following them in a scratch directory gives all four files, and `diff core/simple.md core/complex.md` shows only mode differences

## 3. QA

- [ ] 3.1 (you) Read the four templates and confirm the wording and the permissions list
- [ ] 3.2 (you) In a scratch project set up from the templates, start Claude Code, trust the folder, and confirm that a commit runs without a prompt and `git push origin main` is denied

## 4. Archive

- [ ] 4.1 (agent) After QA passes, run `openspec archive add-starter-files`, commit and push. Check: `openspec validate --specs` passes
