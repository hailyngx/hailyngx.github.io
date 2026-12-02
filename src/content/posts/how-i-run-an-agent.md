---
title: "How I run an agent"
description: "One metric, a harness I do not edit to win, two Claude roles, and a deck. The cart agent at the end is one time I used it."
pubDate: 2026-12-01
tags:
  - notes
---

Pick one number. Compute it with code. Change one thing at a time, and write down whether it stayed. Two Claude roles do the work: one implements, one tries to break the number. A deck is how the result gets told. The cart agent at the end is one project that used this. Read the framework first. Read the example only when that is the repo in front of you.

## The metric

Name the number before writing the agent. A case passes only when every applicable check passes. A check that does not apply is `None`, so it cannot pass for free.

The agent sees the request and nothing else. It must not read the labels, the hidden constraints, the expected outcome, the bucket, or the case file. It must not hard-code case ids, item ids, or request text.

Report the slices, not just the total. If refusing is the right outcome on some cases, an agent that always refuses scores only that share. A rise that came from refusing more often is not a better agent. Say so.

Track cost per task, LLM calls, cache-read share, p50, and p95 beside the metric. They are not the metric. On a set of about 40, under about 5 points is noise. A claim needs repeated trials and the printed ±. One run is a suggestion.

## Frozen files

Never edit these to move a number. If one looks wrong, say so and stop.

- the validator
- the labeled cases
- the program that checks the labels
- the fixture data the cases run against

Anything that can see the answer is not an agent. A solver that proves the labels are possible is a label checker. It does not get to be the baseline you brag about, except as a harness self-test.

Before any paid number, the harness has to fail in the right ways:

| Fake agent | Must score | Proves |
|---|---|---|
| reads the labels | 100 | Labels and the validator agree |
| always refuses | the refuse-share | Refusing is not rewarded past the cases where refusal is correct |
| invents an id it never looked up | 0 | Grounding fires |
| a dumb non-LLM policy | the floor | There is something to beat |

## Shape of the repo

- One agent entry. `run(request, tools)` returns a typed outcome and a `usage` object (`llm_calls`, `cost_usd`). The artifact that gets scored lives in the tool session, not in a sentence the model wrote.
- One file calls the model SDK. Every call logs tokens, cache, dollars, and latency. An unknown model costs nothing until its prices are added. No other file imports the SDK.
- A runner prints a summary, writes `results/<time>_<label>.jsonl`, and appends a row to `results/RESULTS.md`. Append. Do not rewrite a bad row into a good one.
- `NOTES.md` is an append-only decision log.
- Unit tests do not spend money. A smoke script runs only when you invoke it, never under a test collector.
- Harness code stays on an older Python: `from __future__ import annotations`, no `match`.

## The loop

Model, effort, turn limit, and time budget are environment variables, so a swap is not a code change.

Tools are two kinds. Work tools run. Terminal tools end the task. In a turn, every work tool runs first, then the first terminal tool wins, and there is no further model call. Free text is not an outcome. On a stop with no tool, nudge once. The second time, return an error. Errors still return the spend.

One model call has its own timeout and a single retry, inside the case budget, inside the runner's hard timeout. Prompt caching stays on. Do not paste the validator into the prompt. That is teaching to the test.

## Commands

The key comes from the environment and is never printed. Say the cost before a full run. Smoke a handful of cases first.

```bash
ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" <cmd>

# prove the labels
# smoke a few cases
# one change, one labeled run
# repeated trials, only when the number will be a claim
# a few ids, write nothing
# the non-LLM floor
# unit tests
```

`--no-record` writes nothing. Keep the machine awake. Sleep pauses the monotonic clock, so timeouts never fire and the calls die as connection errors.

If more than 10% of rows are infrastructure errors (`Connection`, `timeout`, `Overloaded`, `RateLimit`, `InternalServer`), the run is `INVALID`. Do not report that score. Infrastructure failure is not agent failure.

## How a change is allowed to happen

One change per run. Label the run by what changed. After every run, append one line:

```text
HH:MM | change | result (metric, $/task, p95) | keep/revert | why
```

Stay with one agent until an error analysis names a cause. A second agent, a router, or a fine-tune is a change you earn, not a place you start.

## Implementer

Save as `.claude/agents/implementer.md`. Sonnet, its own worktree, 60 turns. One scoped change. Not for open-ended design.

Its worktree branches from the last commit on the default branch. **Commit before delegating**, or it will not see the latest work. At most two at once, and only on changes that touch different files.

```markdown
---
name: implementer
description: Implements ONE scoped change (e.g. "add one tool and re-run the eval") in its own git worktree, runs the eval, and reports the diff plus the results row. Use for well-specified changes while the main session keeps planning. Not for open-ended design.
model: sonnet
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

## Skeptic

Save as `.claude/agents/skeptic.md`. Opus. It can read, search, and re-measure. It changes no files. Give it a claim ("v2 beats v1 because X") before a number is treated as a result.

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

## Deck

One self-contained HTML file, `slides/deck.html`. No images, no build. Each slide is a `1280×720` `<section class="slide">`. The file scales itself to the window. Copy the last deck and replace the words. Do not restyle it.

Keys: `→`, space, or a click on the right half advances. `←`, or a click on the left half, goes back. `N` toggles speaker notes. `P` prints one slide per page. The URL hash is the slide number.

A slide has exactly five children, in this order. The vertical centering depends on it: the body is `:nth-last-child(3)`, the footer is next, the notes are last and hidden until `N`.

```html
<section class="slide">
  <div class="kicker">Short label</div>
  <h2>The claim, in one line</h2>
  <div><!-- body: .cols, .cols3, .card, table, .big, or svg.arch --></div>
  <div class="foot"><span>section name</span><span>3</span></div>
  <div class="notes">What to say out loud. Not shown on the slide.</div>
</section>
```

The first slide uses `h1` instead of `h2`. Classes already in the file: `.cols`, `.cols3`, `.card`, `.big` for the headline number, `table` with `.num` for right-aligned figures, `tr.hl` for the row to stand on, `.good` / `.bad` / `.warn`, and `svg.arch` for a diagram. Do not add a stylesheet block. Do not invent a new slide size.

Eleven slides, in this order. Speaker notes carry the caveat. The slide does not.

1. One sentence for the task, the number, and the caveat in the same breath. Cost, calls, and what is not claimed yet sit beside the number.
2. The metric, what a pass requires, the assumptions, and the non-goals.
3. The loop: request, agent, tools, and how a task ends. Three cards for the properties you would defend.
4. The slices, with counts, and the harness self-tests. Say why each fake score proves something.
5. The results table: floor, baseline, the one change. One card for what holds. One card for what is not a claim yet.
6. Error analysis. A few rows of case, before, after. One root cause, not a list of patches.
7. Tradeoffs: chose, over, because, revisit if. Name one gap the metric does not catch.
8. How the work was split. What review found before any paid call, and the process rules.
9. What you would run for real: the online path, the model and the tools under it, and the offline loop back into the eval. Number the tradeoffs.
10. Next work, ranked by value per hour, with a cost on each row.
11. Three open decisions. Each one is a real fork with a way to decide it.

## Example: a cart agent

A customer describes a meal. The agent returns one store's cart, or one question. The metric is **valid-cart rate**, from `evals/validator.py`. The filled deck is [here](/decks/cart-agent.html).

Frozen files for this repo: `evals/validator.py`, `evals/cases.jsonl`, `evals/oracle.py`, and `data/`. `oracle.py` is an exact min-cost solver used only by `evals/check_labels.py`. `data/make_catalog.py` regenerates the seeded catalog. Do not run it casually.

The agent is given `{id, text, address, now}`. A cart passes when `type` is `cart` and every applicable check passes: `outcome`, `nonempty`, `items_exist`, `grounded` (every id is in `session.seen_ids`, and only `search_items` and `get_item` add ids), `in_stock`, `single_store`, `store_required` when a store is named, `deliverable`, `deadline` (`now + ETA` minutes is at or before the deadline), `budget` (item subtotal only), `diet_all`, `diet_some`, `servings` (sum of `servings * qty` over `meal_category`, default `main`, at least the headcount; sides, snacks, desserts, and drinks do not count), `must_include`, `must_match`.

A question passes when `type` is `clarify`, the question is non-empty, and the cart was cleared. The validator does not grade facts inside the question. A passing question can still quote a wrong price.

| Bucket | n | Right outcome | What it is |
|---|---|---|---|
| typical | 14 | cart | Ordinary requests |
| tight | 10 | cart | Near a limit: budget, deadline, a named store, a trap |
| impossible | 8 | clarify | No store, diet, or budget can satisfy it |
| ambiguous | 8 | clarify | Missing a fact, a contradiction, or a memory the agent does not have |

Policy: ask, do not guess, and do not quietly substitute a different meal.

Layout: `trial/tools.py` holds `ToolSession` (`cart` is `item_id -> qty`, plus `seen_ids` and `calls`). `trial/agent.py` is `run(request, tools)`. The scored cart is `tools.cart`. `trial/llm.py` is the only SDK call. `evals/run_eval.py` runs and records. `evals/baselines.py` holds the four fakes. `smoke_test.py` is the paid 3-case smoke and runs only under `__main__`. `pytest.ini` collects `tests/` only.

Defaults, all env: `CART_MODEL=claude-opus-5-5`, `CART_EFFORT=medium`, `CART_MAX_TURNS=12`, `CART_TIME_BUDGET_S=90`. Nine tools. The two that end the task are `submit_cart` and `ask_clarifying_question`. The nudge names those two. Asking clears the cart. A call times out at 60s with one retry. The runner's hard timeout is 300s.

The prompt that is in the file now says a meal is ready-to-eat mains, ingredients only when the customer asked to cook, `view_cart` before submit, and one question with the reason when the request is incomplete, contradictory, or impossible. That meal sentence is the one change that moved the number. Do not add another sentence that recites a check.

```bash
.venv/bin/python evals/check_labels.py
.venv/bin/python smoke_test.py
.venv/bin/python evals/run_eval.py --agent trial.agent:run --label "<what changed>"
.venv/bin/python evals/run_eval.py --agent trial.agent:run --trials 3 --workers 8 --label "<claim>"
.venv/bin/python evals/run_eval.py --agent trial.agent:run --ids g01 t06 --no-record
.venv/bin/python evals/run_eval.py --agent evals.baselines:greedy_keyword --label "floor"
.venv/bin/python -m pytest -q
```

Setup is `uv venv --python 3.13 .venv && uv pip install --python .venv/bin/python -r requirements.txt`. Opus 5.5 medium has been about `$0.06` a case: a smoke about `$0.18`, 40 cases about `$2.40`, three trials about `$7`. `--buckets` accepts `typical`, `tight`, `impossible`, `ambiguous`.

Harness, before any model number: cheat 100, always-clarify 40, hallucinator 0, keyword floor 45.

One run of 40, not yet `--trials 3`:

- Baseline: **85%**. Typical 100, tight 70, impossible 62, ambiguous 100. `$0.057` a task, 4.1 calls, p95 16s. One cause: meals filled with ingredients or snacks, and impossible requests quietly rewritten.
- One prompt line, a meal is ready-to-eat mains: **97.5%**. Typical 100, tight 90, impossible 100, ambiguous 100. `$0.049`, 3.7 calls, p95 12s. Five cases flipped, none regressed. A sign test is about p=0.06. The cheaper run is mostly fewer calls on impossible cases, on a different day. Not a claim until `--trials 3`.
- A slept machine is invalid. Discard it.

The skeptic's verdict on that sentence was HOLDS WITH CAVEATS. A party request is still open, because "party" is not defined as mains. Do not edit the label. The cases worth adding next are the ones the sentence might get wrong: breakfast, a request for ingredients, groceries for a week.

Review, before the first paid call, found three bugs worth keeping as checks on the next project: a missing terminal tool scored as a successful refusal, work in the same turn as the terminal tool was dropped, and calls that outlived the runner were still spending uncounted money.
