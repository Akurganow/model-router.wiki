Requests sent straight to the scoring hosts, in no client. Newest first. [Home](Home) holds the entry template.

## 2026-11-19 · Both hosts accept the scoring request sent without the SDK

api.typesafe.ai and openrouter.ai/api · plugin 0.23.0 · hosts

**Question.** Do both scoring hosts answer the request that the plugin sends when it goes out as a plain HTTP request with four headers and no header of the TypeSafe SDK?

**Verdict.** Both hosts answer HTTP 200 with a tier score, a work score, a model name and integer token counts; both accept a task that quotes an image reference; both answer HTTP 401 to an invalid key.

**Command**

```sh
# gate.mjs is a one-off script that is not in the repository. For each host it sends
# three POST requests to <host>/v1/systemone with Node's built-in fetch and prints one
# line per request.
# Headers it sets: Authorization: Bearer <key>, Accept: application/json,
# Content-Type: application/json,
# User-Agent: model-router/0.23.0 (+https://github.com/Akurganow/model-router).
# The fetch adds accept-encoding, accept-language, connection, content-length, host
# and sec-fetch-mode.
# G1: the body that route sends for the role "coder", the description "Fix it", the
#     task "Fix the bug." and the model jev-latest, as one string with the keys state,
#     model and questions in that order.
# G2: the G1 body with the task
#     "Fix the bug shown in <image:0123456789abcdef0123456789abcdef>."
# G3: the G1 body with an invalid key.
node gate.mjs
```

**Observed**

```text
typesafe G1 200 pass shape=holds model=jev-1.14.0 input_tokens=623 output_tokens=30
typesafe G2 200 seen shape=holds model=jev-1.14.0 input_tokens=650 output_tokens=30
typesafe G3 401 pass
  {"detail":{"error_type":"authentication_error","message":"Cannot authenticate with the server. Please check your API key and try again."}}
openrouter G1 200 pass shape=holds model=typesafe/jev-1.14-20261014 input_tokens=623 output_tokens=30
openrouter G2 200 seen shape=holds model=typesafe/jev-1.14-20261014 input_tokens=650 output_tokens=30
openrouter G3 401 pass
  {"error":{"message":"Missing Authentication header","code":401}}
gate: pass
```
