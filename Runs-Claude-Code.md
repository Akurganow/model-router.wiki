Runs of model-router in Claude Code. Newest first. [Home](Home) holds the entry template.

## 2026-11-21 · A stored option value across a manifest update

Claude Code 2.1.318 · a test plugin, no model-router build · live

**Question.** Does a stored option value that the new manifest's `options` list no longer holds reach the mod unchanged, and does a never-stored option reach it with its manifest default?

**Verdict.** A stored value outside the new `options` list reached the mod as the manifest default, as did a never-stored option; the settings file kept the stored value. Both turns ended in a sign-in error, and each debug log held the mod's load and its `session.start` hook.

**Command**

```sh
export CLAUDE_CONFIG_DIR=<copy>
claude plugin marketplace add <scratch>/run/options-probe-market
claude plugin install options-probe@options-probe-market --config provider=auto
claude -p "Reply with the single word ok." --model haiku --max-turns 1 \
  --output-format stream-json --verbose --debug-file <scratch>/run/debug-A.log
# replace the plugin folder with the second version, then:
claude plugin marketplace update options-probe-market
claude plugin update options-probe@options-probe-market
claude -p "Reply with the single word ok." --model haiku --max-turns 1 \
  --output-format stream-json --verbose --debug-file <scratch>/run/debug-B.log
```

**Observed**

```text
== claude version
2.1.318 (Claude Code)
== step 1: marketplace, v1 tree, install with provider=auto
Adding marketplace…✔ Successfully added marketplace: options-probe-market (declared in user settings)
Installing plugin "options-probe@options-probe-market"...✔ Successfully installed plugin: options-probe@options-probe-market (scope: user)
== step 2: stored value after the install
pluginConfigs[options-probe@options-probe-market]: {"options": {"provider": "auto"}}
== step 3: control turn A
turn A: claude exit status 1
[DEBUG] hooks module options-probe@options-probe-market loaded (worker, environment 1, tier user); events: session.start
[DEBUG] hooks module options-probe@options-probe-market session.start settled in 232.8ms (worker hop, next() included)
turn A failed or showed a sign-in marker, but the mod's line is in the log; the run goes on
log A: options-probe 1.0.0 {"provider":"auto"}
version=1.0.0 provider='auto' gateway='<absent>' option keys=['provider']
control A: valid, the stored auto reached the mod
== step 4: v2 tree, marketplace update, plugin update
Updating marketplace: options-probe-market...Validating local marketplace
✔ Successfully updated marketplace: options-probe-market
marketplace update exit status: 0
Checking for updates for plugin "options-probe@options-probe-market"…
✔ Plugin "options-probe" updated from 1.0.0 to 2.0.0 for scope user. Restart to apply changes.
plugin update exit status: 0
== step 5: turn B
turn B: claude exit status 1
[DEBUG] hooks module options-probe@options-probe-market loaded (worker, environment 1, tier user); events: session.start
[DEBUG] hooks module options-probe@options-probe-market session.start settled in 2.4ms (worker hop, next() included)
turn B failed or showed a sign-in marker, but the mod's line is in the log
log B: options-probe 2.0.0 {"provider":"typesafe","gateway":"direct"}
version=2.0.0 provider='typesafe' gateway='direct' option keys=['gateway', 'provider']
turn B: the copy ran version 2.0.0
== step 6: stored value after the update
pluginConfigs[options-probe@options-probe-market]: {"options": {"provider": "auto"}}
```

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
