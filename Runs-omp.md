Runs of model-router in Oh My Pi. Newest first. [Home](Home) holds the entry template.

## 2026-11-19 · The first task routes through the plugin's own transport

omp 19.0.0 · branch `claude/own-transport-d96ec0` at `f631cf1` · evals

**Question.** With the scoring request sent by the plugin's own transport and no TypeSafe SDK, does the first `task` item of a headless omp session get routed by a real scoring call?

**Verdict.** The task is routed: the scoring call returns a decision, and the batch line names the level, the role, the effort, both probabilities, the Jev model and the token counts.

**Command**

```sh
gh workflow run evals.yml --ref claude/own-transport-d96ec0
# The omp job installs the latest omp pin, builds the bundles, installs the plugin from the
# checkout and runs:
node scripts/evals.ts run --client omp --out "$RUNNER_TEMP/results"
```

**Observed**

```text
case: omp-first-spawn-routed
model: openrouter/z-ai/glm-5.3-flash
spawns: 1
routed: true
line: task 1: L0 @smol · medium · p=0.97/0.98 · jev jev-1.14.0 · 738/30 tok
reply: `eval-subject`
passed: true
```
