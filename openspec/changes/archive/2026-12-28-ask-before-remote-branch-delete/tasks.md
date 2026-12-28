## 1. Permissions

- [x] 1.1 (agent) Add the ask rules to `templates/.claude/settings.json`. Check: in Claude Code, in a scratch repository with a local remote, each delete form asks and ordinary pushes of a branch do not

## 2. Documentation

- [x] 2.1 (agent) Update the permissions section of `README.md`. Check: it matches the rules, and `diff core/simple.md core/complex.md` shows only mode differences

## 3. QA

- [x] 3.1 (you) Read the new rules and the `README.md` sentence and confirm them

## 4. Archive

- [x] 4.1 (agent) After QA passes, run `openspec archive ask-before-remote-branch-delete`, commit and push. Check: `openspec validate --specs` passes
