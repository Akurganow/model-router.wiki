Evidence for the facts about Claude Code that the repository states in [docs/clients.md](https://github.com/Akurganow/model-router/blob/main/docs/clients.md). A heading here matches a heading there.

## Claude Code project skills and configuration

Read in the documentation on 2026-11-19.

- Project skills load from `.claude/skills/` in the start folder and in each parent up to the repository root.
  Documentation: [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- `CLAUDE_CONFIG_DIR` replaces the configuration folder.
  Documentation: [Environment variables](https://code.claude.com/docs/en/env-vars)
- `--debug-file <path>` writes the debug log to that path, and where the log is without it.
  Documentation: [CLI reference, CLI flags](https://code.claude.com/docs/en/cli-reference), [Environment variables](https://code.claude.com/docs/en/env-vars)

## Claude Code

Read in the documentation on 2026-11-05, except the pages of Subagent events, read on 2026-11-11.

## Manifest

Read in the documentation on 2026-11-05.

- The manifest file and the plugin root layout.
  Documentation: [Plugin manifest reference, Manifest file](https://code.claude.com/docs/en/plugins/manifest-reference#manifest-file)
- An unrecognized top-level field is stripped and the plugin loads.
  Documentation: [Plugin manifest reference, Unrecognized fields](https://code.claude.com/docs/en/plugins/manifest-reference#unrecognized-fields)
- An unknown key inside a `userConfig` option is an error.
  Documentation: [Plugin manifest reference, Unrecognized fields](https://code.claude.com/docs/en/plugins/manifest-reference#unrecognized-fields)
- The required and accepted fields of a `userConfig` option.
  Documentation: [Plugin manifest reference, User configuration](https://code.claude.com/docs/en/plugins/manifest-reference#user-configuration)
- `options` limits a string option, and the release that needs it.
  Documentation: [Plugin manifest reference, Limit a field to fixed options](https://code.claude.com/docs/en/plugins/manifest-reference#limit-a-field-to-fixed-options)
- Where option values are saved.
  Documentation: [Plugin manifest reference, Where values are stored](https://code.claude.com/docs/en/plugins/manifest-reference#where-values-are-stored)
- `/config` shows a row for each option, except two kinds.
  Documentation: [Plugin manifest reference, User configuration](https://code.claude.com/docs/en/plugins/manifest-reference#user-configuration)
- `commands` takes an object map.
  Documentation: [Plugin manifest reference, commands](https://code.claude.com/docs/en/plugins/manifest-reference#commands)
- `skills` takes a path or an array of paths.
  Documentation: [Plugin manifest reference, Path rules](https://code.claude.com/docs/en/plugins/manifest-reference#path-rules)
- Every component path starts with `./` and resolves inside the plugin root.
  Documentation: [Plugin manifest reference, Path rules](https://code.claude.com/docs/en/plugins/manifest-reference#path-rules)
- The directory reads the listing fields from `plugin.json` only.
  Documentation: [Plugin manifest reference, Directory listing fields](https://code.claude.com/docs/en/plugins/manifest-reference#directory-listing-fields)

## Catalogue

Read in the documentation on 2026-11-05.

- The catalogue file and how relative sources resolve.
  Documentation: [Marketplace reference, Marketplace file](https://code.claude.com/docs/en/plugins/marketplace-reference#marketplace-file)
- The required catalogue fields and the missing-`description` warning.
  Documentation: [Marketplace reference, Top-level fields](https://code.claude.com/docs/en/plugins/marketplace-reference#top-level-fields), [Validation messages](https://code.claude.com/docs/en/plugins/marketplace-reference#validation-messages)
- Each entry requires `name` and `source`.
  Documentation: [Marketplace reference, Plugin entries](https://code.claude.com/docs/en/plugins/marketplace-reference#plugin-entries)
- A relative `source` starts with `./`, and the failures of other forms.
  Documentation: [Marketplace reference, Relative path plugin source](https://code.claude.com/docs/en/plugins/marketplace-reference#relative-path-plugin-source), [Validation messages](https://code.claude.com/docs/en/plugins/marketplace-reference#validation-messages)
- An unknown top-level or entry key is ignored and validation warns.
  Documentation: [Marketplace reference, Marketplace file](https://code.claude.com/docs/en/plugins/marketplace-reference#marketplace-file)
- The characters of marketplace and plugin names.
  Documentation: [Marketplace reference, Top-level fields](https://code.claude.com/docs/en/plugins/marketplace-reference#top-level-fields)
- `plugin.json` wins over the entry for `version`.
  Documentation: [Marketplace reference, Plugin entries](https://code.claude.com/docs/en/plugins/marketplace-reference#plugin-entries), [Host and maintain a marketplace, Release a new version](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version)

## Install and update

Read in the documentation on 2026-11-05.

- `claude plugin marketplace add` and `claude plugin install`.
  Documentation: [Plugin commands reference, plugin marketplace add](https://code.claude.com/docs/en/plugins/cli-reference#plugin-marketplace-add), [Install and manage plugins, Add a marketplace](https://code.claude.com/docs/en/plugins/install#add-a-marketplace)
- `claude plugin install <plugin> --marketplace <source>`, and the releases that need each form.
  Documentation: [Install and manage plugins, Add a marketplace and install in one command](https://code.claude.com/docs/en/plugins/install#add-a-marketplace-and-install-in-one-command)
- `claude plugin install --config <key>=<value>`.
  Documentation: [Plugin commands reference, plugin install](https://code.claude.com/docs/en/plugins/cli-reference#plugin-install)
- `claude plugin configure --values-stdin`, and the release that needs it.
  Documentation: [Plugin commands reference, plugin configure](https://code.claude.com/docs/en/plugins/cli-reference#plugin-configure)
- How the plugin version is computed and when a new copy reaches users.
  Documentation: [Plugin loading reference, How Claude Code computes the version](https://code.claude.com/docs/en/plugins/loading#how-claude-code-computes-the-version), [Host and maintain a marketplace, Release a new version](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version)
- The cache path and the in-place load of a local marketplace.
  Documentation: [Plugin loading reference, In-place and copied plugins](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins)
- Auto-update is off for a third-party marketplace.
  Documentation: [Install and manage plugins, Keep plugins updated](https://code.claude.com/docs/en/plugins/install#keep-plugins-updated), [Host and maintain a marketplace, Turn on auto-update](https://code.claude.com/docs/en/plugins/host-marketplace#turn-on-auto-update)
- The messages that adding a local marketplace and installing the plugin printed.
  Seen: Claude Code 2.1.308, 2026-10-24, `claude plugin marketplace add <checkout>`, then `claude plugin install model-router@model-router`

## Hooks module

Read in the documentation on 2026-11-05.

- A mod is a plugin whose `hooks/hooks.json` has a `modules` key.
  Documentation: [Mods reference, Files](https://code.claude.com/docs/en/plugins/mods/reference#files)
- The hooks module exports `register(on, options)`.
  Documentation: [Mods reference, Files](https://code.claude.com/docs/en/plugins/mods/reference#files)
- `.js` and `.ts` load directly, and the one bare import allowed.
  Documentation: [Create a mod](https://code.claude.com/docs/en/plugins/mods/create), [Check what Claude Code reads from your mod](https://code.claude.com/docs/en/plugins/mods/create#check-what-claude-code-reads-from-your-mod)
- A failing hooks module is skipped and the session continues.
  Documentation: [Troubleshoot a mod](https://code.claude.com/docs/en/plugins/mods/troubleshoot)
- A marketplace mod loads at the next start or at `/reload-plugins`.
  Documentation: [Mods overview, Install or update a mod](https://code.claude.com/docs/en/plugins/mods/overview#install-or-update-a-mod)
- An installed plugin is cached by version.
  Documentation: [Create a mod, Share your mod](https://code.claude.com/docs/en/plugins/mods/create#share-your-mod)

## Subagent events

Read at Claude Code 2.1.308 and 2.1.318. The documentation pages were read on 2026-11-11.

- `agent.spawn` fires for a start and for a resume.
  Documentation: [Mods reference, Subagents](https://code.claude.com/docs/en/plugins/mods/reference#subagents)
- `SendMessage` resumes a completed subagent, and what stays in effect.
  Documentation: [Create custom subagents, Resume subagents](https://code.claude.com/docs/en/sub-agents#resume-subagents), [Choose an effort level](https://code.claude.com/docs/en/sub-agents#choose-an-effort-level)
- A model set at `agent.spawn` stays on the resumed run.
  Seen: Claude Code 2.1.318, 2026-11-11, `claude -p --model sonnet --output-format stream-json --verbose` with the plugin loaded by `--plugin-dir`, one `general-purpose` Agent call, then one `SendMessage` to its agent id
- `turn.complete` carries the `agentId`, and no event marks a subagent as gone.
  Documentation: the declarations Claude Code 2.1.308 writes beside a loaded mod, `TurnCompleteFields.agentId` and `AgentStatus`
- `turn.step` carries the `agentId`, and a hook may rewrite its `effort`.
  Documentation: [React to events, Follow a turn](https://code.claude.com/docs/en/plugins/mods/events#follow-a-turn); the declarations Claude Code 2.1.308 writes beside a loaded mod, `TurnStepInput.effort`
- The other fields of `agent.spawn` and `agent.offer`.
  Documentation: [`claude-code.d.ts` L203](https://github.com/anthropics/claude-code/blob/e379c8eca0af5b02a49bf8e784aeefdd1308de6f/mods/types/claude-code.d.ts#L203) and [L259–L309](https://github.com/anthropics/claude-code/blob/e379c8eca0af5b02a49bf8e784aeefdd1308de6f/mods/types/claude-code.d.ts#L259-L309), written by Claude Code 2.1.277; the declarations Claude Code 2.1.308 writes hold the same fields

## Validate and test

Read in the documentation on 2026-11-05.

- `claude plugin validate <path>` takes a manifest file or a directory, and the release for both files.
  Documentation: [Plugin commands reference, Validate a directory](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory)
- `--strict` treats warnings as errors.
  Documentation: [Plugin commands reference, plugin validate](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate)
- A validation run does not check a `SKILL.md` at the plugin root.
  Documentation: [Plugin commands reference, Validate a directory](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory)
- For a mod, validation prints `hooks:` and `calls:` lines.
  Documentation: [Create a mod, Check what Claude Code reads from your mod](https://code.claude.com/docs/en/plugins/mods/create#check-what-claude-code-reads-from-your-mod)
- The plugin passed `claude plugin validate --strict` on Ubuntu and macOS.
  Seen: Claude Code 2.1.308, 2026-11-04, `claude plugin validate --strict plugins/model-router`
- `claude plugin test` runs the `.test.ts` and `.test.tsx` files.
  Documentation: [Plugin commands reference, plugin test](https://code.claude.com/docs/en/plugins/cli-reference#plugin-test)
- The plugin's test files ran with no session and passed on Ubuntu.
  Seen: Claude Code 2.1.308, 2026-11-04, `claude plugin test plugins/model-router`

## Package files

Read in the documentation on 2026-11-05.

- The dependency install in the cache needs a `package.json` and a lockfile.
  Documentation: [Plugin loading reference, Node.js package dependencies](https://code.claude.com/docs/en/plugins/loading#node-js-package-dependencies)
- The dependency install runs no lifecycle scripts, times out after 60 seconds and cannot be turned off.
  Documentation: [Plugin loading reference, Limits on the dependency install](https://code.claude.com/docs/en/plugins/loading#limits-on-the-dependency-install)
- A relative `source` resolves to `<marketplace root>/plugins/formatter`.
  Documentation: [Marketplace reference, Relative path plugin source](https://code.claude.com/docs/en/plugins/marketplace-reference#relative-path-plugin-source)

## Claude Code gaps

Read in the documentation on 2026-11-05.

- No rule for the declaration form of `register`, free `setTimeout` globals or a size limit on the module.
  Documentation: [Mods reference](https://code.claude.com/docs/en/plugins/mods/reference)
