This wiki holds what ages: the records of the runs that checked model-router against real clients and real scoring hosts, and the evidence behind the facts about each client that the repository states. The repository holds the facts and the rules. The wiki holds the releases, the dates, the links and what each run showed.

## Run pages

- [Runs in Claude Code](Runs-Claude-Code)
- [Runs in Oh My Pi](Runs-omp)
- [Runs in OpenClaw](Runs-OpenClaw)
- [Runs in Hermes Agent](Runs-Hermes)
- [Runs against the scoring hosts](Runs-scoring-hosts): requests sent straight to a host, in no client

## Evidence pages

- [Evidence for Claude Code](Evidence-Claude-Code)
- [Evidence for Oh My Pi](Evidence-omp)
- [Evidence for OpenClaw](Evidence-OpenClaw)
- [Evidence for Hermes Agent](Evidence-Hermes)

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

## Adding evidence

A fact about a client lives in the repository's `docs/clients.md` as a plain statement, with no release, date or commit. Its evidence lives here.

- Use the heading the fact sits under in `docs/clients.md`, on the client's evidence page.
- Under the heading, one line says the release and the date: `Read at omp 19.0.0 on 2026-01-31.`
- Each fact gets one item: the fact in a few words, then its evidence on the next line.
- `Source:` links the client's code and `Documentation:` its documents, each as a permalink at a pinned commit. A documentation site with no revision is linked as it is.
- `Seen:` gives the client version, the date and the command of a run that showed the fact.

## What an entry never holds

This wiki is public. An entry holds nothing about anyone's own setup: no key, account, budget, employer, machine or local path.
