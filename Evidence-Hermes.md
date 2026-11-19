Evidence for the facts about Hermes Agent that the repository states in [docs/clients.md](https://github.com/Akurganow/model-router/blob/main/docs/clients.md). A heading here matches a heading there.

## Hermes project skills and home

Read at Hermes Agent 0.23.2 on 2026-11-19.

- Project skills are read from `.hermes/skills` and `.agents/skills` under the project root, only for a trusted root, and the trust list is empty by default.
  Source: [`skill_utils.py` L511–L517](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/agent/skill_utils.py#L511-L517), [L575–L601](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/agent/skill_utils.py#L575-L601), [`config_defaults.py` L1409](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/hermes_cli/config_defaults.py#L1409)
- `HERMES_HOME` names the Hermes home.
  Source: [`hermes_constants.py` L263–L264](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/hermes_constants.py#L263-L264)
  Documentation: [`environment-variables.md` L121](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/website/docs/reference/environment-variables.md#L121)
- An install from `file://<repository>#<folder>` clones the repository and takes the committed `HEAD`.
  Source: [`plugins_cmd_git.py` L219–L258](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/hermes_cli/plugins_cmd_git.py#L219-L258), [`plugins_cmd.py` L300–L323](https://github.com/NousResearch/hermes-agent/blob/ae2a81ccc00e9b7c06301523e5bb09608397149c/hermes_cli/plugins_cmd.py#L300-L323)

## Hermes Agent

Read at Hermes v0.23.0 on 2026-11-06. Every source link is a permalink at commit `2bd378ed1b8d`, the commit of tag `v0.23.0`, unless the item says otherwise.

- Where the documentation lives.
  Documentation: the Markdown under `website/docs/` in `NousResearch/hermes-agent`, published at hermes-agent.nousresearch.com/docs. The documentation pages named on this page were read on 2026-11-06, as Markdown at tag `v0.23.0`.
- Files unchanged between v0.22.7 and v0.23.0.
  Hermes v0.22.7 is commit `b200f5bc60e3`. Between v0.22.7 and v0.23.0, the delegation, plugin, registrar, manifest, host, constants and `secret_scope` files are unchanged. The two exceptions are an additive `delegation.prefix_stagger_seconds` setting in `tools/delegate_tool_config.py` and one entry added to the public-import list.
  Seen: `git diff v0.22.7 v0.23.0` over those files, 2026-11-06
- How the probe runs were set up.
  Seen: the probe facts ran on Hermes v0.22.7 on a fresh Hermes home with a scrubbed environment, through a probe plugin named `probe-router`. It was a `DelegationProvider` that records what `route_task` sees and returns a route. Its live turns used `hermes -z "<call delegate_task once …>" -m google/gemini-2.5-flash --provider openrouter -t delegation --ignore-rules --usage-file <file>`. The other probe calls ran in a Python process of that Hermes with its network functions blocked, or inside such a turn.
  Seen: the facts marked Hermes v0.23.0 ran on a fresh Hermes home too, with the `hermes` command of that release.

## Hermes install and update

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- `hermes plugins install` takes a catalog name, `user/repo` or a path; third-party plugins are off until enabled; the install asks `Enable 'name' now? [y/N]`.
  Documentation: [Plugins, Plugins are opt-in](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#plugins-are-opt-in-with-a-few-exceptions), read on 2026-11-06, [Managing plugins](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#managing-plugins), read on 2026-11-06
- `--ref <40-character commit>` pins an install.
  Documentation: [Plugins, Plugins are opt-in](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#plugins-are-opt-in-with-a-few-exceptions), read on 2026-11-06
- `hermes plugins update <name>` pulls the latest code and scans it first.
  Documentation: [Managing plugins](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#managing-plugins), read on 2026-11-06, [Install-time security scanning](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#install-time-security-scanning), read on 2026-11-06
- Hermes checks `requires_hermes` before it imports a plugin.
  Source: [`plugins_manifest.py` L502–L510](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugins_manifest.py#L502-L510)
- `ctx.register_delegation_provider(provider)` takes an instance of `DelegationProvider`.
  Source: [`plugins_registrars.py` L85–L90](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugins_registrars.py#L85-L90), [`plugins.py` L345–L374](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugins.py#L345-L374)
- A delegation backend change applies from the next session.
  Documentation: [Delegation provider plugins, Picker metadata and switching backends](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#picker-metadata-and-switching-backends), read on 2026-11-06
- A configured backend that no enabled plugin provides fails closed.
  Documentation: [Delegation provider plugins](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin), read on 2026-11-06
  Source: [`delegation_registry.py` L107–L134](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_registry.py#L107-L134)
- `hermes plugins install file://<repo>#plugins/<name> --enable` with standard input closed installed and enabled a plugin from a subfolder.
  Seen: Hermes v0.22.7, a probe plugin installed from a `file://` clone of a local repository, 2026-11-06
  Seen: Hermes v0.23.0, this repository's plugin installed the same way, which printed `Plugin model-router-hermes enabled.`, `hermes plugins list --plain --no-bundled` listed `model-router-hermes` as enabled, from the user source, and `hermes config set delegation.backend model-router` followed by `hermes config get delegation.backend` printed `model-router`, 2026-11-06
- `hermes plugins capabilities` and `hermes plugins doctor` on the installed plugin.
  Seen: Hermes v0.23.0, after the install above, 2026-11-06

## Hermes package files

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- A plugin folder holds `plugin.yaml` and `__init__.py` with `register(ctx)`; the manifest keys; `provides_tools` does not decide whether tools load.
  Documentation: [Build a Hermes plugin, Write the manifest](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#step-2-write-the-manifest), read on 2026-11-06, [Manifest v2 reference](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#manifest-v2-reference), read on 2026-11-06
- `config_schema` describes the keys under `plugins.entries.<id>.settings`; its types; a `secret` entry names its `.env` variable with `env:`.
  Documentation: [Manifest v2 reference](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#manifest-v2-reference), read on 2026-11-06, [Settings form in the Desktop](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#settings-form-in-the-desktop), read on 2026-11-06
- This repository's `plugin.yaml` holds JSON text, which is valid YAML, and `hermes plugins validate` parsed it.
  Seen: Hermes v0.23.0, `hermes plugins validate plugins/model-router-hermes`, 2026-11-06
- The plugin registers its skill folders with `ctx.register_skill`; the agent loads a plugin skill as `skill_view("<plugin>:<skill>")`.
  Documentation: [Build a Hermes plugin, Bundle skills](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#bundle-skills), read on 2026-11-06

## Hermes registration and settings

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- `ctx.get_config(key, default)` reads `plugins.entries.<plugin id>.settings.<key>`; `ctx.set_config(key, value)` writes one value.
  Source: [`plugins.py` L266–L280](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugins.py#L266-L280)
- `hermes config set plugins.entries.model-router-hermes.settings.small_model '{"provider": "openrouter", "model": "openai/gpt-4.1-mini"}'` stored a mapping with those two fields.
  Seen: Hermes v0.23.0, a fresh Hermes home, 2026-11-06
- A `secret` entry never reaches `config.yaml`; the plugin reads it with `get_secret(NAME)` from `agent.secret_scope`.
  Documentation: [Settings form in the Desktop](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins#settings-form-in-the-desktop), read on 2026-11-06
  Source: [`secret_scope.py` L230–L261](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/secret_scope.py#L230-L261)
- `get_secret("TYPESAFE_API_KEY")` returned the value from the Hermes home's `.env`, in process and in the plugin host.
  Seen: Hermes v0.22.7, a probe plugin, `plugins.isolation: host` and in process, 2026-11-06
- `ctx.get_config("probe_setting")` returned the value from `plugins.entries.probe-router.settings`, in process and in the plugin host.
  Seen: Hermes v0.22.7, the probe plugin, 2026-11-06
- A plugin slash command's handler runs in the gateway process that owns the session.
  Documentation: [Plugins, What plugins can do](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#what-plugins-can-do), read on 2026-11-06
- Hermes names `api_server`, `cli`, `codex`, `desktop`, `gateway`, `kanban`, `local`, `msgraph_webhook`, `tool`, `tui` and `webhook` as surfaces that are not a human messaging channel.
  Source: [`session_context.py` L197–L203](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/gateway/session_context.py#L197-L203)
- With no saved tool selection, a plugin's toolset is on by default.
  Documentation: [Plugins, Plugins are opt-in](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#plugins-are-opt-in-with-a-few-exceptions), read on 2026-11-06

## Hermes routing and refusals

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- `DelegationProvider` is an abstract class: `name`, `route_task(task, config)`, `is_available()`, and `config` is the `delegation` section.
  Documentation: [Delegation provider plugins, The interface](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#the-interface), read on 2026-11-06
  Source: [`delegation_provider.py` L62–L110](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L62-L110)
- `route_task` gets `{goal, context, index}` plus the parameters the backend declared.
  Source: [`delegate_tool_routes.py` L299](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L299)
  Seen: Hermes v0.22.7, the probe plugin saw the task keys `context, goal, index`, and `context` was `None` when the model gave none, 2026-11-06
- The `config` argument held `api_key, api_mode, backend, backends, base_url, child_timeout_seconds, compression_threshold_tokens, fallback_providers, gateway_mode, independent_completions, inherit_mcp_toolsets, max_concurrent_children, max_iterations, max_spawn_depth, max_summary_chars, model, oneshot_max_children, orchestrator_enabled, provider, reasoning_effort, request_overrides, subagent_auto_approve, surface_child_process_notifications`.
  Seen: Hermes v0.22.7, the probe plugin, 2026-11-06
- A route may carry `model`, `provider`, `base_url`, `api_key`, `api_mode`, `request_overrides`, `reasoning_effort`, `service_tier`, `fallback_providers`, `profile` and `label`; Hermes's own default backend returns the `delegation` section without `service_tier`.
  Source: [`delegation_provider.py` L51–L54](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L51-L54), [`delegate_tool_routes.py` L103–L108](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L103-L108), [`plugins/delegation/default/__init__.py` L32–L34](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/plugins/delegation/default/__init__.py#L32-L34)
- A returned route resolves through the credential resolver of the `delegation` section.
  Source: [`delegate_tool_routes.py` L233–L238](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L233-L238), [`delegate_tool_config.py` L478–L488](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_config.py#L478-L488)
- A child's effort is the route's effort, else `delegation.reasoning_effort`, else the parent's level.
  Source: [`delegate_tool_config.py` L552–L560](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_config.py#L552-L560), [`delegate_tool_routes.py` L255–L265](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L255-L265)
- A child pinned by provider, endpoint or model gets no fallback providers unless `delegation.fallback_providers` declares them.
  Source: [`config_defaults.py` L1318–L1322](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/config_defaults.py#L1318-L1322)
- A raise from `route_task` refuses that task.
  Documentation: [Delegation provider plugins, Refusals are per task](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#refusals-are-per-task), read on 2026-11-06
  Source: [`delegate_tool_routes.py` L103–L108](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L103-L108), [L288–L306](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L288-L306), [L309–L332](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L309-L332)
- Hermes routes the tasks of a call in one loop, in index order, and puts no timeout around `route_task`.
  Source: [`delegate_tool_routes.py` L325–L331](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L325-L331), [`delegate_tool.py` L613](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool.py#L613), [L654](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool.py#L654), [`tool_executor.py` L856](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/tool_executor.py#L856)
  Seen: Hermes v0.22.7, under `plugins.isolation: host`, task 1 started 1747 ms after task 0, which included the host's cold start, 2026-11-06
- The main agent's turn is not routed through the provider.
  Documentation: [Delegation provider plugins](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin), read on 2026-11-06
  Source: [`delegate_tool.py` L507–L518](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool.py#L507-L518)
- `label` is short text shown with the child's progress and result; a routed result entry carries `route`.
  Documentation: [Delegation provider plugins, Result route](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#result-route), read on 2026-11-06
  Source: [`delegation_provider.py` L29](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L29)
- A delegated task takes the routed model and effort.
  Seen: Hermes v0.22.7, the probe plugin, `hermes -z "<call delegate_task once …>" -m google/gemini-2.5-flash --provider openrouter -t delegation --ignore-rules --usage-file <file>` under a 330 s alarm, once for each turn, 2026-11-06
- This repository's plugin routed a real call.
  Seen: Hermes v0.22.7, the plugin installed with `hermes plugins install "file://<clone>#plugins/model-router-hermes" --enable` on a fresh Hermes home and set up as its README says, `hermes -z "<call delegate_task once with two tasks …>" -m openai/gpt-6-luna --provider openrouter -t delegation --ignore-rules --usage-file <file>` under a 400 s alarm, once for each mode, 2026-11-06, repeated after the request began to key the models by slot and the reply dropped the level
- Hermes maps a requested effort that a wire does not support to the nearest weaker supported level.
  Source: [`reasoning_effort.py` L127–L139](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/reasoning_effort.py#L127-L139)

## Hermes task parameters

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06. The two items marked "at v0.23.1" read the source at Hermes v0.23.1, commit `3b421578588243f920886e6fe79a6faa87ea026e`. The runs are dated in their `Seen:` lines.

- `DelegationProvider.task_parameters(config)` and `description(config)` merge into `delegate_task`'s schema and must give the same bytes for the same `config`.
  Source: [`delegation_provider.py` L86–L101](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L86-L101), [`delegate_tool.py` L763–L772](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool.py#L763-L772)
  Documentation: [Delegation provider plugins, Prompt caching](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#prompt-caching), read on 2026-11-06
- Both methods exist from Hermes v0.22.5; they are unchanged in v0.22.6, v0.23.0 and v0.23.1.
  Seen: `git log --diff-filter=A -- agent/delegation_provider.py` and `git diff v0.22.6 v0.23.1 -- agent/delegation_provider.py tools/delegate_tool_routes.py` in a clone of `NousResearch/hermes-agent`, 2026-11-11
- A parameter name must match `^[a-z][a-z0-9_]{0,63}$` and stay out of the reserved names.
  Source: [`delegate_tool_routes.py` L26](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L26), [L60–L78](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L60-L78), [`delegation_provider.py` L45–L48](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L45-L48)
  Seen: Hermes v0.23.0, a probe that declared `model` and `Effort` logged `task parameter 'model' refused (reserved or invalid name)` and the same for `Effort`, 2026-11-11
- Before `route_task`, Hermes checks only three things; it checks no `type`.
  Source: [`delegate_tool_routes.py` L96–L100](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L96-L100), [L288–L306](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L288-L306)
  Seen: Hermes v0.23.0, `plugins/model-router-hermes/tests/test_real_hermes.py` under Hermes's interpreter, 2026-11-11: `reasoning_effort: "max"` and `level: "2"` were refused with `must be one of`, `priority` was refused with `does not take 'priority'`, and `level: True` reached `route_task`
- The payload is `{goal, context, index}` plus each declared parameter whose value is not `None`.
  Source: [`delegate_tool_routes.py` L299](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L299)
  Seen: Hermes v0.23.0, the same test file, 2026-11-11: a task with `description` and `reasoning_effort` reached `route_task` as `{goal, context: None, index: 0, description, reasoning_effort}`
- This repository's plugin declares `description`, `reasoning_effort` and `level`, and appends one line from `constants.json`.
  Seen: Hermes v0.23.0, `plugins/model-router-hermes/tests/test_real_hermes.py`, 2026-11-11
- A session routes on the backend its `delegate_task` schema was built from.
  Documentation: [`delegation-provider-plugin.md` L171–L188](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/website/docs/developer-guide/delegation-provider-plugin.md#L171-L188)
- A real delegating model filled the parameters.
  Seen: Hermes v0.23.0, the plugin installed from this branch with `hermes plugins install "file://<clone>#plugins/model-router-hermes" --enable` on a fresh Hermes home, `hermes -z "<call delegate_task once with two tasks …>" -m qwen/qwen3.7-flash --provider openrouter -t delegation --ignore-rules --usage-file <file>` under a 400 s alarm, 2026-11-11
- Under `plugins.isolation: host`, the parent builds a `DelegationProvider` whose methods run in the plugin host.
  Source: [`plugin_isolation.py` L63–L78](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/hermes_cli/plugin_isolation.py#L63-L78), at v0.23.1
- A route without a `fallback_providers` of its own takes `delegation.fallback_providers`.
  Source: [`delegate_tool_routes.py` L224–L230](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/delegate_tool_routes.py#L224-L230)
- A route may name a `profile`, which runs the child as another Hermes profile.
  Source: [`delegation_provider.py` L25–L28](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/agent/delegation_provider.py#L25-L28), [`delegation_provider.py` L81–L86](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/agent/delegation_provider.py#L81-L86), at v0.23.1

## Hermes question tool

Read at Hermes v0.23.1 (commit `3b421578588243f920886e6fe79a6faa87ea026e`). These facts are source readings, not a live run. `tools/clarify_tool.py` and `toolsets.py` were compared at v0.22.6, v0.22.7 and v0.23.0, and the tool name, schema and toolset entries match.

- The tool is `clarify`, in the toolset `clarify`.
  Source: [`clarify_tool.py` L217–L224](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/clarify_tool.py#L217-L224)
- A call takes 1 to 5 `questions`.
  Source: [`clarify_tool.py` L159–L212](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/clarify_tool.py#L159-L212)
- `clarify` is in `_HERMES_CORE_TOOLS`.
  Source: [`toolsets.py` L11–L36](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/toolsets.py#L11-L36)
- It works in the CLI, the TUI, Desktop and the messaging platforms.
  Source: [CLI `cli_modal_mixin.py` L909–L962](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/hermes_cli/cli_modal_mixin.py#L909-L962), [TUI `agent_callbacks.py` L168](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tui_gateway/agent_callbacks.py#L168), [messaging `run_turn_runner.py` L597–L634](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/gateway/run_turn_runner.py#L597-L634)
  Documentation: [Desktop `tools-reference.md` L38–L42](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/website/docs/reference/tools-reference.md#L38-L42)
- The editor integration (`hermes-acp`) and the API server (`hermes-api-server`) exclude it.
  Source: [`toolsets.py` L186–L190](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/toolsets.py#L186-L190), [L191–L195](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/toolsets.py#L191-L195)
- Cron runs disable it.
  Source: [`scheduler.py` L418–L430](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/cron/scheduler.py#L418-L430)
- Children of `delegate_task` cannot call it.
  Source: [`delegate_tool.py` L694–L700](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/delegate_tool.py#L694-L700)
- Single-query mode (`hermes chat -q`) returns `outcome: "undelivered"` at once.
  Source: [`cli_agent_setup_mixin.py` L15–L25](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/hermes_cli/cli_agent_setup_mixin.py#L15-L25)

## Hermes runtime, logs and environment

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- A `hermes -z` turn on a home with no gateway starts one.
  Source: [`gateway_launchd_runtime.py` L1–L13](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/gateway_launchd_runtime.py#L1-L13)
  Seen: Hermes v0.22.7, 2026-11-06
- The gateway keeps the plugin loaded between CLI turns.
  Seen: Hermes v0.22.7, 2026-11-06
- Under `plugins.isolation: host`, the provider ran in `python3 -m hermes_cli.plugin_host_child`.
  Documentation: [Plugins, Running plugins out of process](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#running-plugins-out-of-process-pluginsisolation), read on 2026-11-06, [Delegation provider plugins, Process isolation](https://hermes-agent.nousresearch.com/docs/developer-guide/delegation-provider-plugin#process-isolation), read on 2026-11-06
  Seen: Hermes v0.22.7, 2026-11-06
- `hermes_constants.find_node_executable("node")` reads the Node that Hermes's package manager selected.
  Source: [`hermes_constants.py` L575–L613](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_constants.py#L575-L613)
  Seen: Hermes v0.22.7, 2026-11-06
- Hermes writes `agent.log` at INFO and above; the plugin host sets its own log level.
  Source: [`hermes_logging.py` L3](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_logging.py#L3), [L360–L369](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_logging.py#L360-L369), [L396–L397](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_logging.py#L396-L397), [`plugin_host_child.py` L600–L601](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugin_host_child.py#L600-L601)
- Hermes runs natively on Windows 10 and Windows 11, without WSL; a program started with a replaced environment on Windows needs `SYSTEMROOT`.
  Documentation: [Windows (Native) Guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-native), read on 2026-11-06, [`windows-native.md` L10](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/website/docs/user-guide/windows-native.md#L10), [Python `subprocess`, Popen constructor](https://docs.python.org/3/library/subprocess.html#popen-constructor), read on 2026-11-06
  Source: [`hermes_constants.py` L585–L586](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_constants.py#L585-L586), [L605–L612](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_constants.py#L605-L612), read on 2026-11-06
- `NODE_USE_ENV_PROXY=1` makes Node parse `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY` at start-up.
  Documentation: [Node.js command-line API, `NODE_USE_ENV_PROXY=1`](https://nodejs.org/docs/latest/api/cli.html#node_use_env_proxy1), read on 2026-11-06

## Hermes install scan and validate

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- Every `hermes plugins install` and `hermes plugins update` scans the plugin tree before it activates it.
  Documentation: [Plugins, Install-time security scanning](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins#install-time-security-scanning), read on 2026-11-06
  Source: [`skills_guard.py` L953–L956](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/skills_guard.py#L953-L956)
- A medium finding alone is `safe`; the rule `python_subprocess` is medium severity.
  Source: [`skills_guard.py` L384–L385](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/skills_guard.py#L384-L385), [`plugin_guard.py` L383–L391](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/plugin_guard.py#L383-L391)
- `scan_plugin` over `plugins/model-router-hermes` gave the verdict `safe` with one finding.
  Seen: Hermes v0.23.0, `tools.plugin_guard.scan_plugin` over the plugin folder, 2026-11-06
- A probe plugin that shipped a copy of the OpenClaw esbuild bundle gave one medium finding, and its first install attempt was blocked as `dangerous` by a key-shaped literal.
  Source: [`threat_patterns.py` L102–L104](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/tools/threat_patterns.py#L102-L104)
  Seen: Hermes v0.22.7, 2026-11-06
- `hermes plugins validate plugins/model-router-hermes` passed with 15 checks marked passed and one warning.
  Seen: Hermes v0.23.0, 2026-11-06, before the plugin dropped those imports
- The admission lint lists a plugin's imports of private Hermes modules with file and line.
  Source: [`plugin_validate_private_imports.py` L1–L9](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugin_validate_private_imports.py#L1-L9), [L27–L68](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/hermes_cli/plugin_validate_private_imports.py#L27-L68)
- A probe plugin's `hermes plugins validate` passed with one warning that listed four private core imports.
  Seen: Hermes v0.22.7, 2026-11-06

## Hermes CI

Read at Hermes v0.23.0 (commit `2bd378ed1b8d`) on 2026-11-06.

- The `hermes` job runs the plugin's tests, validates and installs the plugin, and runs the tests again under Hermes's own interpreter.
  Source: `.github/workflows/ci.yml`, job `hermes`
- The `setup-hermes` action clones the release tag, checks that `HEAD` equals the pinned commit, and pins a release tag and its commit.
  Source: `.github/actions/setup-hermes/action.yml`; CONTRIBUTING.md, Dependencies
- The tests of the plugin call each handler and the router directly with a fake Hermes API, and one test file runs only under Hermes's interpreter.
  Source: `plugins/model-router-hermes/tests/`
  Documentation: [`delegation-provider-plugin.md` L203–L209](https://github.com/NousResearch/hermes-agent/blob/2bd378ed1b8d6bf2192cb26e0a55ff3091e6bd19/website/docs/developer-guide/delegation-provider-plugin.md#L203-L209)
