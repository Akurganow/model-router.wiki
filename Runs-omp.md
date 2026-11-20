Runs of model-router in Oh My Pi. Newest first. [Home](Home) holds the entry template.

## 2026-11-20 · The first task routes with the limit and the key rule taken from the core

omp 19.0.0 · branch `claude/shared-harness-parts-13c4af` at `ffd3e0e` · evals

**Question.** With the batch limit built by the core's signal form, the scoring call waiting on the clock the adapter passes, and the keys collected by the core's rule, does the first `task` item of a headless omp session get routed by a real scoring call?

**Verdict.** The task is routed: the scoring call returns a decision, and the batch line names the level, the role, the effort, both probabilities, the provider, the Jev model and the token counts.

**Command**

```sh
gh workflow run evals.yml --ref claude/shared-harness-parts-13c4af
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
line: task 1: L0 @smol · medium · p=0.96/0.97 · typesafe jev-1.14.0 · 716/30 tok
reply: The `name` field is `eval-subject`.
passed: true
```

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
