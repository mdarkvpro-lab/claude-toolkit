---
name: ship-check
description: Pre-merge checklist. Use before opening or merging a pull request.
allowed-tools: Bash(npm test *), Bash(npm test), Bash(npm run lint *), Bash(uv run pytest *), Bash(git status *), Bash(git diff *), Bash(git log *), Read, Grep, Glob
disable-model-invocation: true
---
Run this checklist on the current branch, in order. Do not fix anything; only report.

1. Run lint and tests, whichever the project has (`npm run lint`, `npm test`, `uv run pytest`). Show the raw output,
   trimmed to the summary lines. If the project has none, say "no tests found".
2. List every changed file (`git status --short` and `git diff --stat` against the default branch, or against
   HEAD if there is no other branch) with one line on why it changed.
3. Flag changes to auth, secrets (keys, tokens, .env files), data deletion, or CI config.
4. End with **READY** or **NOT READY** and one line of reason.
