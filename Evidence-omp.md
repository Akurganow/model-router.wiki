Evidence for the facts about Oh My Pi that the repository states in [docs/clients.md](https://github.com/Akurganow/model-router/blob/main/docs/clients.md). A heading here matches a heading there.

## omp project skills and folders

Read at omp 19.0.0 on 2026-11-19.

- Project skills are read from `.agent/skills` and `.agents/skills` on the walk from the working directory up, and where the walk stops.
  Source: [`agents.ts` L130–L161](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/agents.ts#L130-L161)
- The same walk reads `.claude/skills`.
  Source: [`claude.ts` L197–L220](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/claude.ts#L197-L220)
- A skill name that two providers give: the order of the providers and what happens to the second copy.
  Source: [`skills.ts` L135–L214](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/extensibility/skills.ts#L135-L214), [`claude.ts` L44](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/claude.ts#L44), [`agents.ts` L29](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/discovery/agents.ts#L29)
- A skill file reached twice loads once.
  Source: [`skills.ts` L451–L471](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/coding-agent/src/extensibility/skills.ts#L451-L471)
- `PI_CONFIG_DIR` and `PI_CODING_AGENT_DIR`.
  Source: [`dirs.ts` L116–L118](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L116-L118), [L331–L334](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L331-L334), [L363–L367](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L363-L367), [L496–L501](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/packages/utils/src/dirs.ts#L496-L501)
- The order in which omp picks the first model, and `--model`.
  Documentation: [`models.md` L788–L789](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/docs/models.md#L788-L789), [L809–L817](https://github.com/can1357/oh-my-pi/blob/57771ae562b9345e0579bceb2d68d585e3e6927e/docs/models.md#L809-L817)

## Oh My Pi

Read at commit `96e4d8e`, the head of `main` on 2026-11-05, unless a section below names another commit.

Documentation is the Markdown under `docs/` in `can1357/oh-my-pi`, and source is the TypeScript under `packages/`. A link is a permalink at the commit its section names.

The sections omp tool_call cost and timeout and omp thinking levels, and the entries of omp gaps on unrouted spawns and on levels, were checked at tags `v18.12.6` (commit `45c35e4`) and `v18.18.9` (commit `50da2d3`) on 2026-11-11.

## omp manifest and settings

Read at commit `96e4d8e`, the head of `main` on 2026-11-05, and not at omp 18.12.6 or 18.18.9.

- Marketplace installs load the extension modules that `omp.extensions` declares.
  Documentation: [`marketplace.md` L18](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L18)
- An extension package declares `omp.extensions`, and the loader also accepts the legacy `pi` key.
  Documentation: [`authoring-extensions.md` L104–L137](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/skills/authoring-extensions.md#L104-L137)
- The loader reads the `omp` object or `pi` and copies the package `version` into it.
  Source: [`loader.ts` L194–L199](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/loader.ts#L194-L199)
- The manifest's optional `settings` map and its schema types.
  Source: [`types.ts` L25–L49](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L25-L49), [L55–L93](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L55-L93)
- Plugin settings are keyed by package name and then by setting key.
  Source: [`types.ts` L141–L146](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L141-L146)
- The lockfile's location and owner-only permissions.
  Documentation: [`marketplace.md` L228–L248](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L228-L248)
- `<project>/.omp/plugin-overrides.json` overrides a plugin's features and settings.
  Documentation: [`plugin-manager-installer-plumbing.md` L59](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/plugin-manager-installer-plumbing.md#L59)
  Source: [`types.ts` L153–L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/types.ts#L153-L164)
- Extension-package discovery also reads a package's sibling folders.
  Source: [`omp-plugins.ts` L1–L18](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/discovery/omp-plugins.ts#L1-L18)
- Extension modules load at session start, and `/reload-plugins` refreshes the rest.
  Documentation: [`marketplace.md` L80](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L80), [`extension-loading.md` L167–L176](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/extension-loading.md#L167-L176)

## omp catalogue

Read at commit `96e4d8e`, the head of `main` on 2026-11-05, and not at omp 18.12.6 or 18.18.9.

- omp reads `.omp-plugin/marketplace.json` first and falls back to `.claude-plugin/marketplace.json`.
  Documentation: [`marketplace.md` L16](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L16), [L100](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L100)
  Source: [`fetcher.ts` L224](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L224)
- Required catalogue and entry fields, and how omp treats an invalid entry.
  Documentation: [`marketplace.md` L129–L133](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L129-L133), [L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L164)
  Source: [`fetcher.ts` L123–L215](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L123-L215)
- Name rules for marketplaces, plugins and plugin ids.
  Documentation: [`marketplace.md` L252–L258](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L252-L258)
- A git or local marketplace source holds a catalogue at one of the two paths.
  Documentation: [`marketplace.md` L86–L96](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L86-L96)

## omp install and update

Documentation read at commit `96e4d8e`, the head of `main` on 2026-11-05. The running item names its omp version.

- The install and upgrade commands and the default scope.
  Documentation: [`marketplace.md` L20–L25](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L20-L25), [L63–L78](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L63-L78)
- Where the installed version comes from.
  Documentation: [`marketplace.md` L137](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L137)
- An upgrade of all plugins compares only catalogue entries that declare `version`.
  Documentation: [`marketplace.md` L223](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L223)
- `marketplace update` refreshes catalogues only, and `upgrade` keeps settings.
  Documentation: [`marketplace.md` L221–L224](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L221-L224)
- `marketplace.autoUpdate` values and the default.
  Documentation: [`marketplace.md` L225](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L225)
- The catalogue install of a checkout's path.
  Seen: omp 18.12.6, 2026-10-24

## omp install names

Read at omp 18.16.0 on 2026-11-05. The runs used a scratch config root and a local stand-in for the npm registry, and nothing was published. Source paths name the `@oh-my-pi/pi-coding-agent@18.16.0` npm package. No documentation page was read for these facts.

- omp passes an extension no plugin name.
  Seen: omp 18.16.0, 2026-11-05, an extension printed its API member names while `omp --mode rpc --no-ui` loaded it
- omp keys lockfile entries, the link and the project override by the installed `package.json` name.
  Seen: omp 18.16.0, 2026-11-05, an extension looked up its settings under each candidate name after `omp plugin install` and `omp plugin config set`
- A catalogue install stores settings under the package name.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin marketplace add`, `omp plugin install probe@probe-market`, `omp plugin config set`
- An npm install stores settings under the scoped name.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin install @probe-scratch/settings-probe`, `omp plugin config set`
- `omp plugin install` takes a registry name for npm.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin install` of a tarball path
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/cli/classify-install-target.ts` L92–L112
- `omp plugin upgrade` keeps stored settings on both routes.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin upgrade` on both routes
- A project override file overrides the npm plugin's stored setting only.
  Seen: omp 18.16.0, 2026-11-05, `omp plugin config get` and an extension's settings read after the file was written
- Two installed plugins each read their own setting.
  Seen: omp 18.16.0, 2026-11-05, one session that loaded both extensions
- omp rejects a catalogue plugin whose package name equals an installed one.
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/extensibility/plugins/marketplace/manager.ts` L1089–L1135 (not run)
- The settings read of an extension covers the user scope lockfile only.
  Source: `@oh-my-pi/pi-coding-agent@18.16.0`, `src/extensibility/plugins/loader.ts` L489–L491 (not run)
- The plugin installed from the checkout and from the unpacked tarball.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, an install of the plugin and one `get_available_commands` request to `omp --mode rpc --no-ui` with a local stand-in model provider

## omp per-call model

Read at omp 18.16.0, at commit `650f3a1`, tag `v18.16.0`, whose `packages/coding-agent` is `@oh-my-pi/pi-coding-agent@18.16.0`, unless an item names another release. Items that name 18.12.6 link commit `45c35e4`, and items that name 18.18.9 link commit `50da2d3`. The plugin skips every item that sets `model`, so the differences between 18.12.6, 18.16.0 and 18.18.9 do not change what it routes.

- A `task` item's `model` and the `task.perCallModel` setting.
  Documentation: [`task.md` L50](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/docs/tools/task.md#L50)
- The per-call model check runs before any spawn, except for `seance`.
  Source: [`task/index.ts` L330–L331](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L330-L331); [`structured-subagent.ts` L363–L373](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L363-L373)
- An item whose agent is `seance` skips that check.
  Source: [`task/index.ts` L360–L372](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L360-L372), [L374–L379](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/index.ts#L374-L379)
- An accepted per-call model replaces the agent's model and the task role.
  Documentation: [`task.md` L129](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/docs/tools/task.md#L129)
  Source: [`structured-subagent.ts` L595–L597](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L595-L597)
- `before_subagent_spawn` sends `patterns`, and a returned `model` replaces them.
  Source: [`structured-subagent.ts` L658–L674](https://github.com/can1357/oh-my-pi/blob/650f3a108229ee11bf68ba3377f4e8c3391cd424/packages/coding-agent/src/task/structured-subagent.ts#L658-L674)
- A role returned for an item that set its own model won over the item's model.
  Seen: omp 18.16.0, 2026-11-06, with `task.perCallModel` set to `on` and one `task` call of those two items, each `model` a `provider/model-id`
- `task.perCallModel` arrived in 18.14.2.
  Documentation: [`CHANGELOG.md` L566 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/CHANGELOG.md#L566), the 18.14.2 entry
- At 18.12.6 the docs mark the item `model` as seance only.
  Documentation: [`task.md` L47](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/tools/task.md#L47)
  Source: [`task/index.ts` L346](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L346), [L923](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L923), [`structured-subagent.ts` L434](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L434) (not run)
- From 18.18.4 the `task` tool advertises the item `model` only when allowed.
  Documentation: [`CHANGELOG.md` L143 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/CHANGELOG.md#L143), the 18.18.4 entry

## omp tool_call cost and timeout

Read at omp 18.12.6 (tag `v18.12.6`, commit `45c35e4`) and 18.18.9 (tag `v18.18.9`, commit `50da2d3`) on 2026-11-11. Each source item links both tags. The running items used omp from npm with a local stand-in model provider and called no paid model.

- The speculation host refuses early work while a lifecycle handler exists.
  Source: [`speculation/host.ts` L76–L83 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L76-L83), [L76–L83 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L76-L83)
- Early task launch asks that gate.
  Source: [`task/index.ts` L696 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L696), [L909–L910 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/index.ts#L909-L910); [`speculation/host.ts` L216–L234 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L216-L234), [L216–L235 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L216-L235)
- `task.speculativeLaunch` is on by default and needs no lifecycle handlers.
  Source: [`task/settings.ts` L268–L279 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L268-L279), [L311–L322 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L311-L322)
  Documentation: [`task.md` L137 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/tools/task.md#L137), [L164 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/docs/tools/task.md#L164)
- Early local reads ask the same gate, and `tools.speculativeExecution.enabled` is off by default.
  Source: [`speculation/host.ts` L142–L155 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/speculation/host.ts#L142-L155), [L142–L155 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/speculation/host.ts#L142-L155); [`tools/settings.ts` L875–L886 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/tools/settings.ts#L875-L886), [L921–L932 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/tools/settings.ts#L921-L932)
- The default tool approval mode is `yolo`.
  Source: [`tools/settings.ts` L314–L318 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/tools/settings.ts#L314-L318), [L315–L319 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/tools/settings.ts#L315-L319)
- `pi.on("tool_call", handler)` takes no tool filter.
  Source: [`extensibility/extensions/types.ts` L1714 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/types.ts#L1714), [L1951 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/types.ts#L1951); [`extensibility/extensions/runner.ts` L1380–L1388 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1380-L1388), [L1558–L1566 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L1558-L1566); [`extensibility/extensions/lifecycle-mirror.ts` L154–L163 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/lifecycle-mirror.ts#L154-L163), [L154–L163 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/lifecycle-mirror.ts#L154-L163)
- The veto first appears in 18.1.19, and `task.speculativeLaunch` in 18.4.3.
  Source: the `@oh-my-pi/pi-coding-agent` npm packages 18.1.18, 18.1.19, 18.4.2 and 18.4.3, searched for the veto reason and the setting name (not run)
- `extensionHandlers.toolCallTimeoutMs` and its default.
  Source: [`extensibility/settings.ts` L151–L162 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/settings.ts#L151-L162), [L158–L169 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/settings.ts#L158-L169)
- omp reads the setting on every tool call and replaces an invalid value with 30000.
  Source: [`extensibility/extensions/runner.ts` L1945–L1990 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1945-L1990), [L2324–L2369 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2324-L2369); [`extensibility/extensions/runner.ts` L133–L146 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L133-L146), [L149–L162 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L149-L162)
- A `tool_call` handler that passes the timeout blocks the call.
  Source: [`extensibility/extensions/runner.ts` L1973 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1973), [L2352 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2352)
- A `before_subagent_spawn` handler gets a fixed 30 s.
  Source: [`extensibility/extensions/runner.ts` L2309 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L2309), [L2690 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L2690); [`extensibility/extensions/runner.ts` L1609–L1681 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/runner.ts#L1609-L1681), [L1925–L1998 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/runner.ts#L1925-L1998)
- A probe extension read the timeout setting and hit it.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11, `omp -p` with a probe extension

## omp model roles

Read at omp 18.12.6 (tag `v18.12.6`, commit `45c35e4`) and 18.18.9 (tag `v18.18.9`, commit `50da2d3`). Each running item carries its date. The running items used omp from npm, a probe extension, a throwaway agent folder and a local stand-in model provider, and called no paid model.

- omp knows 16 roles, and only `smol`, `slow` and the kind roles have priority lists.
  Source: [`config/model-roles.ts` L56–L91 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-roles.ts#L56-L91), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-roles.ts#L56-L91); [`tui/src/overlays/model-browser.ts` L55–L103 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-browser.ts#L55-L103), [L61–L109 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-browser.ts#L61-L109)
- Model roles live under `modelRoles` in `config.yml`.
  Documentation: [`docs/models.md` L686, L699 and L749 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/docs/models.md#L686), [L807, L820 and L871 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/docs/models.md#L807)
- The Roles view of `/models` names `smol` Fast and `slow` Thinking.
  Source: [`config/model-roles.ts` L58–L59 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-roles.ts#L58-L59), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-roles.ts#L58-L59), [`overlays/model-hub.ts` L82 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-hub.ts#L82), [the same line at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-hub.ts#L82)
- `modelRoles` accepts any role name.
  Source: [`config/model-settings.ts` L109 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-settings.ts#L109), [the same line at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-settings.ts#L109)
- A custom role that `modelRoles` names resolves, and one it does not name gives `undefined`.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12
- `ctx.models.resolve` resolves against `modelRegistry.getAvailable()`.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-13
  Source: [`extensibility/extensions/model-api.ts` L19–L38 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/model-api.ts#L19-L38), [the same lines at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/model-api.ts#L19-L38), [`config/model-registry.ts` L3093 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-registry.ts#L3093), [L3475–L3509 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-registry.ts#L3475-L3509)
- A `smol` or `slow` role that `modelRoles` does not name resolves through `default`.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12
  Source: [`config/model-resolver.ts` L1102–L1104 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-resolver.ts#L1102-L1104), [L1168–L1170 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-resolver.ts#L1168-L1170)
- A child's retry fallback chain follows the spawn's own model role.
  Source: [`task/executor.ts` L285–L326](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L285-L326) and [L4414–L4423 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4414-L4423), [L319–L353](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L319-L353) and [L4733–L4741 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4733-L4741) (not run)

## omp thinking levels

Read at omp 18.12.6 (tag `v18.12.6`, commit `45c35e4`) and 18.18.9 (tag `v18.18.9`, commit `50da2d3`) on 2026-11-11. Each source item links both tags. The running items used omp from npm, a probe extension and a local stand-in model provider that logged each request's `model` and `reasoning_effort`, and called no paid model.

- A `model` that a spawn hook returns replaces the patterns and expands like a role.
  Source: [`task/structured-subagent.ts` L492–L521 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L492-L521), [`task/structured-subagent.ts` L686–L715 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L686-L715); [`config/model-resolver.ts` L1194–L1241 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/config/model-resolver.ts#L1194-L1241), [`config/model-resolver.ts` L1260–L1307 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/config/model-resolver.ts#L1260-L1307)
- How omp reads a level suffix after a pattern's last colon.
  Source: [`tui/src/thinking.ts` L59–L93 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/thinking.ts#L59-L93), [`tui/src/thinking.ts` L59–L93 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/thinking.ts#L59-L93); [`tui/src/overlays/model-selector.ts` L14–L52 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/tui/src/overlays/model-selector.ts#L14-L52), [`tui/src/overlays/model-selector.ts` L14–L52 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/tui/src/overlays/model-selector.ts#L14-L52)
- The ladder's four efforts are omp `Effort` values.
  Source: [`agent/src/thinking.ts` L8–L17 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/agent/src/thinking.ts#L8-L17), [`catalog/src/effort.ts` L1–L18 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/catalog/src/effort.ts#L1-L18)
- The executor's ranking of the sources of a level.
  Source: [`task/executor.ts` L4484–L4508 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4484-L4508), [L4815–L4848 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4815-L4848)
- omp passes the item's `effort` on only while `task.enableEffort` is on.
  Source: [`task/index.ts` L795–L804 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/index.ts#L795-L804), [`task/index.ts` L1024–L1033 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/index.ts#L1024-L1033); [`task/settings.ts` L281–L292 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L281-L292), [`task/settings.ts` L324–L335 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L324-L335)
- `task.maxEffort` values, default and reach.
  Source: [`task/settings.ts` L456–L469 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/settings.ts#L456-L469), [`task/settings.ts` L599–L612 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/settings.ts#L599-L612); [`task/executor.ts` L4490 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/executor.ts#L4490), [L4824–L4825 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/executor.ts#L4824-L4825)
- The bundled `task` agent runs at `auto`, and `sonic` at `medium`.
  Source: [`task/agents.ts` L53–L71 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/agents.ts#L53-L71), [`task/agents.ts` L53–L71 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/agents.ts#L53-L71)
- The spawn event's `patterns` are the expanded model patterns.
  Source: [`extensibility/extensions/types.ts` L1075–L1086 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/extensibility/extensions/types.ts#L1075-L1086), [`extensibility/extensions/types.ts` L1221–L1232 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/extensibility/extensions/types.ts#L1221-L1232); [`task/structured-subagent.ts` L519 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L519), [L713 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L713)
- At 18.18.9 a user agent whose model tag names a level ignores the item's `effort`.
  Source: [`task/structured-subagent.ts` L601–L605 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L601-L605), [L676](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L676)
- A probe hook's suffix set the child's level.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11
- The item's `effort` won over the hook, and the hook won over agent and role levels.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-11
- The built plugin set the child's model and level across 36 cases.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, 36 cases, every one alike at both versions
- A level on the `smol` role reached the `scout` agent's patterns, a level on `default` did not reach a `task` spawn.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12, under the `extended` scope where an agent is named
- At level 2 for `scout` with a level on `smol`, and with `task.enableEffort` off.
  Seen: omp 18.12.6 and 18.18.9, 2026-11-12

## omp gaps

Read at commit `96e4d8e`, the head of `main` on 2026-11-05, for the first two items. The last item was read at omp 18.12.6 (tag `v18.12.6`, commit `45c35e4`) and 18.18.9 (tag `v18.18.9`, commit `50da2d3`) on 2026-11-11, and not run. The settings-name facts of omp install names ran on omp 18.16.0.

- No documentation page describes the `omp.settings` block, and `marketplace.md` lists no `privacyPolicyUrl` entry field.
  Documentation: [`marketplace.md` L129–L164](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/docs/marketplace.md#L129-L164)
- The catalogue parser preserves extra entry fields.
  Source: [`fetcher.ts` L123–L215](https://github.com/can1357/oh-my-pi/blob/96e4d8eb5ba1212d2d6018f242de266284cffab9/packages/coding-agent/src/extensibility/plugins/marketplace/fetcher.ts#L123-L215)
- Some subagents start with no `before_subagent_spawn` event, and omp fires it for eval `agent()` and `workpool()` spawns.
  Source: [`task/structured-subagent.ts` L492–L521 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/structured-subagent.ts#L492-L521), [L686–L715 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/structured-subagent.ts#L686-L715) for `applySpawnHook`; [`eval/agent-bridge.ts` L196 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/eval/agent-bridge.ts#L196), [L204 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/eval/agent-bridge.ts#L204); [`eval/workpool-bridge.ts` L81 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/eval/workpool-bridge.ts#L81), [L80 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/eval/workpool-bridge.ts#L80); [`cleanse/agent.ts` L106–L177 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/cleanse/agent.ts#L106-L177), [L94–L168 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/cleanse/agent.ts#L94-L168); [`vibe/runtime.ts` L1391–L1392 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/vibe/runtime.ts#L1391-L1392), [L1394–L1395 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/vibe/runtime.ts#L1394-L1395); [`task/workpool.ts` L401 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/workpool.ts#L401), [L406 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/workpool.ts#L406); [`task/restore.ts` L89 at 18.12.6](https://github.com/can1357/oh-my-pi/blob/45c35e40c46166dc726ccc52f5d27f40f2449f99/packages/coding-agent/src/task/restore.ts#L89), [L90 at 18.18.9](https://github.com/can1357/oh-my-pi/blob/50da2d357039404a81d7c64622740ce13e4c54b4/packages/coding-agent/src/task/restore.ts#L90) (not run)
