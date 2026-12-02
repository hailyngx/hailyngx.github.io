---
title: "How I Designed an Evaluation Loop That Keeps an Agent's Score Honest"
description: "A tool-calling agent can post a flattering number by refusing the hard cases or by editing the test. One role makes the change, one tries to break the number, and one puts on the deck only what survived."
pubDate: 2026-12-01
tags:
  - notes
---

A tool-calling agent will look finished long before a change has been shown to help. It can refuse every hard case and still post a decent average. It can name an item it never looked up. Worse, the easiest way to move the number is to edit the test. I wanted a loop where the score means one thing, a single change is the only thing that could have moved it, and a second pass tries to show the number is wrong before I treat it as a result.

The loop has four parts. A metric that code computes, with the cases split so a refusal cannot hide inside the average. A runner that records dollars and latency next to that metric, including on failures. Three Claude roles. One makes the change, one tries to disprove the number, and one puts on the deck only what survived that. The deck has a fixed outline, so the caveat is said in the same breath as the number. On a cart-building agent, one sentence in the prompt moved the score from 85% to 97.5% on 40 cases, at about $0.05 and four model calls a task. That lift is a single run. It is not a claim yet.

This post covers the requirements of that loop, the design that meets them, and the three roles I actually hand to Claude, including the one that builds the deck. The cart agent is the worked example at the end, not the definition of the loop.

## Requirements

Any agent change has to survive four properties. If one of them is missing, the number is not worth repeating.

**The score is computed, not judged.** A case passes only when every applicable check passes. A check that does not apply is `None`, so it cannot pass for free. A model judging "was this good" can be a second number. It is never the first one, because a judge has variance and can be talked into the answer.

**The agent cannot see the answer.** It receives the request and nothing else. It does not read labels, hidden constraints, the expected outcome, the bucket, or the case file, and it does not hard-code case ids, item ids, or request text. If it can, a perfect score is a leak.

**One run, one change.** If two things moved, the flipped cases do not tell you which one did the work. Cost and latency are recorded beside the metric so a quality win that doubled the bill cannot be described as free.

**A headline is guilty until checked.** On a set of about 40 cases, under about five points is noise. A number I am willing to repeat needs repeated trials and the printed ±. One run is a suggestion.

## Keeping the harness from agreeing with you

The files that define the score stay frozen: the validator, the labeled cases, the program that checks those labels, and the fixture data the cases run against. If one of them looks wrong, the right move is to say so and stop. Editing it to make a run look better is how the metric stops meaning anything.

A solver that can see the constraints is not an agent. It is allowed to exist as a label checker, to prove that a "succeed" label is actually possible and a "refuse" label is actually not. It is not a baseline.

Before any paid call, the harness has to fail in the right directions. I run four fake agents and I do not trust a later number until these four come back as designed.

| Fake agent | Required score | What a miss would mean |
|---|---|---|
| Reads the labels | 100 | The labels and the validator disagree |
| Always refuses | The share of cases where refusal is correct | Refusing is being rewarded on cases where it should have acted |
| Invents an id it never looked up | 0 | Grounding is not actually checked |
| A dumb policy with no model | The floor | There is nothing for the model to beat |

Slices are part of the metric, not a chart for later. If refusal is the correct outcome on some cases, an agent that always refuses scores exactly that share and no more. A gain that came from refusing more often is a different product decision, and it has to be reported as one. I compare the slices where the agent should act with the slices where it should refuse, every time.

## What the repo has to contain

The contract is small, and every project that uses this loop has the same pieces.

The agent is one function, `run(request, tools)`. It returns a typed outcome and a `usage` object with `llm_calls` and `cost_usd`. The artifact that gets scored lives in the tool session. A sentence the model wrote is not the artifact. That split is what makes "it ended without calling a tool" an error instead of a generous reading of the prose.

One file is allowed to call the model SDK. That file logs tokens, cache reads, dollars, and latency for every call. An unknown model costs nothing until its prices are written down, which is a reminder to write them down before quoting a dollar figure. No other file imports the SDK, because a second call site is a second place spend can disappear.

The runner prints a summary, writes `results/<time>_<label>.jsonl`, and appends a row to `results/RESULTS.md`. Rows are appended. A bad run stays in the table, marked as what it was, rather than being replaced by the rerun that looks better. `NOTES.md` is the same idea in sentences: one line per change, appended, never rewritten.

```text
HH:MM | change | result (metric, $/task, p95) | keep/revert | why
```

Unit tests do not spend money. A smoke script runs only when it is invoked on purpose, never because a test collector imported it. Harness code stays on an older Python, `from __future__ import annotations` and no `match`, so the runner is not tied to the version the agent happens to like.

## How a turn is allowed to end

Model, effort, turn limit, and time budget are environment variables. Swapping the model is then a rerun, not a patch, which keeps "what changed" to a single line.

Tools come in two kinds. Work tools fetch and mutate. Terminal tools end the task. In a turn where the model calls both, every work tool runs first, in order, and then the first terminal tool wins. There is no further model call on that turn. This is the difference between dropping the cart the model just built and scoring the cart it actually built.

Free text is not an outcome. If the model stops without a tool, it gets one nudge telling it which terminal tools exist. If it stops again, the result is an error. Inferring "it probably meant to refuse" from a paragraph is how a missing tool call becomes a passing score. Errors still return the spend. A timeout that hides its bill is not a cheap failure. It is an unmeasured one.

Each model call has its own timeout and a single retry, inside the case budget, inside the runner's hard timeout. Prompt caching stays on. The validator's rules do not get copied into the prompt. A prompt that recites the grader is teaching to the test, and the next case, written by someone else, will not use those words.

## Running it without lying about the bill

The key is read from the environment at the start of the command and never printed. I say the expected cost out loud before a full run, and I smoke a handful of cases before I spend the rest.

```bash
ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" <cmd>

# prove the labels still match the validator
# smoke a few cases and read the cost
# one change, one labeled run
# repeated trials, only once the number is going to be repeated
# a few ids, with --no-record so nothing is written
# the non-LLM floor
# unit tests
```

`--no-record` writes neither a jsonl nor a table row, which is the right flag for a debug run and for a skeptic who is re-measuring. The machine stays awake for a paid run. Sleep pauses the monotonic clock, so the timeouts never fire and the calls die later as connection errors. That looks like an agent failure if you only read the score.

If more than 10% of rows fail with an infrastructure error (`Connection`, `timeout`, `Overloaded`, `RateLimit`, `InternalServer`), the runner marks the run `INVALID`. I do not report that score. An infrastructure failure is not an agent failure, and averaging them in is another way to move the number without changing the agent.

One change per run, labeled by what changed. I stay with a single agent until an error analysis names a cause. A router, a second model, or a fine-tune adds calls and latency. Those are reasonable once the errors show the single loop cannot see enough. They are not where I start.

## The role that makes the change

The implementer is an Opus 5.5 session in its own git worktree, capped at 60 turns. It gets one change and the eval command. If either is missing, it stops. It is not for open-ended design. That split is deliberate: the session that is planning does not also get to widen the patch while the eval is running.

The worktree branches from the last commit on the default branch, so I commit before delegating or the implementer builds on a stale tree. I run at most two at once, and only when they touch different files. The file is `.claude/agents/implementer.md`.

```markdown
---
name: implementer
description: Implements ONE scoped change (e.g. "add one tool and re-run the eval") in its own git worktree, runs the eval, and reports the diff plus the results row. Use for well-specified changes while the main session keeps planning. Not for open-ended design.
model: claude-opus-5-5
isolation: worktree
maxTurns: 60
color: blue
---

You implement exactly one change in an isolated git worktree. Read `CLAUDE.md` first and follow it.

## Inputs you should have been given
- The single change to make, and why.
- The eval command to run afterwards, and the run label.
If either is missing or the change is ambiguous, stop and say what's missing. Don't guess.

## How to work
1. Make the smallest change that does the job. Don't refactor nearby code or add features.
2. Never edit the frozen files: the validator, the labeled cases, the label checker, or the
   fixture data. If you think one is wrong, report it instead.
3. Run the eval command you were given. If it crashes, fix the crash only, then run it again.
4. Commit in your worktree with a message naming the change.

## Report back (keep it short)
- **Change:** one sentence
- **Diff summary:** files and what changed (key lines only)
- **Eval:** the summary block exactly as the runner printed it (the metric, the slices, $/task, p50/p95, failed checks, failing cases)
- **Compared to the previous run:** better/worse/same, and which cases flipped
- **Surprises / risks:** anything that looked off, including any suspected bug in the harness
- **Branch:** the worktree branch name, so the main session can merge it
```

## The role that tries to break the number

The skeptic is an Opus session with read, search, and shell. It changes no files. I give it a claim of the form "v2 beats v1 because X" before I treat the number as a result. Its job is to look for leakage, for a prompt that only works on the eval set, for a cherry-picked run, and for a gain inside the noise. The file is `.claude/agents/skeptic.md`.

```markdown
---
name: skeptic
description: Tries to disprove a result before you rely on it. Give it the claim ("v2 beats v1 because X"). Use before any number is treated as a result.
model: opus
tools: Read, Grep, Glob, Bash
---
Assume the headline number is wrong. Look for leakage, overfitting to the eval set,
cherry-picked runs, and variance. Change no files; report what survives.

## Bash is for reading and re-measuring only
- OK: `grep`, `cat`, `git diff`/`git log`, `python3 -c` one-liners over `results/*.jsonl`, and
  re-running the eval with `--no-record` (which writes nothing).
- Never: edit, create, delete or move files; `git commit`/`checkout`/`reset`; installs; anything
  using the network apart from the agent's own model calls inside a `--no-record` re-run.
- Re-runs cost money. Do at most one repeated-trial re-run, and only if variance is the open question.

## Where to look
1. **Variance:** is the gain bigger than the noise for this n? Were repeated trials run, with ± reported? Is the headline the best of several runs (compare every row in `results/RESULTS.md` with the same label)?
2. **Leakage:** does agent code read labels, constraints, the expected outcome, the bucket, or the case file, or hard-code case ids, item ids, or request text?
3. **Overfitting:** are prompt rules specific to entities that appear in the eval set? Would they still help on a new request?
4. **Metric gaming:** did the score rise by taking the easy outcome more often? Compare the slices where the agent should act with the slices where it should refuse. Does a refusal give the real reason?
5. **Attribution:** did only one thing change (`NOTES.md`, `git diff`)? Which case ids flipped, and does the claimed mechanism explain those?
6. **Harness integrity:** were the validator, the cases, the label checker, or the fixtures changed (`git diff`)?
7. **Cost and latency:** did quality rise only because $/task or p95 got much worse, without saying so?

## Report
- **Verdict:** HOLDS / HOLDS WITH CAVEATS / DOES NOT HOLD
- **Evidence:** bullet points, each citing a file:line or a case id
- **What survives:** the honest one-sentence version of the claim
- **What would settle it:** the cheapest extra run or check
```

## Telling the result

The readout is one self-contained HTML file, `slides/deck.html`, with no images and no build step. Each slide is a `1280×720` section, and the file scales itself to the window. I copy the previous deck and replace the words. I do not restyle it. A new stylesheet is a way to spend the hour that should have gone into the caveat.

`→`, space, or a click on the right half advances. `←`, or a click on the left half, goes back. `N` shows the speaker notes. `P` prints one slide per page. The URL hash is the slide number.

A slide has exactly five children, in this order. The layout depends on it: the body is `:nth-last-child(3)`, the footer is next, and the notes are last and hidden until `N`. Adding a wrapper breaks the centering, so I don't.

```html
<section class="slide">
  <div class="kicker">Short label</div>
  <h2>The claim, in one line</h2>
  <div><!-- body: .cols, .cols3, .card, table, .big, or svg.arch --></div>
  <div class="foot"><span>section name</span><span>3</span></div>
  <div class="notes">What to say out loud. Not shown on the slide.</div>
</section>
```

The first slide uses `h1` instead of `h2`. The classes already in the file are `.cols`, `.cols3`, `.card`, `.big` for the headline number, `table` with `.num` for right-aligned figures, `tr.hl` for the row being claimed, `.good`, `.bad`, `.warn`, and `svg.arch` for a diagram.

The role that fills the deck is `.claude/agents/presenter.md`. It does not run until the skeptic has returned a verdict. It edits the deck and nothing else.

````markdown
---
name: presenter
description: Updates the readout deck from the results table, the decision log, and a skeptic verdict. Use when a number is about to be said out loud. Does not change the agent or the harness.
model: opus
tools: Read, Grep, Glob, Edit
---

You own `slides/deck.html` and nothing else. Read `CLAUDE.md` first. The deck is one self-contained file. Do not restyle it.

## Inputs you should have been given
- The claim.
- The skeptic's verdict: HOLDS, HOLDS WITH CAVEATS, or DOES NOT HOLD, plus the one sentence that survived.
- The row in `results/RESULTS.md` the number comes from.
If the skeptic has not run, stop. A number does not go on a slide first.

## How a slide is built
Keys: Right arrow, space, or a click on the right half advances. Left arrow, or a click on the left half, goes back. `N` shows speaker notes. `P` prints one slide per page. The URL hash is the slide number.

A slide has exactly five children, in this order. The layout depends on it.

```html
<section class="slide">
  <div class="kicker">Short label</div>
  <h2>The claim, in one line</h2>
  <div><!-- one body: .cols, .cols3, .card, table, .big, or svg.arch --></div>
  <div class="foot"><span>section name</span><span>3</span></div>
  <div class="notes">What to say out loud. Hidden until N.</div>
</section>
```

Slide 1 uses `h1` instead of `h2`. Classes already in the file: `.cols`, `.cols3`, `.card`, `.big` for the headline number, `table` with `.num` for right-aligned figures, `tr.hl` for the row being claimed, `.good`, `.bad`, `.warn`, and `svg.arch` for a diagram. Do not add a stylesheet, a font, or a new slide size. Do not wrap the five children. The body has to stay `:nth-last-child(3)`.

## The eleven slides
1. One sentence for the task, the number, and the caveat in the same breath. Cost, calls, and what is not claimed yet sit beside the number.
2. The metric, what a pass requires, the assumptions, and the non-goals.
3. The loop: request, agent, tools, and how a task ends. Three cards for the properties worth defending.
4. The slices, with counts, and the harness self-tests. Each fake score gets a line on what it proves.
5. Floor, baseline, and the one change. One card for what holds. One card for what is not a claim yet.
6. Error analysis. A few rows of case, before, after. One root cause, not a list of patches.
7. Tradeoffs: chose, over, because, revisit if. Name one gap the metric does not catch.
8. How the work was split, including what review found before any paid call.
9. What you would run for real: the online path, the model and the tools under it, and the offline loop back into the eval. Number the tradeoffs.
10. Next work, ranked by value per hour, with a cost on each row.
11. Three open decisions. Each one is a real fork with a way to decide it.

## Rules
- A single run is not a claim. If the row is one trial, the slide says so, next to the number, not only in the notes.
- The notes carry what you will say. They do not carry the only copy of the caveat.
- Do not read a table aloud. Talk through two tradeoffs.
- Report the slices. A total can hide a model that refuses every hard case.
- Validity is not quality. Say the thing the metric does not grade. On this project, that includes facts inside a clarifying question, and whether a person would want the cart.
- Rank the next work by value per hour and put a cost on the row. The repeated-trial confirmation comes before a new feature.
- Do not edit the validator, the cases, the label checker, the fixtures, or the agent so a slide is easier to defend.

## Report back
- The results row the headline number came from, and whether it was one trial or repeated trials.
- The skeptic verdict you honored, and the one sentence that survived.
- Which slides you changed.
- Anything you refused to put on a slide, and why.
````

## The example

The cart agent is the project this loop was run on. The repo is the work.

Deep dive

<iframe class="deck" src="/decks/slide-template.html" title="Deep-dive slide template"></iframe>

Readout

<iframe class="deck" src="/decks/template.html" title="Readout deck"></iframe>

Cart agent

<iframe class="deck" src="/decks/cart-agent.html" title="Cart agent deck"></iframe>

[hailyngx/cart-agent](https://github.com/hailyngx/cart-agent)

```text
cart-agent
├── CLAUDE.md
├── README.md
├── NOTES.md
├── DESIGN.md
├── PROMPT.md
├── .claude/agents/implementer.md
├── .claude/agents/skeptic.md
├── .claude/agents/presenter.md
├── trial/agent.py
├── trial/tools.py
├── trial/llm.py
├── evals/validator.py
├── evals/cases.jsonl
├── evals/oracle.py
├── evals/run_eval.py
├── evals/baselines.py
├── evals/check_labels.py
├── data/
├── tests/
├── results/RESULTS.md
├── slides/slide-template/
├── slides/template.html
├── slides/deck.html
├── smoke_test.py
├── pytest.ini
└── requirements.txt
```
