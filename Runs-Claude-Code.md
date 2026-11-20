Runs of model-router in Claude Code. Newest first. [Home](Home) holds the entry template.

## 2026-11-20 · The first spawn routes with the scoring call on the engine clock

Claude Code 2.1.308 · branch `claude/shared-harness-parts-13c4af` at `ffd3e0e` · evals

**Question.** With the scoring call waiting on a clock the adapter builds on `$.clock.after`, and with the routing limit, the outcome and the key rule taken from the core, does the first subagent spawn of a headless Claude Code session get routed by a real scoring call?

**Verdict.** The spawn is routed: the scoring call returns a decision, and the line names the level, the model, the effort, both probabilities, the provider, the Jev model and the token counts.

**Command**

```sh
gh workflow run evals.yml --ref claude/shared-harness-parts-13c4af
# The claude job builds the bundles, installs the plugin from the checkout and runs:
node scripts/evals.ts run --client claude --out "$RUNNER_TEMP/results"
```

**Observed**

```text
case: claude-first-spawn-routed
model: haiku
spawns: 1
routed: true
line: L0 haiku · medium · p=0.97/0.99 · typesafe jev-1.14.0 · 710/30 tok
reply: eval-subject
passed: true
```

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
