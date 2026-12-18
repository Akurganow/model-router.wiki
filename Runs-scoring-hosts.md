Requests sent straight to the scoring hosts, in no harness. Newest first. [Home](Home) holds the entry template.

## 2026-11-26 · Whether a text on how to write a brief changes the picks on 48 invented situations

api.typesafe.ai · branch `claude/brief-text-9d30c8` at `e681304` · hosts

**Question.** When the agent that writes a subagent brief also reads a short text on how to write it, does the scoring model pick the labelled tier more often, and which of three wordings does best?

**Verdict.** Wordings A and B do not raise agreement: tier agrees in 37 and 36 of 48 situations, against 38 to 40 with no text. Wording C picks the small model for 11 and 10 of the 14 lookup jobs, against 5 to 7 with no text, and leaves the open jobs as they were: 17 of 18 picked large in each of its two sets. Tier agrees with the labels in 42 of 48 situations in both sets of wording C.

**Command**

```sh
# Run seven times from the root of a checkout at the commit: once for each cases file,
# and twice for baseline.cases.jsonl. The key came on stdin. With no model named the
# script asks for jev-latest.
node scripts/calibrate.ts typesafe --cases <set>.cases.jsonl --record <set>.record.jsonl
```

**Observed**

```text
# Each run printed one line for each miss, then the three lines below. The miss lines are
# left out; the counts under "correct / under / over" come from them. The 85% bar is the
# script's own bar for calibration.jsonl and was not a bar of this measurement.
baseline                    jev-latest answered as jev-1.14.0
                            tier agreement 83% (40/48), bar 85%
                            work agreement 56% (27/48), bar 85%
baseline, scored again      jev-latest answered as jev-1.14.0
                            tier agreement 81% (39/48), bar 85%
                            work agreement 56% (27/48), bar 85%
baseline, other writers     jev-latest answered as jev-1.14.0
                            tier agreement 79% (38/48), bar 85%
                            work agreement 58% (28/48), bar 85%
wording A                   jev-latest answered as jev-1.14.0
                            tier agreement 77% (37/48), bar 85%
                            work agreement 60% (29/48), bar 85%
wording B                   jev-latest answered as jev-1.14.0
                            tier agreement 75% (36/48), bar 85%
                            work agreement 58% (28/48), bar 85%
wording C                   jev-latest answered as jev-1.14.0
                            tier agreement 88% (42/48), bar 85%
                            work agreement 65% (31/48), bar 85%
wording C, other writers    jev-latest answered as jev-1.14.0
                            tier agreement 88% (42/48), bar 85%
                            work agreement 65% (31/48), bar 85%
```

Picks against the labels. "Under" is a pick below the label, "over" a pick above it.

| Set | Tier: correct / under / over | Work: correct / under / over | Lookup jobs picked small, of 14 | Open jobs picked large, of 18 |
| --- | --- | --- | --- | --- |
| baseline | 40 / 1 / 7 | 27 / 1 / 20 | 7 | 17 |
| baseline, scored again | 39 / 1 / 8 | 27 / 1 / 20 | 6 | 17 |
| baseline, other writers | 38 / 1 / 9 | 28 / 1 / 19 | 5 | 17 |
| wording A | 37 / 1 / 10 | 29 / 0 / 19 | 5 | 17 |
| wording B | 36 / 2 / 10 | 28 / 1 / 19 | 4 | 16 |
| wording C | 42 / 2 / 4 | 31 / 0 / 17 | 11 | 17 |
| wording C, other writers | 42 / 2 / 4 | 31 / 0 / 17 | 10 | 17 |

**How the sets were made**

- The situations are invented. Each is a prose excerpt of a coding session that ends with the job the main agent hands to a subagent next. 48 seeds were written by hand, two subagents turned them into prose, and all 48 were read before use.
- The labels were set before any brief was written: 14 lookup, 16 bounded and 18 open jobs for tier. A second labeller, who did not see the first labels, differed on the tier of 4 situations (`s18`, `s23`, `s25`, `s36`) and on the work of 10. `labels.jsonl` marks them in `contested`.
- The briefs were written by subagents of type `Plan` in Claude Code, all on `claude-sonnet-5-5`. Each set had two writers with 24 situations each, and a writer saw one set only. A writer got the 24 excerpts, the description of a delegation tool with a `description` and a `prompt` argument, and the baseline guidance below. The writers of a wording got that wording after the baseline guidance.
- The writers were subagents of a coding session and read whatever instructions such a session gives its subagents, the same in every set.
- "Scored again" sent the briefs of the baseline a second time. "Other writers" is a second pair of writers with the same guidance.
- Wording C was written after the first five runs, from their result. The condition for its second set was fixed before that set was scored: at least 9 of the 14 lookup jobs picked small and at most 1 of the 18 open jobs picked below large. The set gave 10 and 1.

**The texts**

Baseline guidance, in every set:

```text
Give the subagent a self-contained brief. State the goal and what you have already ruled out. Point at the files and the background it needs. Keep the scope explicit and narrow, and say what result or verification you expect back.
```

Wording A:

```text
When model-router routes a subagent, it picks the model from this brief. State what is already decided and what you leave open for the subagent. Name the files and the check that proves the work done. Give the size: steps, files and edge cases.
```

Wording B:

```text
When model-router routes a subagent, it picks the model from this brief. When you know the files and how to check the result, name them. When you do not, say that finding them is part of the job. Say how large the job is.
```

Wording C:

```text
When model-router routes a subagent, it picks the model from this brief. Say what is already decided. If nothing is left to decide, say that nothing is; otherwise name what you leave to the subagent.
```

**What differs between the sets**

- Scoring the same briefs again moved one tier pick. A second pair of writers on the same guidance moved two.
- In every set without wording C, seven lookup jobs were picked middle: `s01`, `s04`, `s05`, `s08`, `s12`, `s20`, `s25`.
- Picks below the label with wording C: `s23`, a bounded job with a contested label, picked small in both sets; `s43`, an open job, picked middle in the first set, as in every set without wording C; `s36`, an open job with a contested label, picked middle in the second set.
- The writers of wording C wrote that nothing is left to decide in 16 and 18 of their 48 briefs. The second set did so for three bounded jobs with uncontested labels (`s14`, `s17`, `s30`), and the scoring model still picked middle for all three.

**Limits**

- One scoring model. The OpenAI, Google and Perplexity scoring models were not measured.
- One brief for each situation in each set.
- Invented situations, and labels by two readers.
- The `solutionSpace` field that the omp plugin sends to the scoring model was not measured.

**Files**

- [situations.jsonl](brief-text-2026-11-26/situations.jsonl) and [labels.jsonl](brief-text-2026-11-26/labels.jsonl)
- The briefs as cases files: [baseline](brief-text-2026-11-26/baseline.cases.jsonl), [baseline, other writers](brief-text-2026-11-26/baseline-other-writers.cases.jsonl), [wording A](brief-text-2026-11-26/wording-a.cases.jsonl), [wording B](brief-text-2026-11-26/wording-b.cases.jsonl), [wording C](brief-text-2026-11-26/wording-c.cases.jsonl), [wording C, other writers](brief-text-2026-11-26/wording-c-other-writers.cases.jsonl)

## 2026-11-25 · Whether OpenRouter answers a model name it does not serve with HTTP 400, on both routes

openrouter.ai/api · main 809d3f9 · hosts

**Question.** Does OpenRouter answer HTTP 400 to a model name it does not serve, on the decisions route and on the System One route, and which spelling of the Jev name does the System One route serve?

**Verdict.** Both routes answer HTTP 400 and name the model that does not exist. The System One route serves `typesafe/jev-1.14` and answers with the dated model `typesafe/jev-1.14-20261014`. It does not serve `jev-1.14.0`.

**Command**

```sh
# One request for each line under Observed. body.json held the plugin's own body for the
# route and the model: the System One format for v1/systemone, the OpenRouter Decisions
# format for alpha/decisions.
curl -sS -o reply.json -w '%{http_code}' \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data @body.json https://openrouter.ai/api/<route>
```

**Observed**

```text
# curl printed the status. The fields after it were read from reply.json, which was not kept.
/api/alpha/decisions  openai/no-such-model-xyz  400  error.code 400  error.message "Model openai/no-such-model-xyz does not exist"
/api/v1/systemone     no-such-model-xyz         400  error.code 400  error.message "Model typesafe/no-such-model-xyz does not exist"
/api/v1/systemone     jev-1.14.0                400  error.code 400  error.message "Model typesafe/jev-1.14.0 does not exist"
/api/v1/systemone     typesafe/jev-1.14         200  model "typesafe/jev-1.14-20261014"
```

## 2026-11-22 · Whether the reworded tier texts keep the calibration bar on the 198 cases

api.typesafe.ai · branch `fix/tier-levels-by-difficulty` at `31eb978` · hosts

**Question.** With the texts of tiers 1 and 2 reworded and the factors unchanged, does `scripts/calibrate.ts` pass its 85% bar on the 198 cases of `calibration.jsonl`?

**Verdict.** It passes in each of three runs, and tier passes with no margin: 169, 172 and 169 of the 198 cases agree, and the bar is 169. Work agrees in 173, 172 and 175 cases.

**Command**

```sh
# Run three times from the root of a checkout at the commit. The key came on stdin.
node scripts/calibrate.ts typesafe jev-1.14.0 --record <file>
```

**Observed**

```text
# Each run printed one line for each miss, then the three lines below. The miss lines are
# left out. Tier misses as label>pick: run 1 had 10 of 0>1, 8 of 1>2 and 11 of 2>1; run 2
# had 10, 8 and 8; run 3 had 11, 8 and 10. Each run ended with exit code 0.
jev-1.14.0 answered as jev-1.14.0
tier agreement 85% (169/198), bar 85%
work agreement 87% (173/198), bar 85%

jev-1.14.0 answered as jev-1.14.0
tier agreement 87% (172/198), bar 85%
work agreement 87% (172/198), bar 85%

jev-1.14.0 answered as jev-1.14.0
tier agreement 85% (169/198), bar 85%
work agreement 88% (175/198), bar 85%
```

## 2026-11-22 · Whether a rewording of the tier texts sends fewer briefs across the border between the middle and the large model

api.typesafe.ai · plugin 0.25.0 · hosts

**Question.** With the factors as shipped, do reworded texts for tiers 1 and 2 send fewer large tasks to the middle model and fewer middle tasks to the large one than the shipped texts, on the calibration cases and on briefs written afterwards?

**Verdict.** Yes on both sets. On the 172 calibration cases the reworded texts leave 9 large tasks at the middle model and 7 middle tasks at the large one, against 14 and 13. On 56 briefs written and labelled with no sight of either text they leave 10 and 1, against 20 and 4. The same texts with factors fitted for them sent 10 middle tasks up on those briefs, against 4, and were not taken.

**Command**

```sh
# A one-off kit that is not in the repository. It ran from source under Node inside a
# checkout of the release. For each brief it sent one request that held the brief once and
# several tier and work questions, each with its own level texts, and it recorded the
# probabilities of every level. Every brief was sent in three passes. A pick is fromMiddle
# from src/core/parts/part.ts on the mean probabilities of the three passes.
#
# Run 1: 774 requests. 238 briefs with six questions, after a pilot of 60 requests that
#   compared two questions in a request with six.
# Run 2: 768 requests. 256 briefs with seven questions: the shipped tier and work texts,
#   four candidate tier texts and one candidate work text. The briefs were the 172
#   calibration cases, 26 new cases, 20 pairs of one brief with and without one sentence,
#   and six trios of one task written at three levels.
# Run 3: 180 requests. 60 fresh briefs with two tier questions. 30 briefs were SWE-bench
#   Verified instances labelled by the dataset's difficulty field, and 30 were other work
#   labelled by a decision that three blind annotators checked. 26 of those 30 count.
#
# All 1,722 requests returned HTTP 200, and every answer names jev-1.14.0.
# In the rows below, p and P are the shipped texts, and c4 is the reworded texts of tiers 1
# and 2 together. "c4" in the rows of run 3 uses factors fitted for c4, and "c4 at shipped
# factors" uses the shipped ones. c1, c2 and c3 each change one sentence.
```

**Observed**

```text
# Run 2, shipped factors, counts of cases:
| Set | Wording | Large to middle | Middle to large | Small to middle | Middle to small | Two-level |
| all 172 | p | 14 | 13 | 9 | 0 | 0 |
| all 172 | c1 | 9 | 11 | 9 | 0 | 0 |
| all 172 | c2 | 10 | 9 | 10 | 0 | 0 |
| all 172 | c3 | 18 | 8 | 9 | 0 | 0 |
| all 172 | c4 | 9 | 7 | 10 | 0 | 0 |
# Run 3:
| Set | Labels | Reading | n | large to middle | middle to large | small to middle | other misses | two-level | cost 1:1 | 2:1 | 3:1 |
| A | dataset | P | 30 | 11 | 4 | 0 | 0 | 0 | 15 | 26 | 37 |
| A | dataset | c4 | 30 | 3 | 10 | 0 | 0 | 0 | 13 | 16 | 19 |
| A | dataset | c4 at shipped factors | 30 | 8 | 1 | 0 | 0 | 0 | 9 | 17 | 25 |
| B, counted | decided | P | 26 | 9 | 0 | 1 | 0 | 0 | 10 | 19 | 28 |
| B, counted | decided | c4 | 26 | 1 | 0 | 0 | 0 | 0 | 1 | 2 | 3 |
| B, counted | decided | c4 at shipped factors | 26 | 2 | 0 | 1 | 0 | 0 | 3 | 5 | 7 |
| A and B counted | frozen | P | 56 | 20 | 4 | 1 | 0 | 0 | 25 | 45 | 65 |
| A and B counted | frozen | c4 | 56 | 4 | 10 | 0 | 0 | 0 | 14 | 18 | 22 |
| A and B counted | frozen | c4 at shipped factors | 56 | 10 | 1 | 1 | 0 | 0 | 12 | 22 | 32 |
```

## 2026-11-21 · Whether the shipped code reads the answers of the OpenAI and Google models on all four paths

api.openai.com, generativelanguage.googleapis.com and openrouter.ai/api/alpha · branch `integration/decision-providers` at `bb0aee2` · hosts

**Question.** Does the plugin's own code get a decision with both levels from the OpenAI model and the Google model, each asked directly and through OpenRouter?

**Verdict.** Each of the four rows answers HTTP 200 to one request, and `scoreWork` reads each reply into a decision with both levels. For the sample brief the OpenAI model gives tier 1 and work 0 on both paths, and the Google model gives tier 1 and work 1 on both paths. The four requests took 2402, 422, 493 and 861 ms.

**Command**

```sh
# probe5.ts is a one-off script that is not in the repository. It runs from source under
# Node inside a checkout of the branch. For each of four rows it calls plan from
# src/core/providers/provider.ts with the row's provider and gateway, sets the retries of
# each attempt to 0, and calls scoreWork from src/core/decision/decide.ts with the routing
# state of one sample brief. The rows are the providers openai and google, each with the
# gateways direct and openrouter.
# The fetch it hands to scoreWork sends each request with Node's built-in fetch and replaces
# the User-Agent with decisions-probe. A second request in one row, or a fifth in the run,
# stops the run.
# Brief: role "coder", description "Rename a function", task "Rename the function parseDate
# to parseIsoDate in src/dates.ts and update its three callers. Run npm test; every test
# must pass.".
# For each row it prints a status line, the reply, and the decision that scoreWork returned.
# The keys come from the env file named in the argument; no other key is read.
# The replies below are shown without the fields that identify the request and its price.
node probe5.ts --send --keys-file <env file>
```

**Observed**

```text
row=openai/direct requests=1 status=200 ms=2402
reply={"model":"gpt-6-luna","answers":[{"type":"score","name":"tier","score":0.75,"probabilities":[{"value":0,"label":"0","probability":0.29},{"value":1,"label":"1","probability":0.67},{"value":2,"label":"2","probability":0.04}],"confidence":0.51},{"type":"score","name":"work","score":0.29,"probabilities":[{"value":0,"label":"0","probability":0.73},{"value":1,"label":"1","probability":0.25},{"value":2,"label":"2","probability":0.02}],"confidence":0.56}],"usage":{"input_tokens":532,"input_tokens_details":{"cached_tokens":0,"cache_write_tokens":0},"output_tokens":0,"output_tokens_details":{"reasoning_tokens":0},"total_tokens":532}}
decision={"tier":1,"work":0,"probabilities":"0.67/0.73","suffix":" · openai gpt-6-luna · 532/0 tok"}
row=google/direct requests=1 status=200 ms=422
reply={"answers":{"work":{"confidence":0.6109451146737979,"score":0.969467275189827,"probabilities":{"0":0.20979380506818754,"2":0.1792610802580146,"1":0.6109451146737979},"legend":{"1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right.","0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check."},"type":"score"},"tier":{"confidence":0.47990369392565074,"score":0.6518125039786995,"probabilities":{"1":0.47990369392565074,"0":0.4341419010478249,"2":0.08595440502652438},"legend":{"1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"type":"score"}},"usage":{"total_tokens":457,"total_input_tokens":457,"input_tokens_by_modality":[{"modality":"text","tokens":457}],"total_output_tokens":0}}
decision={"tier":1,"work":1,"probabilities":"0.48/0.61","suffix":" · google · 457/0 tok"}
row=openai/openrouter requests=1 status=200 ms=493
reply={"model":"openai/gpt-6-luna-decisions-20261006","answers":{"tier":{"type":"score","score":0.88,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.19,"1":0.74,"2":0.07},"confidence":0.61},"work":{"type":"score","score":0.22,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.79,"1":0.2,"2":0.01},"confidence":0.67}},"usage":{"input_tokens":514,"output_tokens":0},"provider":"OpenAI"}
decision={"tier":1,"work":0,"probabilities":"0.74/0.79","suffix":" · openrouter openai/gpt-6-luna-decisions-20261006 · 514/0 tok"}
row=google/openrouter requests=1 status=200 ms=861
reply={"model":"google/gemini-decision-1-20261111","answers":{"tier":{"type":"score","score":0.6518125039786995,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.4341419010478249,"1":0.47990369392565074,"2":0.08595440502652438},"confidence":0.47990369392565074},"work":{"type":"score","score":0.969467275189827,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.20979380506818754,"1":0.6109451146737979,"2":0.1792610802580146},"confidence":0.6109451146737979}},"usage":{"input_tokens":457,"output_tokens":0},"provider":"Google AI Studio"}
decision={"tier":1,"work":1,"probabilities":"0.48/0.61","suffix":" · openrouter google/gemini-decision-1-20261111 · 457/0 tok"}
requests sent in all: 4
```

## 2026-11-21 · Whether the scoring hosts accept a task that quotes an image reference

api.openai.com, generativelanguage.googleapis.com and openrouter.ai/api/alpha · branch `main` at `a3a199f` · hosts

**Question.** Does each scoring host answer HTTP 200 to a task that quotes an image reference?

**Verdict.** All four rows answer HTTP 200 to a task that quotes an image reference, with an answer for both questions. The rows are OpenAI's and Google's own hosts, and the OpenRouter decisions route for the OpenAI model and the Google model.

**Command**

```sh
# probe-hosts.mjs is a one-off script that is not in the repository. For the image
# probe it sends four POST requests, one to each of four rows: the OpenAI and Google
# hosts directly, and the OpenRouter route for two models. Node's built-in fetch sends
# each request, and the script prints one status line and one reply for each.
# Headers it sets: Authorization: Bearer <key> on the OpenAI and OpenRouter requests,
# x-goog-api-key: <key> with no prefix on the Google request, and on every request
# Accept: application/json, Content-Type: application/json, User-Agent: decisions-probe.
# Body: model, input or state (the routing state as JSON text), and questions, one score
# question per part named tier and work, each with its instructions and three level
# descriptions.
# Brief: role "coder", description "Fix it", task "Fix the bug shown in <image:0123456789abcdef0123456789abcdef>.".
# The keys come from the env file named in the argument; no other key is read.
# The replies below are shown without the fields that identify the request and its price.
node probe-hosts.mjs <checkout> image --send --keys-file <env file>
```

**Observed**

```text
openai-direct/image/real status=200 ms=2565
{"model":"gpt-6-luna","answers":[{"type":"score","name":"tier","score":1.69,"probabilities":[{"value":0,"label":"0","probability":0.09},{"value":1,"label":"1","probability":0.13},{"value":2,"label":"2","probability":0.78}],"confidence":0.53},{"type":"score","name":"work","score":0.73,"probabilities":[{"value":0,"label":"0","probability":0.38},{"value":1,"label":"1","probability":0.51},{"value":2,"label":"2","probability":0.11}],"confidence":0.27}],"usage":{"input_tokens":522,"input_tokens_details":{"cached_tokens":0,"cache_write_tokens":0},"output_tokens":0,"output_tokens_details":{"reasoning_tokens":0},"total_tokens":522}}
google-direct/image/real status=200 ms=437
{"answers":{"work":{"confidence":0.6019133833106548,"score":1.2136645427811494,"probabilities":{"1":0.6019133833106548,"2":0.30587557973524737,"0":0.09221103695409799},"legend":{"2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check."},"type":"score"},"tier":{"confidence":0.7755249256899175,"score":1.7643271314501203,"probabilities":{"2":0.7755249256899175,"1":0.21327728007028535,"0":0.011197794239797162},"legend":{"2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause.","0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files."},"type":"score"}},"usage":{"total_tokens":458,"total_input_tokens":458,"input_tokens_by_modality":[{"modality":"text","tokens":458}],"total_output_tokens":0}}
openrouter-openai/image/real status=200 ms=340
{"model":"openai/gpt-6-luna-decisions-20261006","answers":{"tier":{"type":"score","score":1.76,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.07,"1":0.1,"2":0.83},"confidence":0.64},"work":{"type":"score","score":0.67,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.43,"1":0.47,"2":0.1},"confidence":0.2}},"usage":{"input_tokens":504,"output_tokens":0},"provider":"OpenAI"}
openrouter-google/image/real status=200 ms=334
{"model":"google/gemini-decision-1-20261111","answers":{"tier":{"type":"score","score":1.7643271314501203,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.011197794239797162,"1":0.21327728007028535,"2":0.7755249256899175},"confidence":0.7755249256899175},"work":{"type":"score","score":1.2136645427811494,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.09221103695409799,"1":0.6019133833106548,"2":0.30587557973524737},"confidence":0.6019133833106548}},"usage":{"input_tokens":458,"output_tokens":0},"provider":"Google AI Studio"}
```

## 2026-11-21 · Whether the OpenRouter decisions route takes a string state for both models

openrouter.ai/api/alpha · branch `main` at `a3a199f` · hosts

**Question.** Does the OpenRouter decisions route accept a string `state` for an OpenAI model and a Google model, and what does each reply name?

**Verdict.** The route answers HTTP 200 to a string `state` for both models. `answers` is a map by question key with `probabilities` keyed "0" to "2". The usage names are `input_tokens` and `output_tokens`. Each reply names its model with a date suffix: `openai/gpt-6-luna-decisions-20261006` and `google/gemini-decision-1-20261111`. The text `invalid` as the key gets HTTP 401.

**Command**

```sh
# probe-hosts.mjs is a one-off script that is not in the repository. For the openrouter
# probe it sends four POST requests to https://openrouter.ai/api/alpha/decisions with
# Node's built-in fetch: two for openai/gpt-6-luna-decisions and two for
# google/gemini-decision-1. For each model, one request has the real key and one has the
# text invalid as the key. It prints one status line and one reply for each request.
# Headers it sets: Authorization: Bearer <key>, Accept: application/json,
# Content-Type: application/json, User-Agent: decisions-probe.
# Body: state (the routing state as a JSON string), model and questions, an object keyed
# by the part names tier and work, each with its instructions and three criteria.
# Brief: role "coder", description "Fix it", task "Fix the bug.".
# The key comes from the env file named in the argument; no other key is read.
# The replies below are shown without the fields that identify the request and its price.
node probe-hosts.mjs <checkout> openrouter --send --keys-file <env file>
```

**Observed**

```text
openrouter-openai/plain/real status=200 ms=461
{"model":"openai/gpt-6-luna-decisions-20261006","answers":{"tier":{"type":"score","score":1.93,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.02,"1":0.03,"2":0.95},"confidence":0.9},"work":{"type":"score","score":0.49,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.54,"1":0.43,"2":0.03},"confidence":0.27}},"usage":{"input_tokens":488,"output_tokens":0},"provider":"OpenAI"}
openrouter-openai/plain/invalid status=401 ms=30
{"error":{"message":"Missing Authentication header","code":401}}
openrouter-google/plain/real status=200 ms=330
{"model":"google/gemini-decision-1-20261111","answers":{"tier":{"type":"score","score":1.8205809657551977,"legend":{"0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"probabilities":{"0":0.009911569739134969,"1":0.15959589476653246,"2":0.8304925354943326},"confidence":0.8304925354943326},"work":{"type":"score","score":1.2755738063965518,"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"probabilities":{"0":0.08359846020699421,"1":0.5572292731894598,"2":0.35917226660354606},"confidence":0.5572292731894598}},"usage":{"input_tokens":430,"output_tokens":0},"provider":"Google AI Studio"}
openrouter-google/plain/invalid status=401 ms=21
{"error":{"message":"Missing Authentication header","code":401}}
```

## 2026-11-21 · Whether the Google host takes the key header and the answer map

generativelanguage.googleapis.com · branch `main` at `a3a199f` · hosts

**Question.** Does `generativelanguage.googleapis.com` accept the key in `x-goog-api-key` and answer with a map of probabilities keyed "0" to "2", and what status does a bad key get?

**Verdict.** The host answers HTTP 200 to the key in `x-goog-api-key`. `answers` is a map by question key, and each score answer holds `probabilities` keyed "0" to "2" and a `legend`. The usage names are `total_input_tokens` and `total_output_tokens`, and the reply names no model. The one real-key request took 718 ms. The text `invalid` as the key gets HTTP 400 with the reason `API_KEY_INVALID`.

**Command**

```sh
# probe-hosts.mjs is a one-off script that is not in the repository. For the google
# probe it sends two POST requests to https://generativelanguage.googleapis.com/v1beta/decisions
# with Node's built-in fetch, and prints one status line and one reply for each request.
# Headers it sets: x-goog-api-key: <key> with no prefix, Accept: application/json,
# Content-Type: application/json, User-Agent: decisions-probe.
# Body: model, input (the routing state as JSON text) and questions, an object keyed by
# the part names tier and work, each with its instructions and three criteria.
# Brief: role "coder", description "Fix it", task "Fix the bug.". The second request
# sends the text invalid as the key.
# The key comes from the env file named in the argument; no other key is read.
node probe-hosts.mjs <checkout> google --send --keys-file <env file>
```

**Observed**

```text
google-direct/plain/real status=200 ms=718
{"answers":{"tier":{"confidence":0.8304925354943326,"score":1.8205809657551977,"probabilities":{"2":0.8304925354943326,"1":0.15959589476653246,"0":0.009911569739134969},"legend":{"1":"Bounded judgment: the brief fixes the goal and a way to check the result. Check work against stated requirements, fix named defects, implement from a given plan or spec, or answer a question from a few named files.","0":"Lookup or transcription: the brief names the exact files to read or string to find, or holds the exact code, config or prose to write. It gives the commands to run and the check that proves the work done. No choice is left.","2":"Open judgment: the brief leaves the approach open. Decide a design, create content with no plan or spec to follow, review a multi-file change for risks no checklist names, or debug with an unclear cause."},"type":"score"},"work":{"confidence":0.5572292731894598,"score":1.2755738063965518,"probabilities":{"2":0.35917226660354606,"0":0.08359846020699421,"1":0.5572292731894598},"legend":{"0":"A short task: one or two mechanical steps in one place, nothing to diagnose, and the given command is the whole check.","1":"An ordinary task: reading or diagnosing code, a few steps or files, and a result to verify.","2":"A long or delicate task: many steps or files, hidden edge cases, or a wrong result that would look right."},"type":"score"}},"usage":{"total_tokens":430,"total_input_tokens":430,"input_tokens_by_modality":[{"modality":"text","tokens":430}],"total_output_tokens":0}}
google-direct/plain/invalid status=400 ms=55
{
  "error": {
    "code": 400,
    "message": "API key not valid. Please pass a valid API key.",
    "status": "INVALID_ARGUMENT",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "API_KEY_INVALID",
        "domain": "googleapis.com",
        "metadata": {
          "service": "generativelanguage.googleapis.com"
        }
      },
      {
        "@type": "type.googleapis.com/google.rpc.LocalizedMessage",
        "locale": "en-US",
        "message": "API key not valid. Please pass a valid API key."
      }
    ]
  }
}
```

## 2026-11-21 · Whether the OpenAI host takes the score labels and what a bad key gets

api.openai.com · branch `main` at `a3a199f` · hosts

**Question.** Does `api.openai.com` accept score levels labelled "0", "1" and "2" with integer values 0 to 2, and what status does a bad key get?

**Verdict.** The host answers HTTP 200 and accepts the labels. Each answer carries the question's name and three probabilities with the integer values 0, 1 and 2. The reply names `gpt-6-luna` and counts 506 input tokens and 0 output tokens. The one real-key request took 2445 ms. The text `invalid` as the key gets HTTP 401 with a plain-text body, not the JSON error object.

**Command**

```sh
# probe-hosts.mjs is a one-off script that is not in the repository. For the openai
# probe it sends two POST requests to https://api.openai.com/v1/decisions with Node's
# built-in fetch, and prints one status line and one reply for each request.
# Headers it sets: Authorization: Bearer <key>, Accept: application/json,
# Content-Type: application/json, User-Agent: decisions-probe.
# Body: model, input (the routing state as JSON text) and questions. Two score questions,
# named tier and work, each with levels labelled "0", "1" and "2".
# Brief: role "coder", description "Fix it", task "Fix the bug.". The second request
# sends the text invalid as the key.
# The key comes from the env file named in the argument; no other key is read.
node probe-hosts.mjs <checkout> openai --send --keys-file <env file>
```

**Observed**

```text
openai-direct/plain/real status=200 ms=2445
{"model":"gpt-6-luna","answers":[{"type":"score","name":"tier","score":1.88,"probabilities":[{"value":0,"label":"0","probability":0.02},{"value":1,"label":"1","probability":0.08},{"value":2,"label":"2","probability":0.9}],"confidence":0.82},{"type":"score","name":"work","score":0.48,"probabilities":[{"value":0,"label":"0","probability":0.56},{"value":1,"label":"1","probability":0.4},{"value":2,"label":"2","probability":0.04}],"confidence":0.28}],"usage":{"input_tokens":506,"input_tokens_details":{"cached_tokens":0,"cache_write_tokens":0},"output_tokens":0,"output_tokens_details":{"reasoning_tokens":0},"total_tokens":506}}
openai-direct/plain/invalid status=401 ms=71
(the plain-text body is not shown)
```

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
