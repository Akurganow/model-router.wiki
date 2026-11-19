Requests sent straight to the scoring hosts, in no client. Newest first. [Home](Home) holds the entry template.

## 2026-11-19 · Both hosts still answer after the change for an unreadable reply body

api.typesafe.ai and openrouter.ai/api · branch `claude/own-transport-d96ec0` at `ebce696` · hosts

**Question.** After the change that keeps an error status whose body cannot be read, does `route` still get a decision from each scoring host?

**Verdict.** Each host answers one request with the four headers, and `route` returns a decision with both levels, a model name and integer token counts, as in the entry below.

**Command**

```sh
# The script of the entry below, run on the newer commit of the branch.
node g4.mjs <checkout of the branch>
```

**Observed**

```text
typesafe request https://api.typesafe.ai/v1/systemone headers=Accept,Authorization,Content-Type,User-Agent user-agent=model-router/dev (+https://github.com/Akurganow/model-router)
typesafe G4 pass tier=2 work=1 model=jev-1.14.0 input_tokens=623 output_tokens=30 requests=1
openrouter request https://openrouter.ai/api/v1/systemone headers=Accept,Authorization,Content-Type,User-Agent user-agent=model-router/dev (+https://github.com/Akurganow/model-router)
openrouter G4 pass tier=2 work=1 model=typesafe/jev-1.14-20261014 input_tokens=623 output_tokens=30 requests=1
g4: pass
```

## 2026-11-19 · The plugin's own transport gets a decision from both hosts

api.typesafe.ai and openrouter.ai/api · branch `claude/own-transport-d96ec0` at `f631cf1` · hosts

**Question.** Does `route`, sending through the plugin's own transport with no TypeSafe SDK, get a decision from each scoring host?

**Verdict.** Each host answers one request that carries the four headers the plugin sets, and `route` returns a decision with both levels, a model name and integer token counts.

**Command**

```sh
# g4.mjs is a one-off script that is not in the repository. For each provider alone it calls
# route from src/core/compose.ts of the branch, run from source under Node, with the parts
# tier and work, the role "coder", the description "Fix it", the task "Fix the bug.", the
# attempts of plan for that provider, Node's built-in fetch and a signal that aborts at the
# routing limit. It prints the URL and the names of the headers that route handed to the fetch.
node g4.mjs <checkout of the branch>
```

**Observed**

```text
typesafe request https://api.typesafe.ai/v1/systemone headers=Accept,Authorization,Content-Type,User-Agent user-agent=model-router/dev (+https://github.com/Akurganow/model-router)
typesafe G4 pass tier=2 work=1 model=jev-1.14.0 input_tokens=623 output_tokens=30 requests=1
openrouter request https://openrouter.ai/api/v1/systemone headers=Accept,Authorization,Content-Type,User-Agent user-agent=model-router/dev (+https://github.com/Akurganow/model-router)
openrouter G4 pass tier=2 work=1 model=typesafe/jev-1.14-20261014 input_tokens=623 output_tokens=30 requests=1
g4: pass
```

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
