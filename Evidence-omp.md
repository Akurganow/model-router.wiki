Evidence for the facts about Oh My Pi that the repository states in [docs/clients.md](https://github.com/Akurganow/model-router/blob/main/docs/clients.md). A heading here matches a heading there.

Documentation is the Markdown under `docs/` in `can1357/oh-my-pi`, and source is the TypeScript under `packages/`.
A link is a permalink at the commit its section names.

## Oh My Pi

Oh My Pi, read at commit `96e4d8e`, the head of `main` on 2026-11-05, unless a section below names another.

- How the runs were set up.
  omp install names: a scratch config root and a local stand-in for the npm registry, with nothing published.
  omp install names: source paths name the `@oh-my-pi/pi-coding-agent@18.16.0` npm package, and no documentation page was read for these facts.
  omp per-call model: `packages/coding-agent` at tag `v18.16.0` is `@oh-my-pi/pi-coding-agent@18.16.0`; items that name 18.12.6 link commit `45c35e4`, and items that name 18.18.9 link commit `50da2d3`.
  omp tool_call cost and timeout, omp model roles and omp thinking levels: source items link tags `v18.12.6` (commit `45c35e4`) and `v18.18.9` (commit `50da2d3`).
  omp tool_call cost and timeout: omp from npm and a local stand-in model provider.
  omp model roles: omp from npm, a probe extension, a throwaway agent folder and a local stand-in model provider.
  omp thinking levels: omp from npm, a probe extension and a local stand-in model provider that logged each request's `model` and `reasoning_effort`.

## omp manifest and settings

Read at commit `96e4d8e`, the head of `main` on 2026-11-05.

- Marketplace installs load the extension modules that `omp.extensions` declares, and installation symlinks the cached plugin into the scope's `node_modules` and records it in `omp-plugins.lock.json`.
  Documentation: [`marketplace.md` L18](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L18)
- An extension package declares `omp.extensions`, the loader also accepts the legacy `pi` key, and entries may be `.ts`, `.js`, `.mjs` or `.cjs` files.
  Documentation: [`authoring-extensions.md` L104–L137](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/skills/authoring-extensions.md#L104-L137)
- The loader reads the `omp` object or `pi`, copies the package `version` into it, and treats a package with neither as no omp plugin.
  Source: [`loader.ts` L194–L199](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/loader.ts#L194-L199)
- The manifest's optional `settings` map and its schema types.
  Source: [`types.ts` L25–L49](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L25-L49), [L55–L93](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L55-L93)
- Plugin settings are stored in `omp-plugins.lock.json`, keyed by package name and then by setting key.
  Source: [`types.ts` L141–L146](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L141-L146)
- The lockfile sits in `plugins/` under the scope root and is written with owner-only permissions.
  Documentation: [`marketplace.md` L228–L248](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L228-L248)
- `<project>/.omp/plugin-overrides.json` overrides a plugin's features and settings.
  Documentation: [`plugin-manager-installer-plumbing.md` L59](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/plugin-manager-installer-plumbing.md#L59)
  Source: [`types.ts` L153–L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L153-L164)
- An extension's settings read gives the stored values only: a setting with a manifest default and no stored value is absent from it, and `omp plugin config get` falls back to that default.
  Read at omp 18.20.0 (commit `c308970263ae`) on 2026-11-21.
  Source: the read merges the lockfile's settings with the project override and applies no default, [`loader.ts` L475–L483](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/extensibility/plugins/loader.ts#L475-L483), and reads the lockfile at [`loader.ts` L56–L64](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/extensibility/plugins/loader.ts#L56-L64); `config get` falls back to the manifest default, [`plugin-cli.ts` L1002–L1004](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/cli/plugin-cli.ts#L1002-L1004)
  Seen: omp 18.20.0 on 2026-11-21, `omp -p` with a scratch extension that prints its settings read, then `omp plugin config get`. The read held only the stored value, and `config get` printed `direct`, the manifest default of a setting that was not stored.
- A stored `enum` value that a newer manifest no longer lists stays in the lockfile across an upgrade and reaches the extension as stored; `omp plugin config validate` reports it with `Must be one of: …` and exits 1.
  Read at omp 18.20.0 (commit `c308970263ae`) on 2026-11-21.
  Source: the read applies no check, [`loader.ts` L475–L483](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/extensibility/plugins/loader.ts#L475-L483); `config validate` checks each stored value, [`plugin-cli.ts` L1094–L1100](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/cli/plugin-cli.ts#L1094-L1100), prints the failure and exits 1, [L1110–L1116](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/cli/plugin-cli.ts#L1110-L1116); the `enum` message is in [`manager.ts` L1346–L1349](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/coding-agent/src/extensibility/plugins/manager.ts#L1346-L1349)
  Seen: omp 18.20.0 on 2026-11-21, `omp plugin upgrade` from a manifest that lists `auto` to one that does not, then `omp plugin config validate`. The lockfile and the read after the upgrade still held `auto`, and validate printed `Must be one of: typesafe, openai, google` and exited 1.
- Extension-package discovery also reads a package's sibling folders `skills/`, `hooks/pre|post/`, `tools/`, `commands/`, `rules/`, `prompts/` and `.mcp.json`.
  Source: [`omp-plugins.ts` L1–L18](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/discovery/omp-plugins.ts#L1-L18)
- Extension modules load at session start, and after an install `/reload-plugins` refreshes agents, skills and commands, and a restart loads new extension modules.
  Documentation: [`marketplace.md` L80](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L80), [`extension-loading.md` L167–L176](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/extension-loading.md#L167-L176)

## omp catalogue

Read at commit `96e4d8e`, the head of `main` on 2026-11-05.

- omp reads `.omp-plugin/marketplace.json` first and falls back to `.claude-plugin/marketplace.json`, and a repository may ship both.
  Documentation: [`marketplace.md` L16](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L16), [L100](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L100)
  Source: [`fetcher.ts` L224](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L224)
- Required catalogue and entry fields, the `./` start of a string `source`, and how omp treats an invalid entry and extra fields.
  Documentation: [`marketplace.md` L129–L133](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L129-L133), [L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L164)
  Source: [`fetcher.ts` L123–L215](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L123-L215)
- Name rules for marketplaces, plugins and plugin ids: allowed characters, start and end, and the length limits.
  Documentation: [`marketplace.md` L252–L258](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L252-L258)
- A git or local marketplace source holds a catalogue at one of the two paths, and a local source is a path such as `./path`, `~/path` or `/path`.
  Documentation: [`marketplace.md` L86–L96](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L86-L96)

## omp install and update

Read at commit `96e4d8e`, the head of `main` on 2026-11-05.

- The install and upgrade commands and the default scope.
  Documentation: [`marketplace.md` L20–L25](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L20-L25), [L63–L78](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L63-L78)
  Seen: omp 18.12.6, 2026-10-24, `omp plugin marketplace add` of a checkout's path printed `✔ Added marketplace`, then `omp plugin install model-router@model-router` printed `✔ Installed model-router from model-router (<version>)`
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, an install of the plugin from a checkout and from an unpacked tarball, and one `get_available_commands` request to `omp --mode rpc --no-ui` with a local stand-in model provider; the plugin's commands loaded
- Where the installed version comes from, and its fallbacks.
  Documentation: [`marketplace.md` L137](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L137)
- An upgrade of all plugins compares only catalogue entries that declare `version`, by a semver rule and a non-semver rule, and ignores `--scope`.
  Documentation: [`marketplace.md` L223](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L223)
- `marketplace update` refreshes catalogues only, and `upgrade` reinstalls every installed scope when `--scope` is omitted and keeps settings and disabled state.
  Documentation: [`marketplace.md` L221–L224](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L221-L224)
  Seen: omp 18.16.0, 2026-11-05, `omp plugin upgrade @probe-scratch/settings-probe` moved an npm plugin from 0.0.1 to 0.0.2 and kept the stored setting, and before 0.0.2 existed it printed `is up to date (0.0.1)`; `omp plugin upgrade probe@probe-market` also kept the settings, after a catalogue entry gained a higher `version`
- `marketplace.autoUpdate` values, the default, and what `notify` does.
  Documentation: [`marketplace.md` L225](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L225)

## omp install names

Read at omp 18.16.0 on 2026-11-05.

- omp passes an extension no plugin name, and its API object has no member that names the plugin, the package, the manifest or the settings.
  Seen: omp 18.16.0, 2026-11-05, an extension printed its API member names while `omp --mode rpc --no-ui` loaded it
- omp keys lockfile entries, the `node_modules/<name>` link and the project override by the installed `package.json` name, a lookup under another name finds no settings, and two installed plugins each read their own setting.
  Seen: omp 18.16.0, 2026-11-05, an extension looked up its settings under each candidate name after `omp plugin install` and `omp plugin config set`
  Seen: omp 18.16.0, 2026-11-05, a project override file written for the npm plugin overrode its stored setting and left the catalogue plugin's value alone, checked with `omp plugin config get` and an extension's settings read after the file was written
  Seen: omp 18.16.0, 2026-11-05, one session that loaded both extensions, each read its own setting, and no value crossed over
- A catalogue install stores settings under the package name, and `omp plugin config set` takes that name.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin marketplace add`, `omp plugin install probe@probe-market`, `omp plugin config set`
- An npm install of a scoped package stores settings under the scoped name, and the unscoped name is not found.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin install @probe-scratch/settings-probe`, `omp plugin config set`
- `omp plugin install` takes a registry name for npm, a `.tgz` path fails with `ENOTDIR`, and a local folder installs by link.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin install` of a tarball path
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/cli/classify-install-target.ts` L92–L112
- omp rejects a catalogue plugin whose package name equals an installed package name, case-insensitively.
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/extensibility/plugins/marketplace/manager.ts` L1089–L1135
- The settings read of an extension covers the user scope lockfile only, and a plugin installed with `--scope project` keeps its lockfile under the project, which that read does not see.
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/extensibility/plugins/loader.ts` L489–L491

## omp per-call model

Read at omp 18.16.0 (commit `650f3a1`), unless an item names another release.

- A `task` item's `model` is one exact `provider/model-id` selector, and omp accepts it only while `task.perCallModel` is `on`, a setting that defaults to `off`.
  Documentation: [`task.md` L50](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/docs/tools/task.md#L50)
- The per-call model check runs before any spawn, except for `seance`, and the whole call fails when the setting is off, the value is not one exact selector or it is a role alias.
  Source: [`task/index.ts` L330–L331](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L330-L331); [`structured-subagent.ts` L363–L373](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L363-L373)
- An item whose agent is `seance` skips that check, the bundled `seance` agent takes `model` as its source session's model, and an agent that shadows the name takes it as a per-call model.
  Source: [`task/index.ts` L360–L372](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L360-L372), [L374–L379](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L374-L379)
- An accepted per-call model replaces the agent's model and the task role, becomes the spawn's only model pattern, and leaves the spawn no model role.
  Documentation: [`task.md` L129](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/docs/tools/task.md#L129)
  Source: [`structured-subagent.ts` L595–L597](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L595-L597)
- `before_subagent_spawn` sends the per-call model as `patterns`, or the agent's own patterns when the item sets no model, and a returned `model` replaces them, a per-call model included.
  Source: [`structured-subagent.ts` L658–L674](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L658-L674)
- With `task.perCallModel` on, a role that a spawn hook returns wins over the item's own `model`.
  Seen: omp 18.16.0, 2026-11-06, with `task.perCallModel` set to `on` and one `task` call of two items, each `model` a `provider/model-id`, a hook returned `@smol` for the item that named a large model and `@slow` for the item that named a small one, and each spawn ran on the role
- omp 18.12.6 has no `task.perCallModel` setting, and the setting arrived in 18.14.2.
  Documentation: [`CHANGELOG.md` L566 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/CHANGELOG.md#L566), the 18.14.2 entry
- At omp 18.12.6 (commit `45c35e4`), the docs mark the item `model` as seance only, and the task tool passes it on as the request model for any agent, which outranks the agent's own model.
  Documentation: [`task.md` L47](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/tools/task.md#L47)
  Source: [`task/index.ts` L346](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L346), [L923](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L923), [`structured-subagent.ts` L434](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L434)
- From omp 18.18.4 the `task` tool advertises the item `model` only when `task.perCallModel` is `on` or the bundled seance is spawnable.
  Documentation: [`CHANGELOG.md` L143 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/CHANGELOG.md#L143), the 18.18.4 entry

## omp tool_call cost and timeout

Read at omp 18.12.6 and 18.18.9 on 2026-11-11.

- The speculation host refuses early work with the reason `active extension lifecycle handler` while any extension has a handler for `tool_call`, `tool_result`, `tool_approval_requested` or `tool_approval_resolved`.
  Source: [`speculation/host.ts` L76–L83 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L76-L83), [L76–L83 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L76-L83)
- Early task launch asks that gate: the task tool calls `authorizeLaunch` before a launch, and `authorizeLaunch` calls the policy gate.
  Source: [`task/index.ts` L696 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L696), [L909–L910 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/index.ts#L909-L910); [`speculation/host.ts` L216–L234 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L216-L234), [L216–L235 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L216-L235)
- `task.speculativeLaunch` is on by default, starts each subagent as soon as its `tasks[]` item has streamed, and needs no lifecycle handlers.
  Source: [`task/settings.ts` L268–L279 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L268-L279), [L311–L322 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L311-L322)
  Documentation: [`task.md` L137 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/tools/task.md#L137), [L164 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/docs/tools/task.md#L164)
- Early local reads ask the same gate, and `tools.speculativeExecution.enabled`, which turns them on, is experimental and off by default.
  Source: [`speculation/host.ts` L142–L155 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L142-L155), [L142–L155 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L142-L155); [`tools/settings.ts` L875–L886 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/tools/settings.ts#L875-L886), [L921–L932 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/tools/settings.ts#L921-L932)
- The default tool approval mode is `yolo`, so without a `tool_call` handler speculative task launch is active by default.
  Source: [`tools/settings.ts` L314–L318 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/tools/settings.ts#L314-L318), [L315–L319 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/tools/settings.ts#L315-L319)
- `pi.on("tool_call", handler)` takes no tool filter, the runner counts any handler for the event name, and `tool_execution_start` is a mirrored notification that does not gate dispatch.
  Source: [`extensibility/extensions/types.ts` L1714 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/types.ts#L1714), [L1951 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/types.ts#L1951); [`extensibility/extensions/runner.ts` L1380–L1388 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1380-L1388), [L1558–L1566 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L1558-L1566); [`extensibility/extensions/lifecycle-mirror.ts` L154–L163 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/lifecycle-mirror.ts#L154-L163), [L154–L163 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/lifecycle-mirror.ts#L154-L163)
- The veto is in every omp version the plugin supports: it first appears in 18.1.19, and `task.speculativeLaunch` in 18.4.3.
  Source: the `@oh-my-pi/pi-coding-agent` npm packages 18.1.18, 18.1.19, 18.4.2 and 18.4.3, searched for the veto reason and the setting name
- `extensionHandlers.toolCallTimeoutMs` is a number with a default of 30000, and time spent in omp's own dialogs does not count against it.
  Source: [`extensibility/settings.ts` L151–L162 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/settings.ts#L151-L162), [L158–L169 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/settings.ts#L158-L169)
- omp reads the setting on every tool call, keeps a finite value above 0 and replaces any other value with 30000.
  Source: [`extensibility/extensions/runner.ts` L1945–L1990 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1945-L1990), [L2324–L2369 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2324-L2369); [`extensibility/extensions/runner.ts` L133–L146 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L133-L146), [L149–L162 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L149-L162)
- When a `tool_call` handler passes the timeout, omp blocks the tool call with the reason `Extension <path> timed out after <n>ms`.
  Source: [`extensibility/extensions/runner.ts` L1973 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1973), [L2352 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2352)
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, `omp -p` with a probe extension: with the setting at 2000 and a `tool_call` handler that slept 3000 ms, the `task` call ended with `Extension <path> timed out after 2000ms`, and no subagent request reached the provider
- A `before_subagent_spawn` handler gets a fixed 30 s, `extensionHandlerTimeoutMs`, and on that timeout omp logs it and the spawn goes on without a model change.
  Source: [`extensibility/extensions/runner.ts` L2309 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L2309), [L2690 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2690); [`extensibility/extensions/runner.ts` L1609–L1681 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1609-L1681), [L1925–L1998 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L1925-L1998)
- An extension reads the configured value through omp's settings lookup, which gives 30000 when no value is set.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, `omp -p` with a probe extension that read `lookup("extensionHandlers.toolCallTimeoutMs")?.get(pi.pi.settings)`: it got 30000 with no setting and 2000 with the setting at 2000

## omp model roles

Read at omp 18.12.6 and 18.18.9.

- omp knows 16 roles, `midl` is not one of them, and only `smol`, `slow` and the kind roles have priority lists.
  Source: [`config/model-roles.ts` L56–L91 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-roles.ts#L56-L91), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-roles.ts#L56-L91); [`tui/src/overlays/model-browser.ts` L55–L103 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-browser.ts#L55-L103), [L61–L109 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-browser.ts#L61-L109)
- Model roles live under `modelRoles` in `config.yml`, a role's value is a model selector, and a chat role's value can end in a thinking selector.
  Documentation: [`docs/models.md` L686, L699 and L749 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/models.md#L686), [L807, L820 and L871 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/docs/models.md#L807)
- The Roles view of `/models` names `smol` Fast and `slow` Thinking, and ends with a `+ New role…` row that adds a custom role.
  Source: [`config/model-roles.ts` L58–L59 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-roles.ts#L58-L59), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-roles.ts#L58-L59), [`overlays/model-hub.ts` L82 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-hub.ts#L82), [the same line at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-hub.ts#L82)
- `modelRoles` accepts any role name, so a role such as `midl` needs no change in omp.
  Source: [`config/model-settings.ts` L109 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-settings.ts#L109), [the same line at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-settings.ts#L109)
- A custom role that `modelRoles` names resolves, and a spawn hook that returns it runs the child on the configured model; a role it does not name gives `undefined`, and a hook that returns it fails the subagent.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, `ctx.models.resolve("@mid")` gave the configured model, and a spawn hook that returned `@mid:medium` ran it at `medium`; a hook that returned a role that `modelRoles` does not name failed the subagent with `Error: No model selected.` and exit code 1
- `ctx.models.resolve` resolves against `modelRegistry.getAvailable()`, which checks configured auth without running a key command; a built-in provider with no credential gives `undefined`, and a `models.yml` provider whose `apiKey` command prints nothing gives a full model.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-13
  Source: [`extensibility/extensions/model-api.ts` L19–L38 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/model-api.ts#L19-L38), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/model-api.ts#L19-L38), [`config/model-registry.ts` L3093 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-registry.ts#L3093), [L3475–L3509 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-registry.ts#L3475-L3509)
  Seen: omp 18.12.6 and 18.18.9, 2026-11-13, a hook that returned the role of that `models.yml` provider ran the child on the parent's model, with exit 0 and no error
- A `smol` or `slow` role that `modelRoles` does not name resolves through an explicitly configured `default` model before omp's built-in priority list.
  Source: [`config/model-resolver.ts` L1102–L1104 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-resolver.ts#L1102-L1104), [L1168–L1170 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-resolver.ts#L1168-L1170)
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, with `smol` unset, `ctx.models.resolve("@smol")` gave the `default` model
- A child's retry fallback chain is `retry.fallbackChains` at the spawn's own model role, kept from before the role's expansion, and otherwise at `default`; a role that a spawn hook returns does not change the spawn's role.
  Source: [`task/executor.ts` L285–L326](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L285-L326) and [L4414–L4423 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4414-L4423), [L319–L353](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L319-L353) and [L4733–L4741 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4733-L4741)

## omp thinking levels

Read at omp 18.12.6 and 18.18.9 on 2026-11-11.

- A `model` that a spawn hook returns replaces the patterns and expands like a role, and a role alias with a level suffix expands to every pattern of the role with that suffix.
  Source: [`task/structured-subagent.ts` L492–L521 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L492-L521), [`task/structured-subagent.ts` L686–L715 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L686-L715); [`config/model-resolver.ts` L1194–L1241 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-resolver.ts#L1194-L1241), [`config/model-resolver.ts` L1260–L1307 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-resolver.ts#L1260-L1307)
- How omp reads a level suffix after a pattern's last colon: the accepted levels, the two-character prefix rule, the case sensitivity, and the suffixes that stay part of the model id.
  Source: [`tui/src/thinking.ts` L59–L93 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/thinking.ts#L59-L93), [`tui/src/thinking.ts` L59–L93 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/thinking.ts#L59-L93); [`tui/src/overlays/model-selector.ts` L14–L52 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-selector.ts#L14-L52), [`tui/src/overlays/model-selector.ts` L14–L52 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-selector.ts#L14-L52)
- The ladder's four efforts, `low`, `medium`, `high` and `xhigh`, are omp `Effort` values with the same strings.
  Source: [`agent/src/thinking.ts` L8–L17 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/agent/src/thinking.ts#L8-L17), [`catalog/src/effort.ts` L1–L18 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/catalog/src/effort.ts#L1-L18)
- The executor's ranking of the sources of a level: the item's `effort`, an explicit `:level`, the agent's own level, and a level derived from the pattern.
  Source: [`task/executor.ts` L4484–L4508 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4484-L4508), [L4815–L4848 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4815-L4848)
- omp passes the item's `effort` on only while `task.enableEffort` is on, and the setting defaults to off.
  Source: [`task/index.ts` L795–L804 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L795-L804), [`task/index.ts` L1024–L1033 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/index.ts#L1024-L1033); [`task/settings.ts` L281–L292 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L281-L292), [`task/settings.ts` L324–L335 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L324-L335)
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, with `task.enableEffort` off, an item `effort: "hi"` changed nothing without the plugin: the child ran the parent's model at `high`
- `task.maxEffort` values, default and reach: it applies only to the item's `effort` or a per-call model, not to a level the spawn hook sets.
  Source: [`task/settings.ts` L456–L469 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L456-L469), [`task/settings.ts` L599–L612 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L599-L612); [`task/executor.ts` L4490 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4490), [L4824–L4825 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4824-L4825)
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, `task.maxEffort: low` with a hook `@smol:high` ran the child at `high`
- The bundled `task` agent runs at `auto`, which lets omp pick the effort per prompt, and `sonic` at `medium`.
  Source: [`task/agents.ts` L53–L71 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/agents.ts#L53-L71), [`task/agents.ts` L53–L71 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/agents.ts#L53-L71)
- The spawn event's `patterns` are the expanded model patterns omp would spawn with, filled from the spawn policy's model override, so the list can be empty, and a hook that returns an empty list leaves the policy unchanged.
  Source: [`extensibility/extensions/types.ts` L1075–L1086 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/types.ts#L1075-L1086), [`extensibility/extensions/types.ts` L1221–L1232 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/types.ts#L1221-L1232); [`task/structured-subagent.ts` L519 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L519), [L713 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L713)
- At omp 18.18.9 only, a user agent whose model tag names a level ignores the item's `effort`.
  Source: [`task/structured-subagent.ts` L601–L605 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L601-L605), [L676](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L676)
- A level suffix that a `before_subagent_spawn` hook returns sets the child's level, on a role's model or on the parent's model.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, a probe hook returned suffixes: with no hook the child ran on the parent's model at `high`; `@smol:high` ran the small model at `high`, `@smol:xhigh` at `xhigh`, and the event's own patterns with `:low` kept the parent's model at `low`
- With `task.enableEffort` on, the item's `effort` wins over a hook's suffix, and a hook's suffix wins over a project agent's `thinking-level` and over a level on the role.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, with `task.enableEffort` on, an item `effort: "lo"` and a hook `@smol:high` ran the small model at `minimal`, its lowest level; the hook's suffix won over a project agent's `thinking-level: low` and over a level on the `smol` role
- A level on the `smol` role reaches the patterns that a spawn hook receives for the bundled `scout` agent, a level on the `default` role does not reach the patterns of a `task` spawn, a project agent with `thinking-level: low` and no model runs at `low`, and under the `extended` scope the routed effort replaces a level on the `smol` role and a project agent's `thinking-level`.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, under the `extended` scope where an agent is named, `scout` with a level `:low` on the `smol` role: the spawn's patterns read the small stand-in model with `:low`; at level 1 the plugin returned nothing, and the child ran at `low`, as it did without the plugin; at level 2 the plugin returned `@slow:medium`, and the child ran the large model at `medium`
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, a level on the `default` role did not reach the patterns of a `task` spawn, which read the parent's model; without the plugin that child ran at `high`, not at the role's `low`
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, a project agent with `thinking-level: low` and no model ran at `low` without the plugin and at the ladder's `medium` on the large model at level 2

## omp project skills and folders

Read at omp 19.0.0 on 2026-11-19.

- Project skills are read from `.agent/skills` and `.agents/skills` on the walk from the working directory up to the repository root, the walk skips the home folder, and the walk stops at the repository root, at the home folder, or at the filesystem root.
  Source: [`agents.ts` L130–L161](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/agents.ts#L130-L161)
- The same walk reads `.claude/skills`.
  Source: [`claude.ts` L197–L220](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/claude.ts#L197-L220)
- A skill name that two providers give: the priority of the providers, the provider that keeps the bare name, and what happens to the second copy.
  Source: [`skills.ts` L135–L214](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/extensibility/skills.ts#L135-L214), [`claude.ts` L44](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/claude.ts#L44), [`agents.ts` L29](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/agents.ts#L29)
- A skill file reached twice, as through a symbolic link, loads once.
  Source: [`skills.ts` L451–L471](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/extensibility/skills.ts#L451-L471)
- `PI_CONFIG_DIR` names the configuration folder relative to the home folder, and `PI_CODING_AGENT_DIR` names the agent folder.
  Source: [`dirs.ts` L116–L118](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L116-L118), [L331–L334](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L331-L334), [L363–L367](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L363-L367), [L496–L501](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L496-L501)
- A standalone binary creates `natives/<version>` and sets its times at each start; the `natives` folder sits in `~/.omp`, or in `$XDG_DATA_HOME/omp` when that folder exists; an absolute `PI_NATIVES_DIR` moves it, and `PI_CONFIG_DIR` does not.
  Read at omp 18.20.0 (commit `c308970263ae`) on 2026-11-21.
  Source: the folder, with an absolute `PI_NATIVES_DIR` first, [`loader-state.js` L58–L72](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js#L58-L72); the file never names `PI_CONFIG_DIR`, [`loader-state.js`](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js); `prepareNativeVersionDir` creates and touches the folder, [L227–L231](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js#L227-L231); `loadNative` reaches it from the embedded-addon path, [L502–L510](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js#L502-L510), which needs an addon embedded in a standalone build, [`embedded-addon.js` L1–L2](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/embedded-addon.js#L1-L2), and from Windows staging, [L534–L549](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js#L534-L549), gated to Windows at [L140–L142](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/loader-state.js#L140-L142); the module calls `loadNative` at import, [`index.js` L23](https://github.com/can1357/oh-my-pi/blob/c308970263ae13744ea15ab67302e3dac840e266/packages/natives/native/index.js#L23)
  Seen: omp 18.20.0 on 2026-11-21, `omp -p` and `omp plugin` runs with `PI_CONFIG_DIR` set to a copy of the configuration folder. A check after the runs named `natives/<version>` in the default folder as its one changed entry; the run did not show what changed in it.
- The order in which omp picks the first model, and `--model` as the preferred form.
  Documentation: [`models.md` L788–L789](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/docs/models.md#L788-L789), [L809–L817](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/docs/models.md#L809-L817)

## omp gaps

Read at commit `96e4d8e`, the head of `main` on 2026-11-05, unless an item names another.

- `marketplace.md` describes no `omp.settings` block and lists no `privacyPolicyUrl` entry field.
  Documentation: [`marketplace.md` L129–L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L129-L164)
- The catalogue parser preserves extra entry fields, and the code read does not show what omp does with `privacyPolicyUrl`.
  Source: [`fetcher.ts` L123–L215](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L123-L215)
- Some subagents start with no `before_subagent_spawn` event, and omp fires it for eval `agent()` and `workpool()` spawns.
  Read at omp 18.12.6 and 18.18.9 on 2026-11-11.
  Source: [`task/structured-subagent.ts` L492–L521 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L492-L521), [L686–L715 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L686-L715) for `applySpawnHook`; [`eval/agent-bridge.ts` L196 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/eval/agent-bridge.ts#L196), [L204 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/eval/agent-bridge.ts#L204); [`eval/workpool-bridge.ts` L81 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/eval/workpool-bridge.ts#L81), [L80 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/eval/workpool-bridge.ts#L80); [`cleanse/agent.ts` L106–L177 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/cleanse/agent.ts#L106-L177), [L94–L168 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/cleanse/agent.ts#L94-L168); [`vibe/runtime.ts` L1391–L1392 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/vibe/runtime.ts#L1391-L1392), [L1394–L1395 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/vibe/runtime.ts#L1394-L1395); [`task/workpool.ts` L401 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/workpool.ts#L401), [L406 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/workpool.ts#L406); [`task/restore.ts` L89 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/restore.ts#L89), [L90 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/restore.ts#L90)
- The facts of omp manifest and settings and of omp catalogue come from commit `96e4d8e`, and no item covers omp 18.12.6 or 18.18.9 for them.
- The settings-name facts of omp install names come from one run on omp 18.16.0, and no run covers another omp release.
  Source: the `package` job in `.github/workflows/ci.yml` installs the unpacked tarball, lists the package and checks that omp loads it, but reads no setting, so no run exercises the settings name on either omp version that `.github/actions/setup-omp/minimum/package.json` and `.github/actions/setup-omp/latest/package.json` pin
- The local stand-in model of omp thinking levels accepted every level, so no run exercised omp's clamp of a level to the range a model supports.
- No run has shown how a project's `<project>/.omp/plugin-overrides.json` merges with a stored plugin setting, what the interactive settings screen does with a stored value that the manifest no longer lists, or whether omp 19.0.0 and 18.12.6 read and check settings the same way.
