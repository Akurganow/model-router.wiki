Evidence for the facts about OpenClaw that the repository states in [docs/harnesses.md](https://github.com/Akurganow/model-router/blob/main/docs/harnesses.md). A heading here matches a heading there.

## OpenClaw

Read at OpenClaw 2026.10.10, commit `d48be80a6379`, on 2026-11-05.

- Where the links point.
  Documentation is the Markdown under `docs/` in `openclaw/openclaw`, published at docs.openclaw.ai.
  Every source link is a permalink at commit `d48be80a6379`, the commit `openclaw --version` of the 2026.10.10 release prints.
  It is two commits after tag `v2026.10.10` (`7dc3350cb9f0`), and the two change only `scripts/lib/update-compat-inventory.json`.
  The facts added on 2026-11-11 were also read at tag `v2026.11.3` (`847611dcaa3b`), where the cited files are unchanged.
- How the runs were set up.
  The runs were made at OpenClaw 2026.10.10 and 2026.11.1.
  A probe plugin and the built plugin loaded through `plugins.load.paths`, on a copy of the state folder.
  The packed tarball of the plugin installed through `npm-pack:`, and commands and chat turns went through `chat.send` over the Gateway WebSocket.
  CI installs the packed tarball through `npm-pack:` on the OpenClaw release that `.github/actions/setup-openclaw/package.json` pins.

## OpenClaw install and update

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- Install from npm only: `npm:` specs, bare package names and what an npm spec is.
  Documentation: [Install plugins, Sources and locators](https://docs.openclaw.ai/cli/plugins/install#sources-and-locators), [Hook packs and npm specs](https://docs.openclaw.ai/cli/plugins/install#hook-packs-and-npm-specs)
- A new arbitrary source warns first, and a non-interactive install needs `--force`.
  Documentation: [Install plugins, Install](https://docs.openclaw.ai/cli/plugins/install#install), [Manage plugins, Install plugins](https://docs.openclaw.ai/plugins/manage-plugins#install-plugins)
- `--accept-capabilities` for non-interactive commands, and the sources that always ask.
  Documentation: [Manage plugins, Capability consent](https://docs.openclaw.ai/plugins/manage-plugins#capability-consent)
- `plugins install` adds the plugin to `plugins.allow`, enables it and selects its slot, and `--no-enable`, a missing config and `plugins enable`.
  Documentation: [Install plugins, Install](https://docs.openclaw.ai/cli/plugins/install#install), [Manage plugins, Install plugins](https://docs.openclaw.ai/plugins/manage-plugins#install-plugins)
- Plugin commands apply through a running Gateway or save for the next start, `inspect --runtime --json` loads the plugin module, and the install's output.
  Documentation: [Manage plugins, Apply changes and inspect](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect)
  Seen: OpenClaw 2026.11.1, 2026-11-05, the `package` job's `npm-pack:` install printed `Installed plugin: model-router-openclaw` and `Saved for the next Gateway start.`
- `inspect --runtime` loads the plugin in `tool-discovery` mode, the mode list's wording for `tool-discovery` and `full`, and what this plugin registers in it.
  Source: [`plugins-inspect-command.ts` L125–L130](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-inspect-command.ts#L125-L130), [`status.ts` L284](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/status.ts#L284), [`loader-registration-plan.ts` L48–L50](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L48-L50), [`plugin-registration.types.ts` L494–L509](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-registration.types.ts#L494-L509)
  Source: this repository's `src/adapters/openclaw/index.ts` registers only the tool in `tool-discovery` mode
  Seen: OpenClaw 2026.10.10, `inspect --runtime --json` of the packed tarball listed `tools: ["model_router_config"]`, `hooks: []` and `commands: []`
- The fields of the `inspect --runtime --json` report.
  Seen: OpenClaw 2026.11.1, 2026-11-05, the `package` job installed the packed tarball and ran `openclaw plugins inspect model-router-openclaw --runtime --json`, and `scripts/check-openclaw-install.ts` read the report and passed; the report held the plugin id, the package name and the package version, status `loaded`, `imported` and `enabled` true, `model_router_config` in `contracts.tools` and no diagnostics; the script then called the installed bundle's `register()` on a recording API in `full` mode, and the bundle registered the hook, the config tool and the two option commands
- Gateway log lines for registered commands and hooks, the levels they log at, and one line for each command in each plugin load.
  Source: [`command-registration.ts` L377](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/command-registration.ts#L377), [`globals.ts` L6–L8](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/globals.ts#L6-L8), [`hook-runner-global.ts` L22–L27](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global.ts#L22-L27)
  Seen: OpenClaw 2026.10.10, the probe plugin's registration appeared in the Gateway log as `Registered plugin command: /probescope` when the Gateway loaded the plugin
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw gateway run --port <port> --bind loopback --auth token --verbose`. The console printed one line for each of the plugin's three commands. It printed `Registered plugin command: /dreaming (plugin: memory-core)` twice, once in each of two plugin loads.
- The `hybrid` reload mode replaces the plugin's runtime instance.
  Documentation: [Config hot reload](https://docs.openclaw.ai/gateway/configuration/hot-reload)
- `plugins install --link`, its capability consent and trust, and `plugins reload`.
  Documentation: [Install plugins, Local paths and bundle formats](https://docs.openclaw.ai/cli/plugins/install#local-paths-and-bundle-formats), [Manage plugins, Apply changes and inspect](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect)
- `plugins install npm-pack:<path.tgz>`, its managed npm project path and the tarball's place on the Gateway host.
  Documentation: [Install plugins, Archives](https://docs.openclaw.ai/cli/plugins/install#archives), [Install](https://docs.openclaw.ai/cli/plugins/install#install), `docs/cli/plugins/install.md`
  Seen: OpenClaw 2026.11.1, with `openclaw plugins install "npm-pack:$TARBALL" --force --accept-capabilities` and `openclaw plugins inspect model-router-openclaw --runtime --json`, 2026-11-05
- `plugins update <id>` reuses the tracked install spec.
  Documentation: [Manage plugins, Update plugins](https://docs.openclaw.ai/plugins/manage-plugins#update-plugins)
- `plugins disable <id>` toggles the config entry and keeps the installed files.
  Documentation: [Manage plugins, Enable and disable plugins](https://docs.openclaw.ai/plugins/manage-plugins#enable-and-disable-plugins)
- The info line when the manifest id differs from the package name, where it reaches the terminal and when it appears nowhere.
  Source: [`install-installed-package.ts` L109–L112](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/install-installed-package.ts#L109-L112), [`plugins-install-command.ts` L65–L69](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-install-command.ts#L65-L69), [`plugins-mutations.ts` L85–L93](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-methods/plugins-mutations.ts#L85-L93), [`plugins-command-helpers.ts` L7–L15](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-command-helpers.ts#L7-L15)
  Seen: OpenClaw 2026.10.10, an `npm-pack:` install printed no such line, 2026-11-06
- `openclaw logs --plain` and `--follow`.
  Documentation: [`openclaw logs`](https://docs.openclaw.ai/cli/logs)
- `openclaw config set`.
  Documentation: [`openclaw config`, Examples](https://docs.openclaw.ai/cli/config#examples)
- The Control UI settings page of a plugin, at `/settings/plugins/<plugin-id>`.
  Documentation: [Manage plugins, Use the Control UI](https://docs.openclaw.ai/plugins/manage-plugins#use-the-control-ui)

## OpenClaw package files

OpenClaw documentation read on 2026-11-05.

- A native plugin archive needs `openclaw.plugin.json`.
  Documentation: [Install plugins, Archives](https://docs.openclaw.ai/cli/plugins/install#archives)
- The required manifest fields `id` and `configSchema`, and the optional `uiHints` and `skills`.
  Documentation: [Plugin manifest, Top-level field reference](https://docs.openclaw.ai/plugins/manifest#top-level-field-reference)
- Config validation against `configSchema`, a rejected `config set` and a refused Gateway start.
  Documentation: [Plugin manifest, JSON Schema requirements](https://docs.openclaw.ai/plugins/manifest#json-schema-requirements)
  Seen: OpenClaw 2026.11.1 and 2026.10.10, 2026-11-13, the built plugin loaded through `plugins.load.paths` on a copy of the configuration; both versions alike; `openclaw config set plugins.entries.model-router-openclaw.config.unknown_model x/y` exited 1, saved nothing and printed `Config change declined. No settings were saved.` and `Config validation failed: plugins.entries.model-router-openclaw.config: invalid config: must not have additional properties: "unknown_model"`; with that key written into the config file by hand, `openclaw gateway run` refused to start, and `openclaw config validate` named the same cause and offered `openclaw doctor --fix`
- `activation.onStartup`.
  Documentation: [Manifest capabilities, activation reference](https://docs.openclaw.ai/plugins/manifest/capabilities#activation-reference)
- `contracts.tools`.
  Documentation: [Manifest capabilities, contracts reference](https://docs.openclaw.ai/plugins/manifest/capabilities#contracts-reference)
- `configContracts.secretInputs`; `openclaw config set` stores a plain string on such a path and asks for no SecretRef; a manifest whose `uiHints` mark such a key `sensitive` loads.
  Documentation: [Manifest config and secrets, secretInputs paths](https://docs.openclaw.ai/plugins/manifest/config-and-secrets#secretinputs-paths)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw config set plugins.entries.<id>.config.<key> <value>` with standard input closed, on two keys that the manifest lists under `configContracts.secretInputs` and marks `sensitive` in `uiHints`. Each command exited 0 and printed `Updated plugins.entries.<id>.config.<key>. Change will apply without restarting the gateway.` `openclaw config validate` printed `Config valid`, and `openclaw plugins inspect <id> --runtime --json` gave the status `loaded`. The run printed no hint, so it shows that the manifest loads and not what the hint does.
- The `openclaw` fields of `package.json`, and the two that OpenClaw enforces when it installs a non-bundled plugin.
  Documentation: [Plugin package.json, package.json fields that affect discovery](https://docs.openclaw.ai/plugins/manifest/package-json)
- A folder whose `package.json` names `openclaw.extensions` loads as a native package from those entry files, and OpenClaw reads no `rules` folder of it.
  Read at OpenClaw 2026.11.10 (commit `6ea542fd97e2`) on 2026-11-26.
  Source: [`discovery.ts` L661–L675](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/discovery.ts#L661-L675); only `src/plugins` and `src/agents` were searched for a reader of a `rules` folder
  Seen: OpenClaw 2026.11.1 on 2026-11-26, a Gateway with a stub model on the loopback interface that recorded each request, and one `openclaw agent --agent main -m <text> --json` turn, with the plugin loaded from the unpacked npm package, which holds `rules/model-router-briefs.md`, an always-apply rule for omp, and with the conversation grant unset. No request held the rule's text.

## OpenClaw entry and registration

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- `register(api)` stays synchronous, and handler priority.
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution)
- `api.on` options `matcher`, `priority` and `timeoutMs`.
  Documentation: [`reference.md` L34–L44](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L34-L44)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution)
  Seen: OpenClaw 2026.10.10, the probe plugin's `register` called `api.on("before_tool_call", handler, { matcher: ["sessions_spawn"], priority: 100, timeoutMs: 10000 })` and it was accepted
- A plain-object default export loads and registers.
  Seen: OpenClaw 2026.10.10, a probe plugin loaded through `plugins.load.paths`, then `openclaw plugins inspect <id> --json` printed status `loaded`
- The six values of `api.registrationMode`.
  Source: [`plugin-registration.types.ts` L503–L509](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-registration.types.ts#L503-L509)
  Documentation: [Registration mode](https://docs.openclaw.ai/plugins/sdk-entrypoints/registration-mode#registration-mode)
- The loader calls `register(api)` once per load.
  Source: [`loader-runtime-candidate.ts` L610–L619](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-candidate.ts#L610-L619), [`loader-registration-plan.ts` L39–L64](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L39-L64)
- The four modes a plugin that is not a channel meets.
  Source: [`loader-registration-plan.ts` L39–L64](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L39-L64)
- Gateway startup loads plugins in `full` mode.
  Source: [`server-plugins.ts` L440–L456](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugins.ts#L440-L456), [`server-core-runtime.ts` L446–L466](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-core-runtime.ts#L446-L466)
  Seen: OpenClaw 2026.10.10, the probe plugin logged `api.registrationMode` on each registration and read `full` when the Gateway loaded it
- A load with `activate: false` and no `runtimeSideEffects` runs in `discovery` mode and leaves the active registry alone.
  Source: [`loader-load-context.ts` L229–L231](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-load-context.ts#L229-L231), [`loader.ts` L18–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader.ts#L18-L20)
- An agent turn reuses or builds a registry.
  Source: [`runtime-plugins.ts` L308–L330](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/runtime-plugins.ts#L308-L330), [`prepared-model-runtime.inbound-registry.ts` L87–L117](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/prepared-model-runtime.inbound-registry.ts#L87-L117), [`loader-runtime-core.ts` L85–L114](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L85-L114)
  Seen: OpenClaw 2026.10.10, the probe plugin logged `api.registrationMode` on each registration and registered a second time with `discovery` after an agent turn
- When a prepared turn borrows from the Gateway registry.
  Source: [`prepared-model-runtime.inbound-registry.ts` L63–L78](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/prepared-model-runtime.inbound-registry.ts#L63-L78), [`loader-runtime-core.ts` L105–L113](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L105-L113), [`loader-runtime-core.ts` L479](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L479)
- A borrowed plugin skips `register` in that load, and its tools, hooks and commands are copied into the borrowing registry.
  Source: [`loader-runtime-core.ts` L539–L549](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L539-L549), [`registry-contributions.ts` L38–L99](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-contributions.ts#L38-L99), [`registry-empty.ts` L4–L59](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-empty.ts#L4-L59)
- Chat dispatch reads commands from the current registry.
  Source: [`plugin-command-registry.ts` L6–L14](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-registry.ts#L6-L14), [`plugin-command-runtime.ts` L189–L197](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-runtime.ts#L189-L197), [`commands-plugin.ts` L43–L47](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/commands-plugin.ts#L43-L47)
- A turn's own registry is the request scope for dispatch, and a Gateway chat turn dispatches inside its registry's scope.
  Source: [`gateway-request-scope.ts` L184–L203](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime/gateway-request-scope.ts#L184-L203), [`runtime-plugins.ts` L375–L377](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/runtime-plugins.ts#L375-L377), [`dispatch-from-config.ts` L207](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/dispatch-from-config.ts#L207), [`dispatch-from-config.gather.ts` L535–L547](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/dispatch-from-config.gather.ts#L535-L547)
- `/commands` reads the same registry as chat dispatch.
  Source: [`commands.ts` L52](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/commands.ts#L52), [`runtime.ts` L499–L503](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime.ts#L499-L503), [`gateway-request-scope.ts` L291–L299](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime/gateway-request-scope.ts#L291-L299)
- An agent run takes a plugin's tools from the registry that holds them, or cold-loads the plugin in `tool-discovery` mode.
  Source: [`tools.ts` L452–L509](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/tools.ts#L452-L509)
- The Gateway's tool replaces a matching discovery-registry tool.
  Source: [`tool-registry-adoption.ts` L9–L50](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/tool-registry-adoption.ts#L9-L50)
- `adoptRuntimeToolRegistrations` walks the discovery registry's tools.
  Source: [`tool-registry-adoption.ts` L20–L52](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/tool-registry-adoption.ts#L20-L52)
- `registerTool`, `registerCommand` and `on` are live in three modes.
  Source: [`registry-state.ts` L52–L61](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-state.ts#L52-L61), [`registry-api.ts` L128–L131](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-api.ts#L128-L131)
- The same three calls are no-ops in three modes.
  Source: [`api-builder.ts` L15](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L15), [`api-builder.ts` L53](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L53), [`api-builder.ts` L93](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L93)
- `api.runtime` throws in `cli-metadata` and `setup-only` modes.
  Source: [`api-builder.ts` L97–L117](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L97-L117)
  Documentation: [Registration mode](https://docs.openclaw.ai/plugins/sdk-entrypoints/registration-mode#registration-mode)
- Each load builds its own registry.
  Source: [`loader-runtime-core.ts` L267](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L267), [`registry-state.ts` L98](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-state.ts#L98)
- A duplicate command name is rejected.
  Source: [`command-registration.ts` L355–L365](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/command-registration.ts#L355-L365), [`registry-registrars-operations.ts` L449–L452](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-registrars-operations.ts#L449-L452)
- A duplicate tool name is dropped at resolution.
  Source: [`registry-registrars-tools-hooks.ts` L276–L292](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-registrars-tools-hooks.ts#L276-L292), [`tools.ts` L707–L713](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/tools.ts#L707-L713)
- `registerTool` needs the name in `contracts.tools`.
  Source: [`registry-registrars-tools-hooks.ts` L228–L275](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-registrars-tools-hooks.ts#L228-L275)
- The agent loop validates tool arguments before `execute`.
  Source: [`agent-loop.ts` L1037–L1045](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/packages/agent-core/src/agent-loop.ts#L1037-L1045), [`validation.ts` L381–L420](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/packages/llm-core/src/validation.ts#L381-L420)
- Commands registered in `full` and `discovery` mode, or in `full` mode only, are listed by `/commands` and run through the Gateway.
  Seen: OpenClaw 2026.10.10, the plugin's npm tarball installed with `npm-pack:`, commands sent through `chat.send` over the Gateway WebSocket, 2026-11-06; `/commands` listed `/model-router-provider` and `/model-router-scope`, and `/model-router-scope extended` wrote `extended` to the config, after a fresh Gateway start and after an install into the running Gateway; a build that registered the commands in `full` mode only also listed them
- A `sessions_spawn` rewrite in a Gateway chat turn.
  Seen: OpenClaw 2026.10.10, the plugin's npm tarball installed with `npm-pack:`, one `chat.send` turn over the Gateway WebSocket, 2026-11-06; a turn on `openrouter/openai/gpt-4.1` called `sessions_spawn` with a task alone, and the child session ran on `openai/gpt-4.1-mini` through OpenRouter with thinking level `medium`
- A prepared generation's hook runner reads its own registry alone.
  Source: [`agent-command.ts` L692–L699](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-command.ts#L692-L699), [`hook-runner-global-state.ts` L123–L127](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L123-L127), [`agent-tools.before-tool-call.policy.ts` L145–L146](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L145-L146), [`hook-runner-global-state.ts` L79–L81](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L79-L81), [`hook-runner-global-state.ts` L109–L114](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L109-L114)
- Activating a registry initialises the global hook runner.
  Source: [`loader-shared.ts` L414–L431](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-shared.ts#L414-L431)
- `api.pluginConfig` holds only the plugin's own config, the operator's `hooks` settings sit in `api.config`, and `api.runtime.config.current` exists.
  Seen: OpenClaw 2026.10.10, the probe plugin printed `api.pluginConfig`, `api.config` and the member names of `api`
- A plugin from `plugins.load.paths` without an install record loads with a trust note and is active; the note is a `warn` diagnostic that starts `OpenClaw can't verify where this plugin came from` and carries `reason=record-missing`, in `plugins inspect --runtime --json` and in the Gateway log; what the check that raises the note reads; the plugin's id in `plugins.allow` silences the note.
  Seen: OpenClaw 2026.10.10, `openclaw plugins inspect` of the probe plugin
  Read at OpenClaw 2026.11.1 (commit `4ffdd2047d19`) on 2026-11-21.
  Source: the text and the `warn` diagnostic, [`loader-provenance.ts` L243–L257](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/plugins/loader-provenance.ts#L243-L257); what the note reads and the `plugins.allow` skip, [`loader-provenance.ts` L214–L241](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/plugins/loader-provenance.ts#L214-L241); the trust reason, with `record-missing`, [`installed-plugin-record-match.ts` L77–L99](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/plugins/installed-plugin-record-match.ts#L77-L99); the `config` origin of a `plugins.load.paths` entry, [`discovery.ts` L917–L921](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/plugins/discovery.ts#L917-L921); the three files name none of `configSchema`, `uiHints` and `configContracts`
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw plugins inspect <id> --runtime --json` and `openclaw gateway run --verbose`, with the plugin's folder in `plugins.load.paths` and no install record. The inspect report held one diagnostic, of level `warn`, with that text and `reason=record-missing`, and the Gateway printed the same text.
- `openclaw plugins doctor` exits 1 on a diagnostic, the trust note included, and passes over the note that an explicit config-selected plugin resolved a duplicate plugin id.
  Read at OpenClaw 2026.11.1 (commit `4ffdd2047d19`) on 2026-11-21.
  Source: the exit rule, [`plugins-cli.runtime.ts` L327–L358](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/plugins-cli.runtime.ts#L327-L358); the note it passes over, [`plugins-cli.runtime.ts` L47–L53](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/plugins-cli.runtime.ts#L47-L53)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw plugins doctor` with the trust note as the one diagnostic. It printed the note under `Diagnostics:` and exited 1.

## OpenClaw setup entry and config migration

Read at OpenClaw main, three commits after 2026.11.1, commit `d10d3d9a6427`, on 2026-11-25.

- A plugin can ship a setup entry that OpenClaw loads in a pass of its own, and `openclaw.setupEntry` in `package.json` names it. Without that field OpenClaw takes a file named `setup-api` with one of the extensions `.js`, `.mjs`, `.cjs`, `.ts`, `.mts` or `.cts`, at the plugin root or in its `dist/` folder.
  Source: [`setup-registry.ts` L55–L66](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L55-L66), [L190–L194](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L190-L194)
  Documentation: [`setup-and-auth.md` L228](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/docs/plugins/manifest/setup-and-auth.md#L228)
- The pass builds an `api` in `setup-only` mode whose `runtime` is unavailable, and calls the module's `register(api)`. It skips a module whose `register` is missing or whose `id` differs from the manifest id. A default export that is a plain object `{ id, register(api) }` serves.
  Source: [`setup-registry.ts` L541–L551](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L541-L551), [L593–L609](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L593-L609), [`module-export.ts` L16–L45](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/module-export.ts#L16-L45)
- `api.registerConfigMigration(migrate)` records the function. The setup pass calls `migrate(cfg)` with the whole config and reads `{ config, changes }` from the result. A result of `null` or `undefined` reads as no change.
  Source: [`setup-registry.ts` L576–L581](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L576-L581), [L712–L736](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L712-L736)
  Documentation: [`infrastructure.md` L34](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/docs/plugins/sdk-overview/infrastructure.md#L34)
- The pass reads the setup entry of each plugin that has an entry under `plugins.entries`.
  Source: [`setup-registry.ts` L167–L188](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L167-L188), [L729](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L729). The source adds a plugin whose manifest `configContracts.compatibilityMigrationPaths` match the config, so the fact holds for entries under `plugins.entries` and is not limited to them.
- `setup.requiresRuntime: false` in the manifest keeps OpenClaw from executing the setup entry, and an omitted field keeps the entry in use.
  Source: [`setup-registry.ts` L507–L513](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/src/plugins/setup-registry.ts#L507-L513)
  Documentation: [`setup-and-auth.md` L236](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/docs/plugins/manifest/setup-and-auth.md#L236), [L249](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/docs/plugins/manifest/setup-and-auth.md#L249)
- `setup.configMigrations` lists the ids of the migrations that the setup entry owns.
  Documentation: [`setup-and-auth.md` L248](https://github.com/openclaw/openclaw/blob/d10d3d9a64274201bab7b2a43b37181eb0ee15de/docs/plugins/manifest/setup-and-auth.md#L248)
- Only `openclaw doctor` runs the migrations that setup entries register; `openclaw update` runs a fresh `doctor --repair` when a plugin changed, then validates the config in a new process.
  Source, read at v2026.11.10 on 2026-11-25: [`runPluginSetupConfigMigrations`](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/setup-registry.ts#L705-L731), called only from [`legacy-config-core-migrate.ts` L74–L96](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/commands/doctor/shared/legacy-config-core-migrate.ts#L74-L96), which the doctor config flow calls at [`doctor-config-flow.ts` L305–L314](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/commands/doctor-config-flow.ts#L305-L314); the update's fresh doctor at [`update-command-fresh-doctor.ts` L585–L591](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/cli/update-cli/update-command-fresh-doctor.ts#L585-L591) and [L706–L720](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/cli/update-cli/update-command-fresh-doctor.ts#L706-L720), its validation at [`update-command-post-plugin-validation.ts` L15–L58](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/cli/update-cli/update-command-post-plugin-validation.ts#L15-L58).
- `openclaw plugins update <id>` runs no setup-entry migration, and after it replaces the files it runs the config repair of a plugin whose manifest sets `doctorContract.configRepair: true`, from its `doctor-contract-api` file.
  Source, read at v2026.11.10 on 2026-11-25: [`plugins-update-command.ts` L609–L636](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/cli/plugins-update-command.ts#L609-L636), [`plugin-update-config-migration.ts` L29–L126](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/commands/doctor/shared/plugin-update-config-migration.ts#L29-L126), [`doctor-contract-artifact.ts` L22–L27](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/doctor-contract-artifact.ts#L22-L27), [manifest surfaces L49–L52](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/docs/plugins/manifest/surfaces.md#L49-L52).
- `openclaw gateway run` runs no plugin migration before it validates the config, and an invalid config stops the start.
  Source, read at v2026.11.10 on 2026-11-25: [`server-startup-config-helpers.ts` L58–L83](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/gateway/server-startup-config-helpers.ts#L58-L83), [`gateway-cli/run.ts` L113–L131](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/cli/gateway-cli/run.ts#L113-L131), [`validation-plugin-config.ts` L314–L335](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/config/validation-plugin-config.ts#L314-L335).

## OpenClaw hook and spawn

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- `before_prompt_build` receives a context with `sessionKey` and may return `appendSystemContext`; OpenClaw refuses the registration of a non-bundled plugin, with a warning, unless `plugins.entries.<id>.hooks.allowConversationAccess` is `true`; it also refuses it when the prompt-change key is `false`, a key named `allowPromptModification` and `allowPromptInjection` in older releases; and a throw in a handler is logged and skipped.
  Read at OpenClaw 2026.10.10 (commit `7dc3350cb9f0`) and 2026.11.10 (commit `6ea542fd97e2`) on 2026-11-26.
  Source for the context and result at 2026.10.10: [`hook-before-agent-start.types.ts` L22–L51](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/hook-before-agent-start.types.ts#L22-L51), [`hook-agent-context.types.ts` L26–L31](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/hook-agent-context.types.ts#L26-L31); at 2026.11.10: [`hook-before-agent-start.types.ts` L37–L73](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/hook-before-agent-start.types.ts#L37-L73)
  Source for the conversation grant at 2026.10.10: [`hook-policy-decisions.ts` L10–L17](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/hook-policy-decisions.ts#L10-L17), [`registry-registrars-tools-hooks.ts` L403–L418](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/registry-registrars-tools-hooks.ts#L403-L418); at 2026.11.10: [`registry-registrars.ts` L652–L667](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/registry-registrars.ts#L652-L667), [`hook-types.ts` L126–L130](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/hook-types.ts#L126-L130)
  Source for the prompt-change key at 2026.10.10: [`hook-policy-decisions.ts` L6–L8](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/hook-policy-decisions.ts#L6-L8), [`registry-registrars-tools-hooks.ts` L396–L402](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/registry-registrars-tools-hooks.ts#L396-L402); at 2026.11.10: [`registry-registrars.ts` L645–L651](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/registry-registrars.ts#L645-L651), [`hooks.md` L135–L138](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/docs/plugins/hooks.md#L135-L138)
  Source for a throwing handler at 2026.10.10: [`hooks.ts` L247–L267](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/plugins/hooks.ts#L247-L267); at 2026.11.10: [`hooks.ts` L172–L191](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/plugins/hooks.ts#L172-L191)
- The text a `before_prompt_build` handler returns in `appendSystemContext` goes once into the system prompt of each request of that session, in a block headed "OpenClaw plugin-injected system context. This block is not workspace file content."
  Seen: OpenClaw 2026.11.1 on 2026-11-26, a Gateway with a stub model on the loopback interface that recorded each request, one `openclaw agent --agent main -m <text> --json` turn and one `sessions_spawn` through `POST /tools/invoke`. Each request of the main session held the text once in its system message under that heading.
- A session is a spawned child, or an ACP session, when its key, lower-cased, starts with `subagent:` or `acp:`, at the start of the key or after `agent:<id>:`; a spawned child's key reads `agent:<id>:subagent:<uuid>`, and an ACP session's reads `agent:<id>:acp:<uuid>`.
  Read at OpenClaw 2026.10.10 (commit `7dc3350cb9f0`) and 2026.11.10 (commit `6ea542fd97e2`) on 2026-11-26.
  Source for the two prefix tests at 2026.11.10: [`session-key-utils.ts` L101–L135](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/sessions/session-key-utils.ts#L101-L135)
  Source for the key shapes at 2026.10.10: [`spawn-plan.ts` L60–L66](https://github.com/openclaw/openclaw/blob/7dc3350cb9f08fcf9a0af5c4845a20d5b2f1a8be/src/agents/spawn-plan.ts#L60-L66); at 2026.11.10: [`spawn-plan.ts` L59–L65](https://github.com/openclaw/openclaw/blob/6ea542fd97e2876aa4c871ccc494ed5419a03c5c/src/agents/spawn-plan.ts#L59-L65)
- The `before_tool_call` event, context and results, the requester in `ctx.agentId` and the keys of `event.params`.
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy)
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, after `gateway.tools.allow` named it; the handler saw event keys `toolName`, `params` and `toolCallId`, and context keys `toolName`, `agentId`, `sessionKey`, `abortSignal` and `toolCallId`; `ctx.agentId` was the requester, `ctx.abortSignal` was an `AbortSignal`, and `params` held only the keys the caller passed
- A returned `params` rewrites the tool parameters.
  Documentation: [`tool-policy.md` L68–L70](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/tool-policy.md#L68-L70)
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy)
- Native Codex tools reject parameter rewrites, and a handler's matcher keeps a `sessions_spawn` handler from seeing `spawn_agent`.
  Source: [`native-hook-relay-codec.ts` L15–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/harness/native-hook-relay-codec.ts#L15-L20), [`native-hook-relay-events.ts` L195–L203](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/harness/native-hook-relay-events.ts#L195-L203), [`hooks.ts` L218–L222](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hooks.ts#L218-L222)
  Documentation: [`tool-policy.md` L74–L76](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/tool-policy.md#L74-L76)
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy)
- `subagent_spawning` is removed, and `subagent_spawned` remains and only observes.
  Source: [`hook-types.ts` L124–L127](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-types.ts#L124-L127), [`registry-records.ts` L318–L335](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/compat/registry-records.ts#L318-L335)
  Documentation: [`removed-surfaces.md` L242–L265](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/sdk-migration/removed-surfaces.md#L242-L265)
- Swarm's `agents.run` passes through the hook with the swarm keys, and a returned `params` applies.
  Source: [`code-mode-swarm.runtime.ts` L109–L116](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/code-mode-swarm.runtime.ts#L109-L116), [L189–L192](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/code-mode-swarm.runtime.ts#L189-L192), [`tool-search-catalog.ts` L156–L160](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tool-search-catalog.ts#L156-L160)
- `collect: true` without an `agentId` runs `tools.swarm.defaultAgentId` when it is not blank, and the requester's own `tools.swarm` replaces the top-level one key by key.
  Source: [`subagent-spawn-request.ts` L204–L217](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/spawn/subagent-spawn-request.ts#L204-L217), [`swarm-config.ts` L14–L19](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/swarm/swarm-config.ts#L14-L19), [L37–L49](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/swarm/swarm-config.ts#L37-L49)
  Documentation: [`swarm.md` L313–L317](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/tools/swarm.md#L313-L317)
- `hooks.timeouts` precedence over `hooks.timeoutMs` and the plugin's `timeoutMs`, and the 600000 ms limit.
  Documentation: [`reference.md` L53–L76](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L53-L76)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution)
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, after `gateway.tools.allow` named it; the operator's per-hook timeout of 12 s beat the plugin's 10 s and the all-hooks value of 20 s, and a handler that slept 11 s, over the plugin's own 10 s, finished and blocked by its own result
- `before_tool_call` default timeout and fail-closed, and the `403` answer for a timeout.
  Source: [`hook-runner-global.ts` L40–L44](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global.ts#L40-L44), [`hooks.ts` L497–L507](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hooks.ts#L497-L507)
  Documentation: [`reference.md` L93](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L93)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution)
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, after `gateway.tools.allow` named it; a handler that slept 13 s under the operator's 12 s timeout got `403 Tool call blocked because before_tool_call hook failed`, and the log read `timed out after 12000ms`
- A hook timeout does not abort the handler.
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution)
- `ctx.abortSignal` aborts only on cancellation.
  Source: [`hook-types.ts` L531](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-types.ts#L531)
  Documentation: [`reference.md` L78–L80](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L78-L80)
- `api.logger` is bound once.
  Source: [`registry-api.ts` L120–L125](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-api.ts#L120-L125), [`api-builder.ts` L143](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L143)
- The hook wraps the tool, and loopback MCP calls run it, a Claude CLI backend caller's included.
  Source: [`agent-tools.before-tool-call.wrapper.ts` L253](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L253), [`mcp-http.handlers.ts` L170–L197](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/mcp-http.handlers.ts#L170-L197)
  Seen: OpenClaw 2026.10.10, one agent turn on the `claude-cli` backend, read from the Gateway log and the child transcript; the hook fired for the loopback MCP call, with event keys `toolName`, `params`, `runId` and `toolCallId`; the result, `resolvedModel` and the child's transcript matched the embedded-runtime run; the run showed no login, logout, expiry or credential message
- `before_tool_call` receives the arguments the tool reads next.
  Source: [`agent-tools.before-tool-call.wrapper.ts` L393–L424](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L393-L424), [L446–L452](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L446-L452), [L483–L492](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L483-L492), [`agent-tools.before-tool-call.policy.ts` L265](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L265), [L300–L313](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L300-L313)
  Source: `sessions-spawn-tool.ts` holds no `prepareBeforeToolCallParams`, which `common.ts` L42 declares as an optional tool member
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn` on a copy of the state folder, 2026-11-11; with the hook timeout at 3000 ms the plugin's routing limit was 1000 ms, and the Jev request went through a proxy that accepted the connection and never answered; the spawn ran unchanged, and the child's first model request came about 1 s after the routing limit, on the caller's model, a local stub that refused connections
- How `sessions_spawn` reads its parameters.
  Source: [`sessions-spawn-tool.ts` L432](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L432), [L440–L441](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L440-L441), [L459](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L459), [L470–L471](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L470-L471), [`common.ts` L96–L123](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/common.ts#L96-L123), [`param-key.ts` L4–L31](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/param-key.ts#L4-L31)
- A `{ params: { model, thinking } }` rewrite on a real spawn.
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, then the child's transcript; the result read `status: accepted`, the routed model, `modelApplied: true` and `mode: run`; the transcript held a `model_change` to the routed model and a `thinking_level_change` to the routed level; the caller's session read thinking `off` and the child's read the routed level, with reasoning tokens in its reply
- A native sub-agent inherits model and thinking.
  Documentation: [Sub-agent tool reference, Tool: `sessions_spawn`](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-sessions_spawn)
- The parameters of `sessions_spawn`.
  Documentation: [Sub-agent tool reference, Tool parameters](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters)
- A visible session and the thinking override.
  Documentation: [`tool-reference.md` L266](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/tools/subagents/tool-reference.md#L266)
  Documentation: [Sub-agent tool reference, Tool parameters](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters)
- Invalid and unsupported `thinking` levels, the clamp notice, and `resolveThinkingPolicy`.
  Source: [`subagent-spawn-thinking.ts` L24–L30](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/spawn/subagent-spawn-thinking.ts#L24-L30), [`subagent-spawn-plan.ts` L78–L87](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/spawn/subagent-spawn-plan.ts#L78-L87), [`thinking.ts` L421–L441](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/thinking.ts#L421-L441), [`thinking.shared.ts` L61–L83](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/thinking.shared.ts#L61-L83)
  Seen: OpenClaw 2026.10.10, the probe plugin listed `resolveThinkingPolicy` among the members of `api.runtime.agent`
- Native subagent model selections keep their precedence.
  Documentation: [Model failover, Selection source policy](https://docs.openclaw.ai/concepts/model-failover#selection-source-policy)
- `outputSchema` and `collect`.
  Source: [`sessions-spawn-tool.ts` L243–L247](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L243-L247), [L402–L404](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L402-L404)
  Documentation: [Swarm](https://docs.openclaw.ai/tools/swarm)
- `sandbox: "require"` and CLI backends.
  Documentation: [Sub-agent tool reference, `sandbox`](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters), [CLI backends](https://docs.openclaw.ai/gateway/cli-backends)

## OpenClaw commands and owner check

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- `requiredScopes`, `senderIsOwner` and the admin scope `operator.admin`.
  Source: [`command-registry-state.ts` L26–L31](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/command-registry-state.ts#L26-L31), [`operator-scopes.ts` L1](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/operator-scopes.ts#L1)
- An admin client and a read/write client on a scoped command.
  Seen: OpenClaw 2026.10.10, a probe command with `requiredScopes: ["operator.admin"]`, called through `chat.send` over the Gateway WebSocket
- A channel message carries no gateway scopes.
  Source: [`templating.ts` L381–L382](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/templating.ts#L381-L382), [`gateway-client-identity.ts` L160](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-methods/gateway-client-identity.ts#L160), [`commands-context.ts` L27](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/commands-context.ts#L27)
- The check for a command with `requiredScopes`.
  Source: [`plugin-command-execution.ts` L162–L174](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-execution.ts#L162-L174), [L193–L194](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-execution.ts#L193-L194), [L272–L275](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-execution.ts#L272-L275)
- A Gateway client with `operator.admin` is an owner.
  Source: [`gateway-client-identity.ts` L148](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-methods/gateway-client-identity.ts#L148), [L160](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-methods/gateway-client-identity.ts#L160), [`command-auth.ts` L489–L500](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/command-auth.ts#L489-L500), [`commands-context.ts` L75](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/commands-context.ts#L75), [`plugin-command-execution.ts` L166–L170](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-execution.ts#L166-L170), [L193–L194](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-execution.ts#L193-L194)
- Agent id normalisation and lookup.
  Source: [`agent-id.ts` L3–L30](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/packages/normalization-core/src/agent-id.ts#L3-L30), [`agent-scope-config.ts` L317–L349](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-scope-config.ts#L317-L349), [`agent-roster.ts` L84–L99](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-roster.ts#L84-L99)
- Control UI changes need `operator.admin`.
  Documentation: [Manage plugins, Use the Control UI](https://docs.openclaw.ai/plugins/manage-plugins#use-the-control-ui)

## OpenClaw runtime, logs and environment

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- The Gateway runs on Bun, and `fetch` and the `AbortSignal` helpers exist in a plugin's handlers.
  Seen: OpenClaw 2026.10.10, the probe plugin's handlers printed `typeof` of each and fetched `https://api.typesafe.ai/`
- A config write replaces the plugin's runtime instance after a drain, the log lines it writes, and the authority error.
  Source: [`server-plugin-reload-cleanup.ts` L30](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L30), [L107–L110](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L107-L110), [L332–L335](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L332-L335), [`server-plugin-reload.ts` L404](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload.ts#L404), [`http-request-authority.ts` L143–L148](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/http-request-authority.ts#L143-L148)
  Seen: OpenClaw 2026.10.10, a command write at 11:25:22 left a spawn at 11:25:30 under the old scope, and the replacement applied at 11:25:43; three runs showed about 9 s; a spawn that overlapped the replacement could fail with `Gateway requester authority changed`, 2026-11-06
- The methods of `api.logger`.
  Documentation: [Plugin SDK overview, Registration API](https://docs.openclaw.ai/plugins/sdk-overview#registration-api)
- `logging.file` sets the path of the Gateway's file log, and without it the file log sits in OpenClaw's own temp folder, outside the home folder.
  Read at OpenClaw 2026.11.1 (commit `4ffdd2047d19`) on 2026-11-21.
  Source: the configured path before the default, [`logger.ts` L469–L470](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/logging/logger.ts#L469-L470); the default folder, [`logger.ts` L42](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/logging/logger.ts#L42), which is the shared temp root or a user-scoped one, [`tmp-openclaw-dir.ts` L3–L4](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/infra/tmp-openclaw-dir.ts#L3-L4) and [L55–L61](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/infra/tmp-openclaw-dir.ts#L55-L61)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw config set logging.file <home>/gateway-file.log`. It exited 0 and printed `Updated logging.file. No gateway restart needed.` The run printed no log path, so it shows that the setting is taken and not where the log was written.
- Five environment variables, each set to `1`, switch a part of the Gateway off: `OPENCLAW_DISABLE_BONJOUR` the Bonjour advertiser and local discovery, `OPENCLAW_NO_RESPAWN` the respawn of the process at start and for a restart, `OPENCLAW_SKIP_CHANNELS` the start of the channels, `OPENCLAW_SKIP_CRON` cron, and `OPENCLAW_NO_AUTO_UPDATE` the update check at start; `OPENCLAW_SKIP_CRON` takes `1` alone, and the other four take `true`, `yes` and `on` too.
  Read at OpenClaw 2026.11.1 (commit `4ffdd2047d19`) on 2026-11-21.
  Source: Bonjour, [`advertiser.ts` L76–L83](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/extensions/bonjour/src/advertiser.ts#L76-L83) and [`server-discovery-runtime.ts` L118–L122](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/server-discovery-runtime.ts#L118-L122); the respawn, [`process-respawn.ts` L38–L41](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/infra/process-respawn.ts#L38-L41) and [`entry.respawn.ts` L94–L98](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/entry.respawn.ts#L94-L98); the channels, [`server-sidecar-startup-mode.ts` L6–L12](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/server-sidecar-startup-mode.ts#L6-L12) and [`server-startup-post-attach.ts` L256–L261](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/server-startup-post-attach.ts#L256-L261); cron, with the comparison to `1`, [`server-cron.ts` L162–L163](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/server-cron.ts#L162-L163); the update check, [`update-startup.ts` L310–L311](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/infra/update-startup.ts#L310-L311); the values the other four take, [`env.ts` L65–L68](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/infra/env.ts#L65-L68) and [`boolean.ts` L17–L18](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/utils/boolean.ts#L17-L18)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw gateway run` with the five variables set to `1`. The Gateway started, loaded its plugins and exited 0 when the run stopped it; the run printed nothing on what each variable switched off.
- The workspace `.env` is a lower-trust source, and `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` and `PERPLEXITY_API_KEY` are on the static list that OpenClaw drops from it.
  Source: [`dotenv.ts` L21–L78](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/infra/dotenv.ts#L21-L78), [L238–L247](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/infra/dotenv.ts#L238-L247); the static list, read at OpenClaw commit `1b06bd7b898e` on 2026-11-25, [`dotenv.ts` L21–L108](https://github.com/openclaw/openclaw/blob/1b06bd7b898eb6bfaffc39571d86f7ba7a926a8f/src/infra/dotenv.ts#L21-L108), where `PERPLEXITY_API_KEY` stands at L79.
  Documentation: [Environment variables, Provider credentials and workspace `.env`](https://docs.openclaw.ai/help/environment#provider-credentials-and-workspace-env)
- `secretInputs` values reach the plugin resolved.
  Documentation: [Manifest config and secrets, secretInputs paths](https://docs.openclaw.ai/plugins/manifest/config-and-secrets#secretinputs-paths), `docs/plugins/manifest/config-and-secrets.md` L71, which says "plugins receive resolved values with defaults selected from the source config"

## OpenClaw question tool

Read at OpenClaw 2026.11.3, commit `847611dcaa3b`.

- The tool is `ask_user`, labelled "Ask User".
  Source: [`ask-user-tool.ts` L468–L473](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/src/agents/tools/ask-user-tool.ts#L468-L473)
- The shape of an `ask_user` call.
  Documentation: [`ask-user.md` L147–L163](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L147-L163), [L70–L71](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L70-L71)
- Only the main session gets `ask_user`, and `tools.deny` removes it.
  Source: [`openclaw-tools.registration.ts` L136–L149](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/src/agents/openclaw-tools.registration.ts#L136-L149)
  Documentation: [`ask-user.md` L15–L16](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L15-L16)
- The surfaces that show the prompt, and the text fallback of a prompt with several questions on messaging channels.
  Documentation: [`ask-user.md` L22–L48](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L22-L48)
- WhatsApp, Signal and iMessage lack `ask_user`.
  Documentation: [`whatsapp.md` L243–L244](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/whatsapp.md#L243-L244), [`signal.md` L433–L434](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/signal.md#L433-L434), [`rich-messages.md` L121–L122](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/imessage/rich-messages.md#L121-L122)
  Read at `main` commit `8e6768f91235`.

## OpenClaw project skills and the Gateway

Read at OpenClaw 2026.11.5 on 2026-11-19.

- Skills are read from `<workspace>/skills` and `<workspace>/.agents/skills`, with no walk into parent folders.
  Source: [`workspace-skill-roots.ts` L38–L49](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/src/skills/loading/workspace-skill-roots.ts#L38-L49)
  Documentation: [`skills.md` L41–L42](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/tools/skills.md#L41-L42)
- `OPENCLAW_HOME`, `OPENCLAW_STATE_DIR` and `OPENCLAW_CONFIG_PATH`.
  Documentation: [`environment.md` L39–L41](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/help/environment.md#L39-L41)
- `openclaw gateway run` starts the Gateway, when it refuses to start, and a Gateway with no model configured starts and loads its plugins.
  Documentation: [`running.md` L16–L17](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L16-L17), [L82–L84](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L82-L84)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw gateway run --port <port> --bind loopback --auth token --verbose`, on a config with `gateway.mode` `local` and no model. The console printed `http server listening` with 16 plugins, the checkout's plugin among them, and the process exited 0 when the run stopped it.
- `openclaw gateway run --bind <mode>` stands in for `gateway.bind` in that run and `--auth <mode>` for `gateway.auth.mode`, and neither writes the config file; the values each takes; the Gateway takes its token from `gateway.auth.token`, and from `OPENCLAW_GATEWAY_TOKEN` when the config holds none.
  Read at OpenClaw 2026.11.1 (commit `4ffdd2047d19`) on 2026-11-21.
  Source: the two options and their values, [`run-command.ts` L60–L68](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/gateway-cli/run-command.ts#L60-L68), [`run.ts` L107–L112](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/gateway-cli/run.ts#L107-L112) and [L541–L544](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/gateway-cli/run.ts#L541-L544); the flag before the config for the bind, [`run.ts` L672](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/cli/gateway-cli/run.ts#L672), and for the auth mode, [`auth-resolve.ts` L64](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/auth-resolve.ts#L64); the config's token before the variable, [`auth-resolve.ts` L110–L116](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/auth-resolve.ts#L110-L116) and [`credentials.ts` L76–L77](https://github.com/openclaw/openclaw/blob/4ffdd2047d192dd65554de3c8c46c0e0197c6e2a/src/gateway/credentials.ts#L76-L77)
  Seen: OpenClaw 2026.11.1 on 2026-11-21, `openclaw gateway run --port <port> --bind loopback --auth token --verbose` with the token in `OPENCLAW_GATEWAY_TOKEN` and none in the config. The Gateway started and loaded its plugins.
- `POST /tools/invoke`: its body, its authorization, the default deny list and the answer for a denied tool.
  Documentation: [`tools-invoke-http-api.md` L21–L28](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L21-L28), [L53–L71](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L53-L71), [L85](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L85), [L104](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L104), [L112–L125](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L112-L125)
- `SIGINT` or `SIGTERM` stops the Gateway process, and a wrapper that forwards no signal leaves it serving.
  Documentation: [`running.md` L39–L40](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L39-L40)

## OpenClaw gaps

Read at OpenClaw 2026.10.10, commit `d48be80a6379`; documentation read on 2026-11-05.

- The documentation disagrees on updates: one page says they need a stopped Gateway, another says an update refreshes a running one.
  Documentation: [update page](https://docs.openclaw.ai/cli/plugins/uninstall-and-update), [manage page](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect)
- The hook runs only when a tool call runs, other paths may exist, and the meeting bot's realtime consult runs an agent under a sub-agent session key without the tool.
  Source: [`agent-consult.ts` L92–L121](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/meeting-bot/agent-consult.ts#L92-L121)
  Source: this repository's `plugins/model-router-openclaw/README.md`, section "Paths the hook never sees"
- Whether `before_prompt_build` runs for an ACP session.
  No read or run settled it. An ACP session's key has no `subagent:` segment.
- The workspace `.env` list in the source leaves out the variables that an installed provider plugin adds, and OpenClaw may drop `TYPESAFE_API_KEY` when such a plugin declares it.
  Source: `dotenv.ts`, as linked in the workspace `.env` item of the runtime section; the read of that list left out the variables an installed provider plugin adds
- `before_model_resolve` replaces a run's model, provider and fallback chain, receives only the prompt and attachment metadata, holds no thinking level in its result, runs at the start of every embedded agent run, and shows a sub-agent run only in `ctx.sessionKey`.
  Source: [`hook-before-agent-start.types.ts` L1–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-before-agent-start.types.ts#L1-L20), [`run-entry-model-selection.ts` L17–L63](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/embedded-agent-runner/run-entry-model-selection.ts#L17-L63), [`setup.ts` L82–L137](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/embedded-agent-runner/run/setup.ts#L82-L137), [`spawn-plan.ts` L60–L66](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/spawn-plan.ts#L60-L66), [`hook-agent-context.types.ts` L26–L67](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-agent-context.types.ts#L26-L67)
- No run has installed the package from the registry through `npm:`, so the `npm:` install command rests on documentation.
  CI installs the packed tarball through `npm-pack:`, and the probes loaded the plugin through `plugins.load.paths`.
- The `package` job's log holds the check's verdict, not the JSON of the `inspect --runtime` report.
- No run settled which of the two update pages is right.
- No source read lists every path that starts an agent session without the tool that the hook runs on.
- No run covers a sandboxed child with a CLI-backend model, or an `outputSchema` spawn on a model without tools; the sandbox rule for CLI backends and the collector child's need for tools rest on documentation.
- No run has checked a SecretRef value reaching the plugin.
- No run has shown the `skipped, cancelled` line; it rests on the `ctx.abortSignal` source and the unit tests.
- No run has shown that a command added beside the plugin's two is dispatched, listed or scope-checked.
