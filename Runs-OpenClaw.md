Runs of model-router in OpenClaw. Newest first. [Home](Home) holds the entry template.

## 2026-11-21 · A manifest with a gateway setting and two key settings, and a new command

OpenClaw 2026.11.1 · branch `main` at `a3a199f` · live

**Question.** Does a manifest that adds a `gateway` string setting and two secret key settings load with no diagnostic, does `openclaw config set` accept a value for each of them under `additionalProperties: false`, and does a command added beside the plugin's two commands register in a running Gateway?

**Verdict.** The manifest with the three settings loaded, its one diagnostic being the provenance warning; `config set` took a value for each setting and declined an undeclared key; and the added command registered in the running Gateway beside the plugin's two, though no chat turn ran, so no command was called.

**Command**

```sh
# Every command ran with OPENCLAW_HOME, OPENCLAW_STATE_DIR and OPENCLAW_CONFIG_PATH set to a fresh home, with OPENCLAW_DISABLE_BONJOUR, OPENCLAW_NO_RESPAWN, OPENCLAW_SKIP_CHANNELS, OPENCLAW_SKIP_CRON and OPENCLAW_NO_AUTO_UPDATE set to 1, and standard input closed.
# The plugin was a copy of the built plugin folder: its manifest got the three settings, and its entry registered one more command.
openclaw config set gateway.mode local
openclaw config set gateway.bind loopback
openclaw config set gateway.port <port> --strict-json
openclaw config set gateway.auth.mode token
openclaw config set update.checkOnStart false --strict-json
openclaw config set discovery.mdns.mode off
openclaw config set logging.level debug
openclaw config set logging.file <home>/gateway-file.log
openclaw config set plugins.load.paths '["<scratch>/plugin"]' --strict-json
openclaw plugins enable model-router-openclaw --accept-capabilities
openclaw config set plugins.entries.model-router-openclaw.config.gateway auto
openclaw config set plugins.entries.model-router-openclaw.config.openai_api_key <value>
openclaw config set plugins.entries.model-router-openclaw.config.google_api_key <value>
openclaw config get plugins.entries.model-router-openclaw.config.gateway
openclaw config validate
openclaw plugins inspect model-router-openclaw --runtime --json
openclaw plugins doctor
OPENCLAW_GATEWAY_TOKEN=<token> openclaw gateway run --port <port> --bind loopback --auth token --verbose
# After the Gateway has stopped:
openclaw config set plugins.entries.model-router-openclaw.config.not_declared x
```

**Observed**

```text
Updated plugins.entries.model-router-openclaw.config.gateway. Change will apply without restarting the gateway.
Updated plugins.entries.model-router-openclaw.config.openai_api_key. Change will apply without restarting the gateway.
Updated plugins.entries.model-router-openclaw.config.google_api_key. Change will apply without restarting the gateway.
auto
Config valid: $OPENCLAW_HOME/state/openclaw.json

{
  "status": "loaded",
  "imported": true,
  "enabled": true,
  "contracts.tools": [
    "model_router_config"
  ],
  "diagnostics": [
    {
      "level": "warn",
      "pluginId": "model-router-openclaw",
      "source": "<scratch>/plugin/index.js",
      "message": "OpenClaw can't verify where this plugin came from. Review it with 'openclaw plugins inspect model-router-openclaw'. Adding it to plugins.allow lets it load, but does not make it trusted. If it's an official plugin, reinstall it from its official npm package or its official ClawHub listing to enable trusted features. reason=record-missing; registryPath=\"<home>/state/state/openclaw.sqlite\"; origin=\"config\"; installSource=null; installSpec=null."
    }
  ],
  "commands": []
}

Diagnostics:
- model-router-openclaw: OpenClaw can't verify where this plugin came from. Review it with 'openclaw plugins inspect model-router-openclaw'. Adding it to plugins.allow lets it load, but does not make it trusted. If it's an official plugin, reinstall it from its official npm package or its official ClawHub listing to enable trusted features. reason=record-missing; registryPath="<home>/state/state/openclaw.sqlite"; origin="config"; installSource=null; installSpec=null.

Gateway exit status: 0
Registered plugin command: /model-router-provider (plugin: model-router-openclaw)
Registered plugin command: /model-router-scope (plugin: model-router-openclaw)
Registered plugin command: /model-router-gateway (plugin: model-router-openclaw)
[gateway] [plugins] OpenClaw can't verify where this plugin came from. Review it with 'openclaw plugins inspect model-router-openclaw'. Adding it to plugins.allow lets it load, but does not make it trusted. If it's an official plugin, reinstall it from its official npm package or its official ClawHub listing to enable trusted features. reason=record-missing; registryPath="<home>/state/state/openclaw.sqlite"; origin="config"; installSource=null; installSpec=null. (plugin=model-router-openclaw, source=<scratch>/plugin/index.js)
[gateway] http server listening (16 plugins: …, model-router-openclaw, …; 2.4s)

Config change declined. No settings were saved.
Config validation failed: plugins.entries.model-router-openclaw.config: invalid config: must not have additional properties: "not_declared"
```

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
