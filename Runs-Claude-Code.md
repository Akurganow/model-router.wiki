Runs of model-router in Claude Code. Newest first. [Home](Home) holds the entry template.

## 2026-11-19 · The first spawn routes through the plugin's own transport

Claude Code 2.1.308 · branch `claude/own-transport-d96ec0` at `f631cf1` · evals

**Question.** With the scoring request sent by the plugin's own transport and no TypeSafe SDK, does the first subagent spawn of a headless Claude Code session get routed by a real scoring call?

**Verdict.** The spawn is routed: the scoring call returns a decision, and the line names the level, the model, the effort, both probabilities, the Jev model and the token counts.

**Command**

```sh
gh workflow run evals.yml --ref claude/own-transport-d96ec0
# The claude job builds the bundles, installs the plugin from the checkout and runs:
node scripts/evals.ts run --client claude --out "$RUNNER_TEMP/results"
```

**Observed**

```text
case: claude-first-spawn-routed
model: haiku
spawns: 1
routed: true
line: L0 haiku · medium · p=0.94/0.98 · jev jev-1.14.0 · 712/30 tok
reply: eval-subject
passed: true
```
