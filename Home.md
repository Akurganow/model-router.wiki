This wiki holds what ages: the records of the runs that checked model-router against real harnesses and real scoring hosts, and the evidence behind the facts about each harness that the repository states. The repository holds the facts and the rules. The wiki holds the releases, the dates, the links and what each run showed.

## Run pages

- [Runs in Claude Code](Runs-Claude-Code)
- [Runs in Oh My Pi](Runs-omp)
- [Runs in OpenClaw](Runs-OpenClaw)
- [Runs in Hermes Agent](Runs-Hermes)
- [Runs against the scoring hosts](Runs-scoring-hosts): requests sent straight to a host, in no harness

## Evidence pages

- [Evidence for Claude Code](Evidence-Claude-Code)
- [Evidence for Oh My Pi](Evidence-omp)
- [Evidence for OpenClaw](Evidence-OpenClaw)
- [Evidence for Hermes Agent](Evidence-Hermes)

## Before a run

Search the harness's page for the harness version. A fact recorded on the same harness version needs no second run.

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

- the harness and its version; on the scoring hosts page, the hosts;
- the plugin version, or the branch and short commit of an unreleased build;
- the kind: `live` for a manual run, `evals` for a run of the evals workflow, `hosts` for a request sent straight to a scoring host.

## Adding evidence

A fact about a harness lives in the repository's `docs/harnesses.md` as a plain statement. Its evidence lives here, on the harness's evidence page.

### What a fact holds

1. A fact says what the harness does, in the present tense. It does not tell what a run did: no probe or fixture names, no stand-in models, no model a run happened to use, no timings, no counts, no platform a run used, and no quoted line of model-router's plugin or scripts.
2. A condition of the fact stays in it: a setting that must be on, a scope, an isolation mode, or a platform where the behaviour differs by platform.
3. A version stays only when it is the subject of the fact, or when code or CI depends on it. The release a fact was read or seen at never stays.
4. A fact is as strong as its evidence, and this page shows which: `Documentation:` alone means documented and not seen, `Source:` means read in the code and not run, and `Seen:` means a run showed it. The fact carries no "not run", "source reading" or "read at".
5. A sentence about model-router's own plugin is not a harness fact. It may stay where it says why a harness fact matters, and it gets no item here.

### The heading is the address

- A heading of `docs/harnesses.md` that has evidence holds one line before its first fact: `Evidence: [wiki](https://github.com/Akurganow/model-router/wiki/Evidence-omp#omp-catalogue)`.
- The section here has the same heading text.
- A renamed heading changes four places: the heading in `docs/harnesses.md`, its `Evidence:` link, the heading here and every link to it in the repository.
- A new heading gets a new section here with the same text.
- Sections follow the order of the headings in `docs/harnesses.md`, and items follow the order of the facts.
- A fact that is reworded, removed or moved takes its item along.

### A section

- Under the heading, one line names the harness, the release, the date and at most one commit: `Read at omp 19.0.0 on 2026-01-31.`
- Each bullet of `docs/harnesses.md` that has evidence gets one item. The item names every claim of its bullet in a few words, then its evidence on the next lines.
- `Source:` links the harness's code and `Documentation:` its documents, each as a permalink at a pinned commit. A documentation site with no revision is linked as it is. An item may name a file of this repository or a published package in place of a link.
- `Seen:` gives the release, the date and the command where they are recorded, and what the run showed.
- An item carries a read date only where it differs from the section's.
- The section of a part heading, such as `Oh My Pi`, may hold one item, "How the runs were set up", with the conditions the runs of that part shared.
- The gaps section of a page holds what no run has covered. The gaps section of `docs/harnesses.md` holds only what is not known about the harness.

## What an entry never holds

This wiki is public. An entry holds nothing about anyone's own setup: no key, account, budget, employer, machine or local path.
