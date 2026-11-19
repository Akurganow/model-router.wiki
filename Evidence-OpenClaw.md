Evidence for the facts about OpenClaw that the repository states in [docs/clients.md](https://github.com/Akurganow/model-router/blob/main/docs/clients.md). A heading here matches a heading there.

## OpenClaw project skills and the Gateway

Read at OpenClaw 2026.11.5 on 2026-11-19.

- Skills are read from `<workspace>/skills` and `<workspace>/.agents/skills`, with no walk into parent folders.
  Source: [`workspace-skill-roots.ts` L38–L49](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/src/skills/loading/workspace-skill-roots.ts#L38-L49)
  Documentation: [`skills.md` L41–L42](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/tools/skills.md#L41-L42)
- `OPENCLAW_HOME`, `OPENCLAW_STATE_DIR` and `OPENCLAW_CONFIG_PATH`.
  Documentation: [`environment.md` L39–L41](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/help/environment.md#L39-L41)
- `openclaw gateway run` starts the Gateway, and when it refuses to start.
  Documentation: [`running.md` L16–L17](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L16-L17), [L82–L84](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L82-L84)
- `POST /tools/invoke`: its body, its authorization, the default deny list and the answer for a denied tool.
  Documentation: [`tools-invoke-http-api.md` L21–L28](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L21-L28), [L53–L71](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L53-L71), [L85](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L85), [L104](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L104), [L112–L125](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/gateway/tools-invoke-http-api.md#L112-L125)
- `SIGINT` or `SIGTERM` stops the Gateway process, and a wrapper that forwards no signal leaves it serving.
  Documentation: [`running.md` L39–L40](https://github.com/openclaw/openclaw/blob/e13cf15ece9bbd969b7362927c315362c90c97ff/docs/cli/gateway/running.md#L39-L40)

## OpenClaw

Documentation is the Markdown under `docs/` in `openclaw/openclaw`, published at docs.openclaw.ai.
Documentation pages in the sections below were read on 2026-11-05.
Every source link is a permalink at commit `d48be80a6379`, the commit `openclaw --version` of the 2026.10.10 release prints.
It is two commits after tag `v2026.10.10` (`7dc3350cb9f0`), and the two change only `scripts/lib/update-compat-inventory.json`.
The facts added on 2026-11-11 were also read at tag `v2026.11.3` (`847611dcaa3b`), where the cited files are unchanged.

## OpenClaw install and update

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- Install from npm: `npm:` specs and bare package names.
  Documentation: [Install plugins, Sources and locators](https://docs.openclaw.ai/cli/plugins/install#sources-and-locators), [Hook packs and npm specs](https://docs.openclaw.ai/cli/plugins/install#hook-packs-and-npm-specs), read on 2026-11-05
- A new arbitrary source warns first, and a non-interactive install needs `--force`.
  Documentation: [Install plugins, Install](https://docs.openclaw.ai/cli/plugins/install#install), [Manage plugins, Install plugins](https://docs.openclaw.ai/plugins/manage-plugins#install-plugins), read on 2026-11-05
- `--accept-capabilities` for non-interactive commands.
  Documentation: [Manage plugins, Capability consent](https://docs.openclaw.ai/plugins/manage-plugins#capability-consent), read on 2026-11-05
- `plugins install` enables the plugin and selects its slot.
  Documentation: [Install plugins, Install](https://docs.openclaw.ai/cli/plugins/install#install), [Manage plugins, Install plugins](https://docs.openclaw.ai/plugins/manage-plugins#install-plugins), read on 2026-11-05
- Plugin commands apply through a running Gateway.
  Documentation: [Manage plugins, Apply changes and inspect](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect), read on 2026-11-05
- `inspect --runtime` loads the plugin in `tool-discovery` mode.
  Source: [`plugins-inspect-command.ts` L125–L130](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-inspect-command.ts#L125-L130), [`status.ts` L284](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/status.ts#L284), [`loader-registration-plan.ts` L48–L50](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L48-L50), [`plugin-registration.types.ts` L494–L509](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-registration.types.ts#L494-L509)
  Source: this repository's `src/adapters/openclaw/index.ts` registers only the tool in `tool-discovery` mode
  Seen: OpenClaw 2026.10.10, `inspect --runtime --json` of the packed tarball listed `tools: ["model_router_config"]`, `hooks: []` and `commands: []`
- The `package` job's `inspect --runtime --json` check.
  Seen: OpenClaw 2026.11.1, 2026-11-05
- Gateway log lines for registered commands and hooks.
  Source: [`command-registration.ts` L377](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/command-registration.ts#L377), [`globals.ts` L6–L8](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/globals.ts#L6-L8), [`hook-runner-global.ts` L22–L27](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global.ts#L22-L27)
  Seen: OpenClaw 2026.10.10, the probe plugin's Gateway log
- The `hybrid` reload mode replaces the plugin's runtime instance.
  Documentation: [Config hot reload](https://docs.openclaw.ai/gateway/configuration/hot-reload), read on 2026-11-05
- `plugins install --link` and `plugins reload`.
  Documentation: [Install plugins, Local paths and bundle formats](https://docs.openclaw.ai/cli/plugins/install#local-paths-and-bundle-formats), [Manage plugins, Apply changes and inspect](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect), read on 2026-11-05
- `plugins install npm-pack:<path.tgz>`.
  Documentation: [Install plugins, Archives](https://docs.openclaw.ai/cli/plugins/install#archives), [Install](https://docs.openclaw.ai/cli/plugins/install#install), `docs/cli/plugins/install.md`, read on 2026-11-05
  Seen: OpenClaw 2026.11.1, with `openclaw plugins install "npm-pack:$TARBALL" --force --accept-capabilities` and `openclaw plugins inspect model-router-openclaw --runtime --json`, 2026-11-05
- `plugins update <id>` reuses the install spec.
  Documentation: [Manage plugins, Update plugins](https://docs.openclaw.ai/plugins/manage-plugins#update-plugins), read on 2026-11-05
- `plugins disable <id>` keeps the installed files.
  Documentation: [Manage plugins, Enable and disable plugins](https://docs.openclaw.ai/plugins/manage-plugins#enable-and-disable-plugins), read on 2026-11-05
- The info line when the manifest id differs from the package name.
  Source: [`install-installed-package.ts` L109–L112](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/install-installed-package.ts#L109-L112), [`plugins-install-command.ts` L65–L69](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-install-command.ts#L65-L69), [`plugins-mutations.ts` L85–L93](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-methods/plugins-mutations.ts#L85-L93), [`plugins-command-helpers.ts` L7–L15](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/cli/plugins-command-helpers.ts#L7-L15)
  Seen: OpenClaw 2026.10.10, an `npm-pack:` install printed no such line, 2026-11-06
- `openclaw logs --plain` and `--follow`.
  Documentation: [`openclaw logs`](https://docs.openclaw.ai/cli/logs), read on 2026-11-05
- `openclaw config set`.
  Documentation: [`openclaw config`, Examples](https://docs.openclaw.ai/cli/config#examples), read on 2026-11-05
- The Control UI settings page of a plugin.
  Documentation: [Manage plugins, Use the Control UI](https://docs.openclaw.ai/plugins/manage-plugins#use-the-control-ui), read on 2026-11-05

## OpenClaw package files

Read in the documentation on 2026-11-05.

- A native plugin archive needs `openclaw.plugin.json`.
  Documentation: [Install plugins, Archives](https://docs.openclaw.ai/cli/plugins/install#archives), read on 2026-11-05
- Required and optional manifest fields.
  Documentation: [Plugin manifest, Top-level field reference](https://docs.openclaw.ai/plugins/manifest#top-level-field-reference), read on 2026-11-05
- Config validation against `configSchema`.
  Documentation: [Plugin manifest, JSON Schema requirements](https://docs.openclaw.ai/plugins/manifest#json-schema-requirements), read on 2026-11-05
  Seen: OpenClaw 2026.11.1 and 2026.10.10, 2026-11-13, the built plugin loaded through `plugins.load.paths` on a copy of the configuration; both versions alike
- `activation.onStartup`.
  Documentation: [Manifest capabilities, activation reference](https://docs.openclaw.ai/plugins/manifest/capabilities#activation-reference), read on 2026-11-05
- `contracts.tools`.
  Documentation: [Manifest capabilities, contracts reference](https://docs.openclaw.ai/plugins/manifest/capabilities#contracts-reference), read on 2026-11-05
- `configContracts.secretInputs`.
  Documentation: [Manifest config and secrets, secretInputs paths](https://docs.openclaw.ai/plugins/manifest/config-and-secrets#secretinputs-paths), read on 2026-11-05
- The `openclaw` fields of `package.json`.
  Documentation: [Plugin package.json, package.json fields that affect discovery](https://docs.openclaw.ai/plugins/manifest/package-json), read on 2026-11-05

## OpenClaw entry and registration

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- `register(api)` stays synchronous, and handler priority.
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution), read on 2026-11-05
- `api.on` options `matcher`, `priority` and `timeoutMs`.
  Documentation: [`reference.md` L34–L44](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L34-L44)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution), read on 2026-11-05
- A plain-object default export loads and registers.
  Seen: OpenClaw 2026.10.10, a probe plugin loaded through `plugins.load.paths`, then `openclaw plugins inspect`
- `api.registrationMode` seen at load and after an agent turn.
  Seen: OpenClaw 2026.10.10, the probe plugin logged `api.registrationMode` on each registration
- The six values of `api.registrationMode`.
  Source: [`plugin-registration.types.ts` L503–L509](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-registration.types.ts#L503-L509)
  Documentation: [Registration mode](https://docs.openclaw.ai/plugins/sdk-entrypoints/registration-mode#registration-mode), read on 2026-11-05
- The loader calls `register(api)` once per load.
  Source: [`loader-runtime-candidate.ts` L610–L619](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-candidate.ts#L610-L619), [`loader-registration-plan.ts` L39–L64](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L39-L64)
- The four modes a plugin that is not a channel meets.
  Source: [`loader-registration-plan.ts` L39–L64](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-registration-plan.ts#L39-L64)
- Gateway startup loads plugins in `full` mode.
  Source: [`server-plugins.ts` L440–L456](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugins.ts#L440-L456), [`server-core-runtime.ts` L446–L466](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-core-runtime.ts#L446-L466)
- A load with `activate: false` runs in `discovery` mode.
  Source: [`loader-load-context.ts` L229–L231](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-load-context.ts#L229-L231), [`loader.ts` L18–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader.ts#L18-L20)
- An agent turn reuses or builds a registry.
  Source: [`runtime-plugins.ts` L308–L330](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/runtime-plugins.ts#L308-L330), [`prepared-model-runtime.inbound-registry.ts` L87–L117](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/prepared-model-runtime.inbound-registry.ts#L87-L117), [`loader-runtime-core.ts` L85–L114](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L85-L114)
- When a prepared turn borrows from the Gateway registry.
  Source: [`prepared-model-runtime.inbound-registry.ts` L63–L78](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/prepared-model-runtime.inbound-registry.ts#L63-L78), [`loader-runtime-core.ts` L105–L113](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L105-L113), [`loader-runtime-core.ts` L479](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L479)
- A borrowed plugin skips `register` in that load.
  Source: [`loader-runtime-core.ts` L539–L549](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-runtime-core.ts#L539-L549), [`registry-contributions.ts` L38–L99](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-contributions.ts#L38-L99), [`registry-empty.ts` L4–L59](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-empty.ts#L4-L59)
- Chat dispatch reads commands from the current registry.
  Source: [`plugin-command-registry.ts` L6–L14](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-registry.ts#L6-L14), [`plugin-command-runtime.ts` L189–L197](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/plugin-command-runtime.ts#L189-L197), [`commands-plugin.ts` L43–L47](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/commands-plugin.ts#L43-L47)
- A turn's own registry is the request scope for dispatch.
  Source: [`gateway-request-scope.ts` L184–L203](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime/gateway-request-scope.ts#L184-L203), [`runtime-plugins.ts` L375–L377](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/runtime-plugins.ts#L375-L377), [`dispatch-from-config.ts` L207](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/dispatch-from-config.ts#L207), [`dispatch-from-config.gather.ts` L535–L547](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/reply/dispatch-from-config.gather.ts#L535-L547)
- `/commands` reads the same registry as chat dispatch.
  Source: [`commands.ts` L52](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/commands.ts#L52), [`runtime.ts` L499–L503](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime.ts#L499-L503), [`gateway-request-scope.ts` L291–L299](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/runtime/gateway-request-scope.ts#L291-L299)
- An agent run takes a plugin's tools from the registry that holds them.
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
  Documentation: [Registration mode](https://docs.openclaw.ai/plugins/sdk-entrypoints/registration-mode#registration-mode), read on 2026-11-05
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
- `/commands` and `/model-router-scope` after an install into the Gateway.
  Seen: OpenClaw 2026.10.10, the plugin's npm tarball installed with `npm-pack:`, commands sent through `chat.send` over the Gateway WebSocket, 2026-11-06
- A `sessions_spawn` rewrite in a Gateway chat turn.
  Seen: OpenClaw 2026.10.10, the plugin's npm tarball installed with `npm-pack:`, one `chat.send` turn over the Gateway WebSocket, 2026-11-06
- A prepared generation's hook runner reads its own registry alone.
  Source: [`agent-command.ts` L692–L699](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-command.ts#L692-L699), [`hook-runner-global-state.ts` L123–L127](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L123-L127), [`agent-tools.before-tool-call.policy.ts` L145–L146](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L145-L146), [`hook-runner-global-state.ts` L79–L81](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L79-L81), [`hook-runner-global-state.ts` L109–L114](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global-state.ts#L109-L114)
- Activating a registry initialises the global hook runner.
  Source: [`loader-shared.ts` L414–L431](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/loader-shared.ts#L414-L431)
- `api.on("before_tool_call", …)` accepted with options.
  Seen: OpenClaw 2026.10.10, the probe plugin's `register`
- `api.pluginConfig` holds only the plugin's own config.
  Seen: OpenClaw 2026.10.10, the probe plugin printed `api.pluginConfig`, `api.config` and the member names of `api`
- A plugin from `plugins.load.paths` without an install record.
  Seen: OpenClaw 2026.10.10, `openclaw plugins inspect` of the probe plugin

## OpenClaw hook and spawn

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- The `before_tool_call` event, context and results.
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy), read on 2026-11-05
- A returned `params` rewrites the tool parameters.
  Documentation: [`tool-policy.md` L68–L70](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/tool-policy.md#L68-L70)
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy), read on 2026-11-05
- Native Codex tools reject parameter rewrites.
  Source: [`native-hook-relay-codec.ts` L15–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/harness/native-hook-relay-codec.ts#L15-L20), [`native-hook-relay-events.ts` L195–L203](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/harness/native-hook-relay-events.ts#L195-L203), [`hooks.ts` L218–L222](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hooks.ts#L218-L222)
  Documentation: [`tool-policy.md` L74–L76](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/tool-policy.md#L74-L76)
  Documentation: [Tool call policy hooks, Tool call policy](https://docs.openclaw.ai/plugins/hooks/tool-policy#tool-call-policy), read on 2026-11-05
- `subagent_spawning` was removed.
  Source: [`hook-types.ts` L124–L127](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-types.ts#L124-L127), [`registry-records.ts` L318–L335](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/compat/registry-records.ts#L318-L335)
  Documentation: [`removed-surfaces.md` L242–L265](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/sdk-migration/removed-surfaces.md#L242-L265)
- Swarm's `agents.run` passes through the hook.
  Source: [`code-mode-swarm.runtime.ts` L109–L116](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/code-mode-swarm.runtime.ts#L109-L116), [L189–L192](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/code-mode-swarm.runtime.ts#L189-L192), [`tool-search-catalog.ts` L156–L160](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tool-search-catalog.ts#L156-L160)
- `hooks.timeouts` precedence.
  Documentation: [`reference.md` L53–L76](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L53-L76)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution), read on 2026-11-05
- `before_tool_call` default timeout and fail-closed.
  Source: [`hook-runner-global.ts` L40–L44](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-runner-global.ts#L40-L44), [`hooks.ts` L497–L507](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hooks.ts#L497-L507)
  Documentation: [`reference.md` L93](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L93)
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution), read on 2026-11-05
- A hook timeout does not abort the handler.
  Documentation: [Hook reference, Registration and execution](https://docs.openclaw.ai/plugins/hooks/reference#registration-and-execution), read on 2026-11-05
- `ctx.abortSignal` aborts only on cancellation.
  Source: [`hook-types.ts` L531](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-types.ts#L531)
  Documentation: [`reference.md` L78–L80](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/plugins/hooks/reference.md#L78-L80)
- `api.logger` is bound once.
  Source: [`registry-api.ts` L120–L125](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/registry-api.ts#L120-L125), [`api-builder.ts` L143](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/api-builder.ts#L143)
- The spawn ran unchanged at the plugin's routing limit.
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn` on a copy of the state folder, 2026-11-11
- The operator's per-hook timeout beat the plugin's.
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, after `gateway.tools.allow` named it
- The event and context keys the handler saw.
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, after `gateway.tools.allow` named it
- The hook wraps the tool, and loopback MCP calls run it.
  Source: [`agent-tools.before-tool-call.wrapper.ts` L253](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L253), [`mcp-http.handlers.ts` L170–L197](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/mcp-http.handlers.ts#L170-L197)
- `before_tool_call` receives the arguments the tool reads next.
  Source: [`agent-tools.before-tool-call.wrapper.ts` L393–L424](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L393-L424), [L446–L452](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L446-L452), [L483–L492](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.wrapper.ts#L483-L492), [`agent-tools.before-tool-call.policy.ts` L265](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L265), [L300–L313](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/agent-tools.before-tool-call.policy.ts#L300-L313)
  Source: `sessions-spawn-tool.ts` holds no `prepareBeforeToolCallParams`, which `common.ts` L42 declares as an optional tool member
- How `sessions_spawn` reads its parameters.
  Source: [`sessions-spawn-tool.ts` L432](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L432), [L440–L441](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L440-L441), [L459](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L459), [L470–L471](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L470-L471), [`common.ts` L96–L123](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/common.ts#L96-L123), [`param-key.ts` L4–L31](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/param-key.ts#L4-L31)
- A `{ params: { model, thinking } }` rewrite on a real spawn.
  Seen: OpenClaw 2026.10.10, `POST /tools/invoke` with `sessions_spawn`, then the child's transcript
- The same rewrite on the Claude CLI backend.
  Seen: OpenClaw 2026.10.10, one agent turn on the `claude-cli` backend, read from the Gateway log and the child transcript
- A native sub-agent inherits model and thinking.
  Documentation: [Sub-agent tool reference, Tool: `sessions_spawn`](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-sessions_spawn), read on 2026-11-05
- The parameters of `sessions_spawn`.
  Documentation: [Sub-agent tool reference, Tool parameters](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters), read on 2026-11-05
- A visible session and the thinking override.
  Documentation: [`tool-reference.md` L266](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/docs/tools/subagents/tool-reference.md#L266)
  Documentation: [Sub-agent tool reference, Tool parameters](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters), read on 2026-11-05
- Invalid and unsupported `thinking` levels.
  Source: [`subagent-spawn-thinking.ts` L24–L30](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/spawn/subagent-spawn-thinking.ts#L24-L30), [`subagent-spawn-plan.ts` L78–L87](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/subagents/spawn/subagent-spawn-plan.ts#L78-L87), [`thinking.ts` L421–L441](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/thinking.ts#L421-L441), [`thinking.shared.ts` L61–L83](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/auto-reply/thinking.shared.ts#L61-L83)
  Seen: OpenClaw 2026.10.10, the probe plugin listed `resolveThinkingPolicy` among the members of `api.runtime.agent`
- Native subagent model selections keep their precedence.
  Documentation: [Model failover, Selection source policy](https://docs.openclaw.ai/concepts/model-failover#selection-source-policy), read on 2026-11-05
- `outputSchema` and `collect`.
  Source: [`sessions-spawn-tool.ts` L243–L247](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L243-L247), [L402–L404](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/tools/sessions-spawn-tool.ts#L402-L404)
  Documentation: [Swarm](https://docs.openclaw.ai/tools/swarm), read on 2026-11-05
- `sandbox: "require"` and CLI backends.
  Documentation: [Sub-agent tool reference, `sandbox`](https://docs.openclaw.ai/tools/subagents/tool-reference#tool-parameters), [CLI backends](https://docs.openclaw.ai/gateway/cli-backends), read on 2026-11-05

## OpenClaw commands and owner check

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- `requiredScopes` and `senderIsOwner`.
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
  Documentation: [Manage plugins, Use the Control UI](https://docs.openclaw.ai/plugins/manage-plugins#use-the-control-ui), read on 2026-11-05

## OpenClaw runtime, logs and environment

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- The Gateway ran on Bun.
  Seen: OpenClaw 2026.10.10, the probe plugin's handlers printed `typeof` of each and fetched `https://api.typesafe.ai/`
- A config write replaces the plugin's runtime instance after a drain.
  Source: [`server-plugin-reload-cleanup.ts` L30](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L30), [L107–L110](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L107-L110), [L332–L335](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload-cleanup.ts#L332-L335), [`server-plugin-reload.ts` L404](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/server-plugin-reload.ts#L404), [`http-request-authority.ts` L143–L148](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/gateway/http-request-authority.ts#L143-L148)
  Seen: OpenClaw 2026.10.10, a command write at 11:25:22 left a spawn at 11:25:30 under the old scope, and the replacement applied at 11:25:43; three runs showed about 9 s; a spawn that overlapped the replacement could fail with `Gateway requester authority changed`, 2026-11-06
- The methods of `api.logger`.
  Documentation: [Plugin SDK overview, Registration API](https://docs.openclaw.ai/plugins/sdk-overview#registration-api), read on 2026-11-05
- The workspace `.env` is a lower-trust source.
  Source: [`dotenv.ts` L21–L78](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/infra/dotenv.ts#L21-L78), [L238–L247](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/infra/dotenv.ts#L238-L247)
  Documentation: [Environment variables, Provider credentials and workspace `.env`](https://docs.openclaw.ai/help/environment#provider-credentials-and-workspace-env), read on 2026-11-05
- `secretInputs` values reach the plugin resolved.
  Documentation: [Manifest config and secrets, secretInputs paths](https://docs.openclaw.ai/plugins/manifest/config-and-secrets#secretinputs-paths), `docs/plugins/manifest/config-and-secrets.md` L71, read on 2026-11-05

## OpenClaw question tool

Read in the source at commit `847611dcaa3b` (tag `v2026.11.3`), not in a live run. The WhatsApp, Signal and iMessage channel pages were read at `main` commit `8e6768f91235`.

- The tool is `ask_user`.
  Source: [`ask-user-tool.ts` L468–L473](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/src/agents/tools/ask-user-tool.ts#L468-L473)
- The shape of an `ask_user` call.
  Documentation: [`ask-user.md` L147–L163](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L147-L163), [L70–L71](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L70-L71)
- Only the main session gets `ask_user`.
  Source: [`openclaw-tools.registration.ts` L136–L149](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/src/agents/openclaw-tools.registration.ts#L136-L149)
  Documentation: [`ask-user.md` L15–L16](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L15-L16)
- The surfaces that show the prompt.
  Documentation: [`ask-user.md` L22–L48](https://github.com/openclaw/openclaw/blob/847611dcaa3bf0e2783335f961dd1fd0580e4d9f/docs/tools/ask-user.md#L22-L48)
- WhatsApp, Signal and iMessage lack `ask_user`.
  Documentation: [`whatsapp.md` L243–L244](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/whatsapp.md#L243-L244), [`signal.md` L433–L434](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/signal.md#L433-L434), [`rich-messages.md` L121–L122](https://github.com/openclaw/openclaw/blob/8e6768f91235b7b094f7f8dde96735d727a3f748/docs/channels/imessage/rich-messages.md#L121-L122)

## OpenClaw gaps

Documentation pages read on 2026-11-05. Files linked by permalink read at commit `d48be80a6379`, the commit of OpenClaw 2026.10.10.

- The documentation disagrees on updates: one page says they need a stopped Gateway, another says an update refreshes a running one.
  Documentation: [update page](https://docs.openclaw.ai/cli/plugins/uninstall-and-update), [manage page](https://docs.openclaw.ai/plugins/manage-plugins#apply-changes-and-inspect), read on 2026-11-05
- The meeting bot's realtime consult runs an agent under a sub-agent session key without the tool.
  Source: [`agent-consult.ts` L92–L121](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/meeting-bot/agent-consult.ts#L92-L121)
- `before_model_resolve` replaces a run's model, provider and fallback chain, and its result holds no thinking level.
  Source: [`hook-before-agent-start.types.ts` L1–L20](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-before-agent-start.types.ts#L1-L20), [`run-entry-model-selection.ts` L17–L63](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/embedded-agent-runner/run-entry-model-selection.ts#L17-L63), [`setup.ts` L82–L137](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/embedded-agent-runner/run/setup.ts#L82-L137), [`spawn-plan.ts` L60–L66](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/agents/spawn-plan.ts#L60-L66), [`hook-agent-context.types.ts` L26–L67](https://github.com/openclaw/openclaw/blob/d48be80a63791215ff337596cf93f0cb5b80a233/src/plugins/hook-agent-context.types.ts#L26-L67)
