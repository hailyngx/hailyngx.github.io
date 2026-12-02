---
title: "How I Set Up an Agent Eval Before I Trust the Score"
description: "What has to be on a cold machine before an agent's score means anything: the kit, the order of the day, and the rules. A cart agent is one run of it."
pubDate: 2026-12-01
tags:
  - notes
---

Template

<iframe class="deck" src="/decks/slide-template.html" title="Deep-dive slide template"></iframe>

Readout

<iframe class="deck" src="/decks/template.html" title="Readout deck"></iframe>

Cart agent

<iframe class="deck" src="/decks/cart-agent.html" title="Cart agent deck"></iframe>

A tool-calling agent will look finished before a change has been shown to help. It can refuse every hard case and still post a decent average. It can name an item it never looked up. The easiest way to move the number is to edit the test. I keep a kit I can copy onto a machine that has never seen the problem. The kit spends nothing until I ask it to, and the score is computed by code that is frozen before the first paid call.

On a cart-building agent, one sentence in the prompt moved the score from 85% to 97.5% on 40 cases, at about $0.05 and four calls a task. That was a single run. It is not a claim yet.

This post is the kit. It covers what the other machine needs, the order of the work, and the rules that keep the number honest. The cart agent at the end is one time I used it. The files are [hailyngx/trial-template](https://github.com/hailyngx/trial-template).

## The other machine

The kit assumes a Mac. Three things have to be there before `setup.sh` is worth running. Claude Code is set up after the clone, because the session has to start inside the kit.

**uv, and a Python the SDK will accept.** System Python on this machine is 3.9. The SDK needs 3.10 or later. `setup.sh` asks uv for 3.13 and then only `.venv/bin/python` is used. Plain `python` and plain `pytest` are how a paid script gets imported by accident.

```bash
brew install uv
```

**A key that is never printed.** Either `ANTHROPIC_API_KEY` is already in the environment for one command, or the Keychain has an item named `anthropic-api-key`. Paid commands get it at the start of the line. It does not go in a file, a log, `NOTES.md`, the chat, or the shell profile. An exported key makes Claude Code offer to skip its own login and bill that key for the session.

```bash
security add-generic-password -s anthropic-api-key -a "$USER" -w
```

**The machine stays awake for a paid run.** Sleep pauses the monotonic clock, so the timeouts never fire and the calls die later as connection errors. That looks like an agent failure if you only read the score. For anything longer than a minute, run this in another terminal and leave it until the eval exits:

```bash
caffeinate -i
```

Then:

```bash
git clone https://github.com/hailyngx/trial-template.git ~/trial
cd ~/trial
bash setup.sh
```

`setup.sh` spends no money. It creates the venv, installs `anthropic` and `pytest`, runs the kit tests on a fake client, proves the harness, makes the first git commit if the folder is not already a repo, and checks that a key exists and that `api.anthropic.com` answers. It does not print the key.

Write the problem into `PROMPT.md`. That file is not in the clone.

### Claude Code

Claude Code is the session that drives the day. The key on a paid command is what the system under test spends. They are not the same login. Install Claude Code before the first session, then open a new terminal so `claude` is on the path. The installer prints nothing while it downloads.

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor
```

`claude --version` prints a version and `(Claude Code)`. `claude doctor` checks the install and the settings files without starting a session. The account has to be Pro, Max, Ultra, Team, Enterprise, or a Console account. The free plan does not include Claude Code. Use the account for this work, or a personal one. Not an employer account. Start with a fresh usage window.

Start the session from the kit directory, after `setup.sh`, and from a shell that does not have `ANTHROPIC_API_KEY` exported:

```bash
cd ~/trial
claude
```

The first run opens a browser to log in. A session started anywhere else does not see this project's `.claude/skills` or `.claude/agents`. From `~/trial` it reads `CLAUDE.md` on its own. The skills are `/trial-kickoff`, `/build-eval`, `/baseline`, `/error-analysis`, `/iterate`, `/freeze`, `/present`, and `/paid-run`. `/paid-run` does not run unless you type it. The agents are the implementer, on Sonnet, and the skeptic, on Opus.

The default asks before each command. To be asked less, put the allowlist on this project only, then pick Accept edits in the mode picker. If `~/trial/.claude/settings.json` does not exist yet, the example is the whole file:

```bash
cp allowlist.example.json .claude/settings.json
```

If that file already exists, add the example's `allow` and `deny` entries to its `permissions`. The allow list is python, uv, the git commands the day uses, and `ls`, `head`, `tail`, `wc`. `git push` and `rm -rf` are denied, and so is reading `.env`. Allowing `python3 *` lets any code run. That is acceptable in `~/trial`. It is not acceptable in the home directory, so this file does not go in `~/.claude/settings.json`.

Then, in that session:

```text
/trial-kickoff
```

## The order

Eight skills. Seven of them are the day, in this order. `/paid-run` is not a phase. It is the only way a command is allowed to spend money, and it runs only when it is typed. If twenty minutes pass with no progress, cut scope. Do not push harder on the same approach.

| When | Skill | Done when |
|---|---|---|
| 9:00 | `/trial-kickoff` | `DESIGN.md` is written, and the three questions are on the table |
| 9:30 | `/build-eval` | oracle 100, always-none 0, floor recorded |
| 10:15 | `/baseline` | a real baseline row exists before lunch |
| 12:30 | `/error-analysis` | a taxonomy and one hypothesis are in `NOTES.md` |
| 12:45 | `/iterate` | each change has a row and a keep or a revert |
| any | `/paid-run` | the cost was stated, the run is not `INVALID`, and it is logged |
| 3:30 | `/freeze` | tests pass, and the claim has been through the skeptic |
| 4:00 | `/present` | `slides/check.js` is clean, and every slide has notes |

Code freeze is 3:30 unless the problem says otherwise. A baseline number before lunch is not optional. About three changes fit before the freeze. After two changes that do not help, go back to error analysis instead of tuning the prompt again.

### Kickoff, and no code yet

Read `PROMPT.md` twice, and anything it points at. List every input, with its fields, its size, and what is missing. Write `DESIGN.md` to one page.

- The problem: who has it, and what good looks like. Three or four sentences.
- One metric, computable by code. The exact definition, which cases it applies to, and what a pass is. Cost, p95, and a quality judge can sit beside it. They are not the target.
- Assumptions, each one testable. Non-goals, named.
- Risks and guardrails, in three or four lines. Which text the model reads that a third party could have written. Which actions it can take, and which of those a person has to confirm. What private data it can see. The worst plausible failure, and the check that catches it. Untrusted input, actions, and private data together are the dangerous combination, so the page says how the design keeps them apart.
- Three questions whose answers change the design. Which error costs more. What counts as success on an ambiguous or impossible input. Whether the provided data represents the held-out set, and what the spend budget is.
- A plan through the freeze, with an exit criterion on every block.

Fill the specifics block at the top of `CLAUDE.md`: the problem in one line, the metric, the entry point, the budget, and the freeze time. Commit `Kickoff: design + metric`. Stop and show the page. Do not start building until told to go.

Call these out if they are true: the metric needs a model to compute, the given data has no negative cases, no budget is stated, or a pass is ambiguous.

### The eval, before the system

The number is only as good as the harness. `evals/cases.jsonl` is one JSON object per line: `id`, `bucket`, `input`, `expected`, and `why`. Start from every example that came with the problem, then write more until there are 30 to 50.

Buckets exist so the score can be split. `typical`. `hard` or `edge`, for a tight constraint, a boundary, or a trap that looks valid. `should_refuse` or `impossible`, where the right outcome is to ask or decline. `ambiguous`, where a fact is missing or the request contradicts itself. Negatives matter. If 40% of cases expect a refusal, a system that always refuses scores 40%, so the total is never reported alone.

If a label can be computed, by a solver or a constraint check, write the checker and prove every label. Hand labels go wrong. `.venv/bin/python evals/check_cases.py` has to pass.

`evals/scorer.py` is the metric. Deterministic checks first: correctness, schema, constraints, grounding. A fact or an id that the user sees has to come from a tool or a data source in that run. Each check returns true, false, or `None` when it does not apply, so it cannot pass for free. The return is `passed`, `score`, `checks`, and `failed`. One headline number. If quality needs a judgment, an LLM judge is a second number, calibrated on about 20 cases labeled by hand. It is never the headline.

Prove the harness before any paid call. Oracle is 100. Always-none is 0. Crasher is 0, and every case is an error. Then add a floor to `evals/baselines.py`, rules or a regex, no model, and record it. That is the number the real system has to beat.

```bash
for s in oracle always_none crasher; do
  .venv/bin/python evals/run_eval.py --system evals.baselines:$s --no-record
done
.venv/bin/python evals/run_eval.py --system evals.baselines:floor --label "floor"
```

Commit `Eval set + scorer`. After this commit, cases and the scorer are not edited to move a number. A label that is genuinely wrong is fixed in the open: say so in `NOTES.md`, and re-run every row that will be compared.

### The baseline

The simplest shape that could work. One model call into a structured output, or, when tools are required, `examples/agent_example.py` copied into `src/system.py` with this problem's tools. Exactly two terminal tools, one for done and one for ask. `src/agent_loop.py` already nudges once when the model stops in prose, runs same-turn work tools before the terminal tool, keeps the spend on an error, and stops at the time budget. A tool result sent back to the model is capped at 6000 characters. The trace marks a cut as `truncated`. If that shows up, the tool should return less. Do not raise the cap. A bad argument comes back as an error the model can read and fix. No router, no second model, no memory, and no retrieval yet. Each of those needs an error analysis that says the single loop cannot see enough.

Tools stay few. Wrap the API this problem actually needs, rather than exposing every endpoint. Each description says when to use the tool, gives one or two example calls, and says what comes back, including the empty case. An example fixes a wrong parameter better than another sentence of prose. Results are short: ids and the fields the model needs, not the whole record.

The system prompt is static, so it caches. Per-request values go in the user message. The prompt states policy. It does not mention eval cases, and it does not recite the scorer. Model and effort come from `TRIAL_MODEL` and `TRIAL_EFFORT`.

Tests use the fake client in `tests/fakes.py`: the request shape, one path that works, one that fails. `.venv/bin/python -m pytest -q`, then commit. `/paid-run smoke` runs three cases and prints the usage. Read every output. The cost per case should be sane, and cache reads should be above zero after the first call when the system calls the model more than once. Then `/paid-run full` with a label like `baseline: claude-opus-5-5 medium`. Append the row to `NOTES.md` and go to error analysis.

If most cases error, fix the plumbing. Errors are infrastructure until they are shown to be something else.

### Reading the failures

Load the newest `results/*.jsonl` whose row in `results/RESULTS.md` is not `INVALID`. For each failure, read the input, the output, the expected value, which checks failed, the note, the error, and the trace. Read every failure if there are 20 or fewer. Otherwise read 20, spread across buckets, and paste the real output rather than a paraphrase.

Group them into two to five categories by root cause. "Treats ingredients as a meal" is a cause. "The servings check failed" is a symptom. Counts, and one or two case ids, per category. Then say which kind it is: a bug in the plumbing, a policy the prompt never states, a thing the model cannot do, or a label problem. A label problem is reported. It is not quietly fixed.

Pick one change for the biggest fixable group, and name the cases it should flip, and what must not move. Write the taxonomy and that choice into `NOTES.md`.

### One change

State the change and the hypothesis in one line. Commit first. The implementer's worktree is cut from the last commit, so uncommitted work is invisible to it.

A one-line prompt change can be made directly. Anything larger goes to the implementer, with the change, the files, the constraint that `evals/` is frozen, and the eval command. At most two at once, and only on different files. Read the diff, then `git merge` the branch it names.

`pytest`, then `/paid-run full` with a label that says what changed. Compare with the previous row by case id. Keep or revert, and write why:

```text
HH:MM | change | score (per bucket), $/case, p95, errors | keep/revert | why
```

`NOTES.md` starts with a regression line. When a change is kept, the ids it fixed go on that line. Before any later change is kept, those ids still have to pass. `--ids` with `--no-record` is the quick check. Breaking one means revert, unless the trade is written down. A case that only passes some of the trials does not go on the list until it passes all of them.

```text
REGRESSION: <ids fixed by kept changes>
```

Before a number goes on a slide, the skeptic gets the claim in the form "X raised the score from A to B because Y." If the gain is under about 10 points, or it rests on one trial, `/paid-run confirm` runs three trials first.

### Freeze

Stop features. Revert anything half-done. If the best row is not three trials yet and the budget allows, confirm it. Otherwise the number is labeled "single run" everywhere it appears. The skeptic runs on the final claim, and the sentence that survives is the one that gets repeated.

`pytest`. Then `git diff` of `evals/` from the eval commit, to show the scorer and the cases are unchanged, or that every change is explained in `NOTES.md`. The README has to be enough for someone else to rerun it: what it does, setup, eval, the results table, and the known holes. Write down one happy-path command and one interesting failure. `NOTES.md` gets a "what I would do next" list, ranked by value per hour, with a cost on each row. Commit `Freeze`, then `/present`.

### The deck

About eleven slides. One claim per slide, and the title is the claim, short enough to sit on one line. Every figure traces to a row in `results/RESULTS.md` or a line in `NOTES.md`. Nothing is invented.

1. The result in one number, with the caveat.
2. The problem and the one metric, plus assumptions and non-goals.
3. What was built, as text beside a figure.
4. How it was evaluated: the buckets, and the harness self-tests.
5. The results table: floor, baseline, then each change, with the score, the buckets, dollars per case, and p95.
6. The error analysis, baseline against after.
7. Tradeoffs: chose, over, because, revisit if.
8. How the work was split, including what was caught before any money was spent.
9. What would run for real, as a diagram plus three or four numbered tradeoffs. This is where the guardrails from `DESIGN.md` go: what is untrusted, and what a person has to confirm.
10. Next work, ranked by value per hour, with a cost. Two or three of these come from the list below, each with the trigger that would justify building it.
11. Three open decisions, each with a way to decide it.

These are not built today, on purpose. Each one is said as "not built, because of what the day showed; I would add it when the trigger is true, and I would measure it by the metric." None of them is claimed to be needed without a trigger.

- Memory across sessions, once people repeat themselves and personalization is a stated goal. The check is that repeat requests drop, and that nothing leaks across users.
- Context compaction, once long loops get more expensive or worse as they grow. Quality and dollars per task should stay flat as the turn count grows.
- Tool search, once there are more than about 15 to 20 tools, or the tool definitions dominate the input tokens. Input tokens per call should drop without worse tool choice.
- Decision traces, once a choice needs review or an audit. A reviewer should be able to answer why it did something from the log alone.
- Online eval, once real users exist and the live requests drift from the case set. The live score should track the offline score, and new failure types should land back in the cases.

The trace already written to `results/*.jsonl` is the start of the last two.

Copy `slides/build.py` to `slides/deck.py`. Keep the CSS, the helpers, and the script. Set the output to `slides/deck.html` and run `python3 slides/deck.py`. On a 1280×720 slide the body is at least 24px and nothing is under 16px. Type is not shrunk to fit. Cut words, or split the slide. Diagrams use `node`, `group`, `edge`, and `lab`. Blue is the thing being discussed. Grey is external. Green is a success or an end state. Yellow is in progress. Red is a failure or a fallback. A solid arrow is a call. A dashed arrow is async or optional. A red arrow is a failure path. Verbs go on the arrows, and labels do not touch them.

Speaker notes on every slide say what to say, and which caveat to raise. Serve the folder and paste `slides/check.js` into the browser console. Fix what it reports, then look at every slide.

```bash
python3 slides/deck.py
python3 -m http.server -d slides 8765
```

The layouts are the template at the top of this page.

## Spending money

`/paid-run` takes `smoke`, `full "label"`, or `confirm "label"`. State the cost before the command: dollars per case from the last `results/smoke.jsonl`, times cases, times trials. If there is no smoke result yet, the mode is `smoke`. If the estimate is over about $5, or over 20% of the budget that is left, stop and ask.

The key is prefixed on the command and never echoed.

```bash
ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python smoke.py

ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python evals/run_eval.py --system src.system:run --workers 4 --label "<what changed>"

ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python evals/run_eval.py --system src.system:run --trials 3 --workers 4 --label "<claim>"

ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python evals/run_eval.py --system src.system:run --ids c01 c02 --no-record
```

One run, in the foreground. A second copy is not started while the first is still going. `INVALID` means more than 10% of rows failed with an infrastructure error: connection, timeout, overloaded, rate limit, internal server. That score is not reported. Fix the cause and re-run. A refusal, a turn limit, or a missing terminal tool is a real failure, and it counts. Compare the logged dollars with the estimate. Append the `NOTES.md` line, and commit `RESULTS.md` and `NOTES.md`.

`--no-record` writes neither a jsonl nor a table row. That is the flag for a debug run and for a skeptic who is re-measuring. With about 40 cases, under about five points is noise. A number that will be repeated needs `--trials 3` and the printed ±, or it is labeled a single run. The score is always shown per bucket.

On a three-trial run the mean is not the reliability number. The runner also prints the share of cases that pass all three trials, the share that pass at least one, and the flaky ids. A case that passes two times out of three is a coin flip, and the mean hides it. The `RESULTS.md` cell carries the ± and the all-three rate, so a table started earlier in the day stays aligned.

Defaults, if the environment does not override them: `TRIAL_MODEL=claude-opus-5-5` and `TRIAL_EFFORT=medium`. Swapping either one is a rerun, not a patch.

## The model

`src/llm.py` is the only file that imports the SDK. Every call logs tokens, cache reads, dollars, and latency. An unknown model costs nothing until its prices are written in `PRICES`, which is the reminder to write them down before quoting a dollar figure. The prices in the file are list prices. Check the console after the smoke run before a dollar amount goes on a slide. The cache-write price is an assumption, 1.25× input for a five-minute cache.

On Opus 5.5 there is no `thinking` parameter. Sending `disabled` returns 400, because thinking is always on. There is no forced `tool_choice`. That is also a 400. Effort goes in `output_config`. There is no `temperature`.

A static system prompt plus `cache_control` set to `ephemeral` is what turns caching on. Per-request values stay in the user message. The assistant `content` is appended unchanged. All tool results go back in one user message. `refusal`, `max_tokens`, and `pause_turn` are handled, not ignored.

The contract the runner calls is `run(inp, ctx)`. It returns `output`, `usage` with `llm_calls` and `cost_usd`, and optionally `note` and `trace`. The artifact that gets scored is the output of that contract, not a sentence read generously. No file under `src/` reads `evals/`. The system never sees `expected` or `bucket`.

## The two roles

The implementer is a Sonnet session in its own git worktree, capped at 60 turns. It gets one change and the eval command. If either is missing, it stops. It does not edit the eval set, the scorer, or the data that came with the problem. It returns the diff, the eval row, and the branch name. Review the diff, then merge. The file is `.claude/agents/implementer.md`.

The skeptic is an Opus session with read, search, and shell. It changes no files. It assumes the headline is wrong, and it looks for leakage, for a prompt that only works on the eval set, for a cherry-picked run, for a gain inside the noise, for a score that rose because the system took the easy outcome more often, for an edit to the harness, and for a quality win that hid a worse bill. Its verdict is HOLDS, HOLDS WITH CAVEATS, or DOES NOT HOLD, plus the one sentence that survives. It may re-run once, with `--no-record`, and only if variance is the open question. The file is `.claude/agents/skeptic.md`.

## One run of it

The cart agent is the project this loop was run on. A customer describes a meal. The agent returns one store's cart, or it asks one question. The metric is valid-cart rate. The code is [hailyngx/cart-agent](https://github.com/hailyngx/cart-agent). The deck is the third one at the top of this page.

The harness, before any model number, scored a label-reading cheater at 100, an always-clarify policy at 40, a system that invented an id at 0, and a keyword floor at 45. Always-clarify landing on 40 is the share of cases where a question is the right outcome.

One run of 40, not yet three trials. The baseline was 85% (typical 100, tight 70, impossible 62, ambiguous 100), at $0.057 a task, 4.1 calls, p95 16s. One sentence, that a meal is ready-to-eat mains and ingredients are allowed only when the customer asked to cook, scored 97.5% (100 / 90 / 100 / 100), at $0.049, 3.7 calls, p95 12s. It fixed five cases and broke none. A sign test on that is about p=0.06. The skeptic's verdict was HOLDS WITH CAVEATS. It becomes a claim after three trials, not before.

The six baseline misses were one cause. Dinner was filled with ingredients or snacks, and requests that could not be met were quietly rewritten into a different meal. The cases that sentence might get wrong are still open: breakfast, a request for ingredients, and groceries for a week. A party request is open too, because "party" was never defined as mains, and the label does not get edited to make the sentence pass.

Three bugs the kit now refuses, because none of them show up in a happy path: a missing terminal tool was scored as a successful refusal, items added in the same turn as the terminal tool were dropped, and calls that outlived the runner kept spending money that was not in the row.
