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
