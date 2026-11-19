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
