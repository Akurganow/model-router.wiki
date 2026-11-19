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
