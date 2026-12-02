---
title: "How I run an agent"
description: "A cart agent with one metric, a harness I do not edit to win, two Claude roles, and the deck those numbers go on."
pubDate: 2026-12-01
tags:
  - notes
---

A customer says what they want to eat. The agent returns one store's cart, or one question. The hard part is knowing the number is real. This is the operating note for that project: the framework, the files, the two Claude roles, and the deck. Read it before changing the agent.

## What success is

**Valid-cart rate**, from `evals/validator.py`. A case passes only when every applicable check passes. A check that does not apply is `None`, so it cannot pass for free.

The agent is given `{id, text, address, now}` and nothing else. It must not read `constraints`, `expected`, `bucket`, or `cases.jsonl`.

A cart is right when `type` is `cart` and all of these hold:

- `outcome` matches the label
- `nonempty`, `items_exist`
- `grounded`: every cart id is in `session.seen_ids` (only `search_items` and `get_item` add ids)
- `in_stock`, `single_store`
- `store_required` when the request names a store
- `deliverable`, and `deadline` when there is one: `now + ETA` minutes is at or before the deadline
- `budget`: item subtotal only, no tax or fees
- `diet_all`, and `diet_some` when only some people have a restriction
- `servings`: sum of `servings * qty` over items in `meal_category` (default `main`) is at least the headcount. Sides, snacks, desserts, and drinks do not feed people
- `must_include` categories, `must_match` name-and-diet hits

A question is right when `type` is `clarify`, `question_present` is true, and `no_cart_committed` is true. Asking clears the cart. The validator does **not** grade facts inside the question. A passing question can still quote a wrong price.

Buckets, always report them separately. A refuser scores the clarify share and nothing more.

| Bucket | n | Right outcome | What it is |
|---|---|---|---|
| typical | 14 | cart | Ordinary requests: diets, must-haves, deadlines |
| tight | 10 | cart | Budget within cents, deadline at the cutoff, a named store, an out-of-stock trap, an address a store cannot reach |
| impossible | 8 | clarify | No store is fast enough, the diet cannot be met, the budget cannot |
| ambiguous | 8 | clarify | Missing headcount, a contradiction, or a request that needs memory the agent does not have |

Policy on the last two: ask, do not guess, and do not quietly substitute a different meal.

Tracked beside the metric, never instead of it: $/task, LLM calls, cache-read share, p50, p95. With n=40, under about 5 points is noise. A claim needs `--trials 3` and the printed ±.

## What not to touch

Never edit these to move a number. If one looks wrong, say so and stop.

- `evals/validator.py`
- `evals/cases.jsonl`
- `evals/oracle.py`
- `data/` (catalog and stores are seeded; `data/make_catalog.py` regenerates them)

`oracle.py` is an exact min-cost solver used only by `evals/check_labels.py` to prove cart labels are satisfiable and impossible labels are not. It is not an agent.

## Layout

- `trial/tools.py`: `ToolSession`. Cart is `item_id -> qty`. `seen_ids` is the grounding set. `calls` logs `(name, args)`.
- `trial/agent.py`: the agent. `run(request, tools) -> {"type": "cart"|"clarify"|"error", "question"?, "usage": {"llm_calls", "cost_usd", ...}}`. The cart that gets scored is `tools.cart`, not a payload.
- `trial/llm.py`: the only file that calls the Anthropic SDK. Every call logs tokens, cache, dollars, and latency. Unknown models cost `$0` until added to `PRICES`.
- `evals/run_eval.py`: runs an agent, prints the summary, writes `results/<time>_<label>.jsonl`, appends a row to `results/RESULTS.md`.
- `evals/baselines.py`: harness self-tests and the non-LLM floor.
- `NOTES.md`: append-only decision log.
- `results/RESULTS.md`: the ablation table. Append. Do not rewrite a bad run into a good one.
- `tests/`: unit tests. `pytest.ini` collects only this directory.
- `smoke_test.py`: a paid 3-case smoke. It runs only under `__main__`. Plain pytest must not spend money.

Harness code stays 3.9-compatible: `from __future__ import annotations`, no `match`.

## The loop

`trial/agent.py`. Defaults, all overridable by env:

- `CART_MODEL` `claude-opus-5-5`
- `CART_EFFORT` `medium`
- `CART_MAX_TURNS` `12`
- `CART_TIME_BUDGET_S` `90`

Nine tools. Seven do work: `list_stores`, `search_items`, `get_item`, `get_delivery_eta`, `add_to_cart`, `remove_from_cart`, `view_cart`. Two end the task: `submit_cart` and `ask_clarifying_question`.

Search filters are `category`, `dietary_tags` (item must have all), `max_price`, `in_stock_only`. Diets: `vegan`, `vegetarian`, `gluten_free`, `dairy_free`, `nut_free`. Categories: `main`, `side`, `drink`, `dessert`, `snack`, `produce`, `pantry`. Limit defaults to 20 and caps at 50.

Rules of the loop:

- The user message is the request text, the address, and `now`. Nothing else.
- Same-turn tool calls all run before a terminal tool. The first terminal tool wins. No further API call on that turn.
- Free text never counts as a cart or a question. On `end_turn` with no tool, send one nudge: finish by calling `submit_cart` or `ask_clarifying_question`. A second time, return `error` / `no_terminal_tool`.
- `ask_clarifying_question` clears `tools.cart`.
- `refusal`, `max_tokens`, `time_budget`, and `turn_limit` are errors. Spend is still returned.
- One LLM call has a 60s timeout and one retry, inside the 90s budget. The runner's hard timeout is 300s.
- Prompt caching is on (`cache_control: ephemeral`).
- Do not call the SDK from anywhere but `trial/llm.py`.

The prompt policy, in short: one in-stock store, items only from this session's tool results, ETA checked against the deadline, budget is the subtotal, a meal is ready-to-eat mains with enough servings, honor diets and explicit asks, `view_cart` before `submit_cart`, and ask one question with the reason when the request is missing something, contradicts itself, or cannot be satisfied. Ingredients are allowed only when the customer asked for groceries or something to cook. Prefer a cart a person would want over the cheapest valid one.

That meal sentence is the one change that moved the measured rate. Do not paste validator rules into the prompt to chase the next point. That is teaching to the test.

## Commands

Setup: `uv venv --python 3.13 .venv && uv pip install --python .venv/bin/python -r requirements.txt`. Then `.venv/bin/python`. Real runs need `ANTHROPIC_API_KEY`. Every full run costs money. Say the cost before starting. Opus 5.5 medium has been about `$0.06` a case: a 3-case smoke about `$0.18`, 40 cases about `$2.40`, three trials about `$7`.

```bash
ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" <cmd>

.venv/bin/python evals/check_labels.py
.venv/bin/python smoke_test.py
.venv/bin/python evals/run_eval.py --agent trial.agent:run --label "<what changed>"
.venv/bin/python evals/run_eval.py --agent trial.agent:run --trials 3 --workers 8 --label "<claim>"
.venv/bin/python evals/run_eval.py --agent trial.agent:run --ids g01 t06 --no-record
.venv/bin/python evals/run_eval.py --agent evals.baselines:greedy_keyword --label "floor"
.venv/bin/python -m pytest -q
```

`--no-record` writes nothing. `--ids` and `--buckets` (`typical`, `tight`, `impossible`, `ambiguous`) narrow a debug run. Keep the machine awake for a paid run. Sleep pauses the monotonic clock, so timeouts never fire and the calls die as connection errors.

If more than 10% of rows are infrastructure errors (`Connection`, `timeout`, `Overloaded`, `RateLimit`, `InternalServer`), the runner prints `INVALID RUN` and labels the row invalid. Do not report that score. Infrastructure failure is not agent failure.

## How a change is allowed to happen

One change per eval run. Label the run by what changed. After every run, append one line to `NOTES.md`:

```text
HH:MM | change | result (valid-cart %, $/task, p95) | keep/revert | why
```

Keep the agent simple until an error analysis names a cause. Non-goals unless the errors force them: checkout, memory, multi-store carts, a UI, fine-tuning, and a second agent in the loop.

Before the first paid call, the review that mattered found three bugs: a missing terminal tool was being scored as a question, items added in the same turn as submit were dropped, and calls that outlived the harness timeout were still spending uncounted money. The prompt also used to recite the validator. That line came out.

## What the harness already proved

| Agent | Valid-cart % | Proves |
|---|---|---|
| `oracle_cheat` | 100 | Labels and the validator agree |
| `always_clarify` | 40 | Refusing is not rewarded past the clarify share |
| `hallucinator` | 0 | An item the agent never looked up fails `grounded` |
| `greedy_keyword` | 45 | The floor. It misses deadlines, must-haves, and conflicts |

Measured agent, Opus 5.5 medium, one run of 40, not yet `--trials 3`:

- Baseline, no meal sentence: **85%**. Typical 100, tight 70, impossible 62, ambiguous 100. `$0.057` / task, 4.1 calls, p95 16s. The misses were one cause: dinner filled with ingredients or snacks, and impossible requests quietly rewritten into a different meal.
- One prompt line, a meal is ready-to-eat mains: **97.5%**. Typical 100, tight 90, impossible 100, ambiguous 100. `$0.049`, 3.7 calls, p95 12s. Five cases flipped, none regressed. A sign test is about p=0.06. The cheaper, faster run is mostly fewer calls on impossible cases, on a different day. Do not claim the lift until `--trials 3`.
- A run where the machine slept is invalid. Discard it.

A party request is still open: "party" is not defined as mains, so do not edit the label to make it pass. The next cases worth adding are the ones this sentence might get wrong: breakfast, a request for ingredients, groceries for a week.

## Implementer

Save as `.claude/agents/implementer.md`. Sonnet, its own worktree, 60 turns. One scoped change. Not for open-ended design.

Its worktree branches from the last commit on the default branch. **Commit before delegating**, or it will not see the latest work. At most two at once, and only on changes that touch different files.

```markdown
---
name: implementer
description: Implements ONE scoped change (e.g. "add a check_cart tool and re-run the eval") in its own git worktree, runs the eval, and reports the diff plus the results row. Use for well-specified changes while the main session keeps planning. Not for open-ended design.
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
2. Never edit `evals/validator.py`, `evals/cases.jsonl`, `evals/oracle.py`, or `data/`. If you
   think one is wrong, report it instead.
3. Run the eval command you were given. If it crashes, fix the crash only, then run it again.
4. Commit in your worktree with a message naming the change.

## Report back (keep it short)
- **Change:** one sentence
- **Diff summary:** files and what changed (key lines only)
- **Eval:** the summary block exactly as `run_eval.py` printed it (valid-cart %, buckets, $/task, p50/p95, failed checks, failing cases)
- **Compared to the previous run:** better/worse/same, and which cases flipped
- **Surprises / risks:** anything that looked off, including any suspected bug in the harness
- **Branch:** the worktree branch name, so the main session can merge it
```

## Skeptic

Save as `.claude/agents/skeptic.md`. Opus. It can read, search, and re-measure. It changes no files. Give it a claim ("v2 beats v1 because X") before a number is treated as a result.

```markdown
---
name: skeptic
description: Tries to disprove a result before you rely on it. Give it the claim ("v2 beats v1 because check_cart fixed budget errors"). Use before any number is treated as a result.
model: opus
tools: Read, Grep, Glob, Bash
---
Assume the headline number is wrong. Look for leakage, overfitting to the eval set,
cherry-picked runs, and variance. Change no files; report what survives.

## Bash is for reading and re-measuring only
- OK: `grep`, `cat`, `git diff`/`git log`, `python3 -c` one-liners over `results/*.jsonl`, and
  `python3 evals/run_eval.py ... --no-record` (which writes nothing).
- Never: edit, create, delete or move files; `git commit`/`checkout`/`reset`; installs; anything
  using the network apart from the agent's own LLM calls inside a `--no-record` eval re-run.
- Re-runs cost money. Do at most one `--trials 3` re-run, and only if variance is the open question.

## Where to look
1. **Variance:** n=40. Is the gain bigger than about 5 points? Was it `--trials 3` with ± reported? Is the headline the best of several runs (compare all rows in `results/RESULTS.md` with the same label)?
2. **Leakage:** does agent code read `constraints`, `expected`, `bucket` or `cases.jsonl`, or hard-code case ids, item ids or request text?
3. **Overfitting:** are prompt rules oddly specific to eval cases (pesto, cheesecake, Treasure Island, rotisserie chicken)? Would they still help on new requests?
4. **Metric gaming:** did the score rise by clarifying more? Compare the cart buckets (typical, tight) with the clarify buckets (impossible, ambiguous). Do the clarifying questions give the real reason?
5. **Attribution:** did only one thing change (`NOTES.md`, `git diff`)? Which case ids flipped, and does the claimed mechanism explain *those*?
6. **Harness integrity:** were `evals/validator.py`, `evals/cases.jsonl`, `evals/oracle.py` or `data/` changed (`git diff`)?
7. **Cost and latency:** did quality rise only because $/task or p95 got much worse, without saying so?

## Report
- **Verdict:** HOLDS / HOLDS WITH CAVEATS / DOES NOT HOLD
- **Evidence:** bullet points, each citing a file:line or a case id
- **What survives:** the honest one-sentence version of the claim
- **What would settle it:** the cheapest extra run or check
```

The last skeptic pass on the meal sentence was HOLDS WITH CAVEATS: the mechanism showed up in the flipped cases, the question text is still ungraded, and one run is not a claim.

## Deck

One self-contained HTML file, `slides/deck.html`. No images, no build. Each slide is a `1280×720` `<section class="slide">`. The file scales itself to the window. The filled copy is [the cart-agent deck](/decks/cart-agent.html).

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

The first slide uses `h1` instead of `h2`. Classes already in the file: `.cols`, `.cols3`, `.card`, `.big` for the headline number, `table` with `.num` for right-aligned figures, `tr.hl` for the row to stand on, `.good` / `.bad` / `.warn`, and `svg.arch` for the two diagrams. Do not add a stylesheet block. Do not invent a new slide size.

Eleven slides, in this order. Speaker notes carry the caveat. The slide does not.

1. One sentence for the task, the valid-cart number, and the caveat in the same breath. Cost, calls, and what is not claimed yet sit beside the number.
2. The one metric, the cart checks and the question checks, the assumptions, and the non-goals.
3. The loop: request, agent, tools, and the two terminal tools. Three cards: grounding, cost logging, choices that are env vars.
4. The four buckets with counts, and the four harness self-tests. Say why each fake agent score proves something.
5. The results table: floor, baseline, the one change. One card for what holds. One card for what is not a claim yet.
6. Error analysis. A few rows of request, before, after. One root cause, not a list of patches.
7. Tradeoffs: chose, over, because, revisit if. Name one gap the metric does not catch.
8. How the work was split. What the review found before any paid call, and the process rules.
9. The production shape: online path, the model and the tools under it, the offline loop back into the eval. Number the tradeoffs.
10. Next work, ranked by value per hour, with a cost on each row.
11. Three open decisions. Each one is a real fork with a way to decide it.
