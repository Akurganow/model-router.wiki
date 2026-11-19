Runs of model-router in Hermes Agent. Newest first. [Home](Home) holds the entry template.

## 2026-11-19 · A delegated task routes through the plugin's own transport

Hermes v0.23.2 · branch `claude/own-transport-d96ec0` at `f631cf1` · live

**Question.** With the scoring request sent by the plugin's own transport and no TypeSafe SDK, does one delegated task in Hermes get routed by a real scoring call?

**Verdict.** The task is routed: the scoring call returns a decision, and both `agent.log` and the task's `route.label` hold the line with the level, the model, the effort, both probabilities, the Jev model and the token counts.

**Command**

```sh
# Every command ran with HERMES_HOME set to a fresh home and standard input closed.
hermes plugins install "file://<checkout>#plugins/model-router-hermes" --enable
hermes config set delegation.backend model-router
hermes config set plugins.entries.model-router-hermes.settings.small_model '{"provider": "openrouter", "model": "google/gemini-2.5-flash"}'
# The same value for middle_model and large_model. The two scoring keys went into the home's .env.
hermes -z "<call delegate_task once with one task and print the raw result>" -m google/gemini-2.5-flash --provider openrouter -t delegation --ignore-rules --usage-file <file>
hermes gateway stop
```

**Observed**

```text
agent.log:
INFO hermes_plugins.model_router_hermes.router: model-router L0 google/gemini-2.5-flash · medium · p=0.87/0.90 · jev jev-1.14.0 · 756/30 tok

The delegate_task result of the turn, results[0].route.label:
model-router L0 google/gemini-2.5-flash · medium · p=0.87/0.90 · jev jev-1.14.0 · 756/30 tok
```
