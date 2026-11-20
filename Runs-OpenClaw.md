Runs of model-router in OpenClaw. Newest first. [Home](Home) holds the entry template.

## 2026-11-20 · A spawned session routes with the limit and the outcome taken from the core

OpenClaw 2026.11.1 · branch `claude/shared-harness-parts-13c4af` at `ffd3e0e` · live

**Question.** With the handler racing its deadline through the core's limit, taking the model, the effort and the line from the core's outcome, collecting the keys by the core's rule and passing a clock to the scoring call, does one `sessions_spawn` in OpenClaw get routed by a real scoring call?

**Verdict.** The spawn is routed: the scoring call returns a decision, the Gateway's console holds the line with the level, the model, the effort, both probabilities, the provider, the Jev model and the token counts, and the tool's answer names the same model as applied.

**Command**

```sh
# Every command ran with OPENCLAW_HOME, OPENCLAW_STATE_DIR and OPENCLAW_CONFIG_PATH set to a fresh home and standard input closed.
openclaw config set gateway.mode local
openclaw config set gateway.bind loopback
openclaw config set gateway.port <port> --strict-json
openclaw config set gateway.auth.mode token
openclaw config set gateway.tools.allow '["sessions_spawn"]' --strict-json
openclaw config set agents.defaults.model.primary openrouter/openai/gpt-4.1
openclaw config set plugins.load.paths '["<checkout>/plugins/model-router-openclaw"]' --strict-json
openclaw config set plugins.entries.model-router-openclaw.config.small_model openrouter/openai/gpt-4.1-mini
# The same value for middle_model and large_model.
openclaw plugins enable model-router-openclaw --accept-capabilities
# The provider keys came from the environment, and the Gateway token from OPENCLAW_GATEWAY_TOKEN.
openclaw gateway run --port <port> --bind loopback --auth token
curl -sS -X POST http://127.0.0.1:<port>/tools/invoke \
  -H "Authorization: Bearer <token>" -H 'Content-Type: application/json' \
  --data '{"tool":"sessions_spawn","args":{"task":"Read the file sample.json in your workspace folder and report the value of its color field in one short sentence."}}'
# Then SIGTERM to the Gateway this run started.
```

**Observed**

```text
The Gateway's console:
[plugins] model-router L0 openrouter/openai/gpt-4.1-mini · medium · p=0.92/0.96 · typesafe jev-1.14.0 · 691/30 tok

The answer of /tools/invoke, in part:
"status": "accepted"
"resolvedModel": "openrouter/openai/gpt-4.1-mini"
"resolvedProvider": "openrouter"
"modelApplied": true
```

## 2026-11-19 · A spawned session routes through the plugin's own transport

OpenClaw 2026.11.1 · branch `claude/own-transport-d96ec0` at `f631cf1` · live

**Question.** With the scoring request sent by the plugin's own transport and no TypeSafe SDK, does one `sessions_spawn` in OpenClaw get routed by a real scoring call?

**Verdict.** The spawn is routed: the scoring call returns a decision, the Gateway's console holds the line with the level, the model, the effort, both probabilities, the Jev model and the token counts, and the tool's answer names the same model as applied.

**Command**

```sh
# Every command ran with OPENCLAW_HOME, OPENCLAW_STATE_DIR and OPENCLAW_CONFIG_PATH set to a fresh home and standard input closed.
openclaw config set gateway.mode local
openclaw config set gateway.bind loopback
openclaw config set gateway.port <port> --strict-json
openclaw config set gateway.auth.mode token
openclaw config set gateway.tools.allow '["sessions_spawn"]' --strict-json
openclaw config set agents.defaults.model.primary openrouter/openai/gpt-4.1
openclaw config set plugins.load.paths '["<checkout>/plugins/model-router-openclaw"]' --strict-json
openclaw config set plugins.entries.model-router-openclaw.config.small_model openrouter/openai/gpt-4.1-mini
# The same value for middle_model and large_model.
openclaw plugins enable model-router-openclaw --accept-capabilities
# The provider keys and the Gateway token came from the environment.
openclaw gateway run --port <port> --bind loopback --auth token
curl -sS -X POST http://127.0.0.1:<port>/tools/invoke \
  -H "Authorization: Bearer <token>" -H 'Content-Type: application/json' \
  --data '{"tool":"sessions_spawn","args":{"task":"Read the file sample.json in your workspace folder and report the value of its color field in one short sentence."}}'
# Then SIGTERM to the Gateway this run started.
```

**Observed**

```text
The Gateway's console:
[plugins] model-router L0 openrouter/openai/gpt-4.1-mini · medium · p=0.89/0.96 · jev jev-1.14.0 · 691/30 tok

The answer of /tools/invoke, in part:
"status": "accepted"
"resolvedModel": "openrouter/openai/gpt-4.1-mini"
"resolvedProvider": "openrouter"
"modelApplied": true
```
