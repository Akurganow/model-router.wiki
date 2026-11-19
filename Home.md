This wiki records the runs that checked model-router against real clients and real scoring hosts. The repository holds the rules of such runs. The wiki holds what each run showed.

## Pages

- [Runs in Claude Code](Runs-Claude-Code)
- [Runs in Oh My Pi](Runs-omp)
- [Runs in OpenClaw](Runs-OpenClaw)
- [Runs in Hermes Agent](Runs-Hermes)
- [Runs against the scoring hosts](Runs-scoring-hosts): requests sent straight to a host, in no client

## Before a run

Search the client's page for the client version. A fact recorded on the same client version needs no second run.

## Adding an entry

Put the new entry at the top of its page, above the older ones. Copy the template and replace every line.

````markdown
## 2026-01-31 · What the run checked, in a few words

Hermes 0.23.2 · plugin 0.24.0 · live

**Question.** What the run had to show, as one question.

**Verdict.** The answer in one sentence: the fact the run shows.

**Command**

```sh
the command as it ran, with no key and no local path
```

**Observed**

```text
the lines the run printed, word for word
```
````

The line under the heading names three things:

- the client and its version; on the scoring hosts page, the hosts;
- the plugin version, or the branch and short commit of an unreleased build;
- the kind: `live` for a manual run, `evals` for a run of the evals workflow, `hosts` for a request sent straight to a scoring host.

## What an entry never holds

This wiki is public. An entry holds nothing about anyone's own setup: no key, account, budget, employer, machine or local path.
