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

This post is the kit. It covers what the other machine needs, how Claude Code is opened, the order of the work, and the rules that keep the number honest. The cart agent at the end is one time I used it. The files are [hailyngx/trial-template](https://github.com/hailyngx/trial-template).

## The other machine

The kit assumes a Mac. Copy it with `cp -R` or `git clone`. A copy that skips hidden folders drops `.claude/`, and with it every skill and agent. After the copy, `ls .claude/skills` lists 9 and `ls .claude/agents` lists 4.

**uv, and a Python the SDK will accept.** System Python on this machine is 3.9. The SDK needs 3.10 or later. `setup.sh` asks uv for 3.13 and then only `.venv/bin/python` is used. Plain `python` and plain `pytest` are how a paid script gets imported by accident.

```bash
brew install uv
```

**The night before, about fifteen minutes.** Update the desktop app (Claude menu, Check for Updates) and the CLI (`claude update`). Sign in with the account for this work, or a personal one, not an employer account. `/status` shows which account is active. Save the API key to the Keychain, below, unless the day hands you one. Dry-run the kit on a throwaway copy and read every line: each one should be a check or an expected warning. Go easy on Claude that evening. Usage resets on a rolling five-hour window and a weekly one. Check `/usage` in the morning.

```bash
cp -R trial-template /tmp/t && cd /tmp/t && bash setup.sh
```

On the morning of the work, from the real copy:

```bash
git clone https://github.com/hailyngx/trial-template.git ~/trial
cd ~/trial
bash setup.sh --allowlist --hooks
```

`setup.sh` spends no money. It creates the venv, installs `anthropic`, `pytest`, and `ruff`, and then runs every free check: the kit tests, the scorer pin, the invariant tests, the skill and doc lint, and ruff. A failure stops setup. Fix the code or the doc. Do not weaken the test. It then proves the harness, ignores `.claude/worktrees/`, makes the first git commit if the folder is not already a repo, and checks the key without printing it. `--allowlist` writes `allowlist.example.json` into `.claude/settings.json`, so python, pytest, and git stop asking. That allows `python3 *`, which means any code. Fine in `~/trial` only. `--hooks` adds a Stop hook that runs the unit tests before a turn ends, and a status line with the model, context percent, and session cost. The status line needs `jq` (`brew install jq`). The hook runs unit tests only, never a paid eval. Both flags are optional. Leave them off and permissions stay as they were. They are committed with the first commit, so a worktree gets them too. `bash setup.sh --help` lists the flags. `bash setup.sh --venv-only` is what a new worktree runs first, because a worktree starts without `.venv`.

**The key is never printed, and it is never exported.** Paid commands get it at the start of the line. It does not go in a file, a log, `NOTES.md`, the chat, `~/.zshrc`, or `~/.zshenv`. An exported key makes Claude Code bill that key instead of the subscription, and `claude -p` does it without asking. `setup.sh` warns if it finds one. If the day hands you a key as an environment variable, use it for paid commands, and start Claude Code from a shell that does not have it.

```bash
security add-generic-password -U -a "$USER" -s anthropic-api-key -w
```

**The machine stays awake for a paid run.** Sleep pauses the monotonic clock, so the timeouts never fire and the calls die later as connection errors. For anything longer than a minute, run this in another terminal and leave it until the eval exits:

```bash
caffeinate -i
```

Write the problem into `PROMPT.md`. That file is not in the clone.

### Opening Claude Code

The session has to be opened on `~/trial`. A session with no folder runs in a scratch directory that is deleted with the session, and the skills do not load there.

In the desktop app: Code tab, then New (`Cmd+N`), then Local, then choose `~/trial`. Leave Worktree off for the main session. It owns `main` and does the merging. Mode is Accept edits. Model is Opus for kickoff and for the eval design. `/model` switches it later.

In a terminal, from a shell that does not have `ANTHROPIC_API_KEY` set:

```bash
cd ~/trial
claude
```

The first run opens a browser to log in. The account is Pro, Max, Ultra, Team, Enterprise, or Console. The free plan does not include Claude Code. Type `/` and the menu should include `/trial-kickoff` through `/present`, and `/slide-note`. If `/trial-kickoff` is missing, the session is not in the trial folder, or `.claude/` was lost in the copy.

Install, if `claude` is not already on the path. Open a new terminal after it finishes. The installer prints nothing while it downloads.

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor
```

### Lanes

Two or three at a time. Review is the bottleneck. Commit before a lane starts. A worktree begins at the last commit. Commit inside a worktree before archiving it. Archiving can drop uncommitted work.

- A scoped change, while the main session keeps planning: tell it to use the implementer, and give the eval command. The implementer is Sonnet, in its own worktree, and it reports a diff, an eval row, and a branch.
- A side task you steer: in the desktop app, `Cmd+N`, the same folder, Worktree on. The first message is `bash setup.sh --venv-only`, then the task. In a terminal, `claude -w <name>`, with the same first message.
- A background lane: `claude --agent implementer --bg --name <lane> "<task and the eval command>"`.
- A fork of the current conversation: `/subtask`. It inherits the whole context and costs more. Use it sparingly.
- A second opinion: `skeptic`, `triager`, or `crosscheck`. They are read-only, so they do not need a worktree.

Review the diff, then `git merge` the branch in the main session.

Enter while Claude is working sends a steer. It reads the message after the current step. Esc and the stop button interrupt immediately. To queue work, say not to stop, and what to do when the current step is done. Unrelated work is another lane.

`/usage` at lunch. Lanes run on Sonnet, and the main session can drop to Sonnet for a routine phase. `/compact` at the end of a long phase. `/clear` between phases is safe, because the state lives in `DESIGN.md`, `NOTES.md`, `results/RESULTS.md`, and `slides/story.jsonl`. Check what is in context with `/context`. Shift+Tab is plan mode, and it comes before anything big. After two corrections that do not land, `/clear` and write the prompt again with what you learned. Git commits are the checkpoints. `/rewind` covers Claude's file edits, not commands it ran in Bash. `/effort high` for the eval design and the error analysis. One hard turn can take `ultrathink`.

Seeing the lanes. `/agent-tracker` opens the Agents pane if that plugin is installed: each session's title, what it is doing, and your last message, refreshed every five seconds, with no token cost. The install, once, is `claude plugin marketplace add ~/projects/claude-mods` and `claude plugin install agent-tracker@local-mods --scope user`, then a new session or `/reload-plugins`. Without it, Option-click two sessions in the desktop sidebar, or run `claude agents` (Space peeks without attaching) and `claude logs <name>`. `/tasks` lists the background subagents in the current session.

If Claude Code asks to use an API key, or the bill is on the API, `ANTHROPIC_API_KEY` was set where the session started. `unset` it and start the session again. If a worktree says `.venv/bin/python` is missing, run `bash setup.sh --venv-only` there. If `git status` lists `.claude/worktrees/`, run `setup.sh` again so the ignore rule is present, and commit `.gitignore`.

## The order

`/trial-kickoff`, then `/build-eval`, `/baseline`, `/error-analysis`, `/iterate` about three times, `/freeze`, `/present`. `/slide-note` is not a phase. It logs anything worth telling, as you go, so that by the deck `python3 slides/deck.py` has already written most of it. `/paid-run` is the only way a command is allowed to spend money, and it runs only when it is typed. If twenty minutes pass with no progress, cut scope.

| When | Skill | Done when |
|---|---|---|
| 9:00 | `/trial-kickoff` | `DESIGN.md` is written, and the three questions are on the table |
| 9:30 | `/build-eval` | oracle 100, always-none 0, floor recorded |
| 10:15 | `/baseline` | a real baseline row exists before lunch |
| 12:30 | `/error-analysis` | a taxonomy and one hypothesis are in `NOTES.md` |
| 12:45 | `/iterate` | each change has a row and a keep or a revert |
| any | `/paid-run` | the cost was stated, the run is not `INVALID`, and it is logged |
| always | `/slide-note` | the deck can be rebuilt from the log |
| 3:30 | `/freeze` | tests pass, and the claim has been through the skeptic |
| 4:00 | `/present` | `slides/check.js` is clean, and every slide has notes |

Code freeze is 3:30 unless the problem says otherwise. A baseline number before lunch is not optional. About three changes fit before the freeze. After two changes that do not help, go back to error analysis instead of tuning the prompt again. Give every task a check: the command, and the output, not a claim that the tests passed. Write the important eval cases yourself, so the same model does not write both the tests and the code.

### Kickoff, and no code yet

Read `PROMPT.md` twice, and anything it points at. List every input, with its fields, its size, and what is missing. Write `DESIGN.md` to one page.

- The problem: who has it, and what good looks like. Three or four sentences.
- One metric, computable by code. The exact definition, which cases it applies to, and what a pass is. Cost, p95, and a quality judge can sit beside it. They are not the target.
- Assumptions, each one testable. Non-goals, named.
- Three questions whose answers change the design. Which error costs more. What counts as success on an ambiguous or impossible input. Whether the provided data represents the held-out set, and what the spend budget is.
- A plan through the freeze, with an exit criterion on every block.

Fill the specifics block at the top of `CLAUDE.md`: the problem in one line, the metric, the entry point, the budget, and the freeze time. Commit `Kickoff: design + metric`. Stop and show the page. Do not start building until told to go.

Call these out if they are true: the metric needs a model to compute, the given data has no negative cases, no budget is stated, or a pass is ambiguous.

### The eval, before the system

The number is only as good as the harness. `evals/cases.jsonl` is one JSON object per line: `id`, `bucket`, `input`, `expected`, and `why`. Start from every example that came with the problem, then write more until there are 30 to 50.

Buckets exist so the score can be split. `typical`. `hard` or `edge`, for a tight constraint, a boundary, or a trap that looks valid. `should_refuse` or `impossible`, where the right outcome is to ask or decline. `ambiguous`, where a fact is missing or the request contradicts itself. Negatives matter. If 40% of cases expect a refusal, a system that always refuses scores 40%, so the total is never reported alone.

If a label can be computed, by a solver or a constraint check, write the checker and prove every label. Hand labels go wrong. `.venv/bin/python evals/check_cases.py` has to pass.

`evals/scorer.py` is the metric. Deterministic checks first: correctness, schema, constraints, grounding. A fact or an id that the user sees has to come from a tool or a data source in that run. Each check returns true, false, or `None` when it does not apply, so it cannot pass for free. The return is `passed`, `score`, `checks`, and `failed`. One headline number.

Pin that meaning in `tests/test_scorer.py`. Replace the starter `KNOWN` examples with ones you write yourself, not the model that wrote the scorer. At least three correct outputs. At least three near-misses that must fail: one fact wrong, a constraint just over the limit, an ask when it should have answered, and the reverse. Each near-miss names the check that catches it. One case where a check does not apply, and that check is `None`, never true. `.venv/bin/python -m pytest -q tests/test_scorer.py` has to pass. The contract tests in that file also prove, on every case, that the oracle passes and an empty output fails.

If quality needs a judgment, tone or helpfulness or a fact inside free text, `src/judge.py` is a separate number. It asks yes or no, on Sonnet by default. Label about 20 outputs yourself, then `.venv/bin/python evals/calibrate_judge.py labels.jsonl`. Trust it only at kappa 0.6 or better. It is never the headline.

Prove the harness before any paid call. Oracle is 100. Always-none is 0. Crasher is 0, and every case is an error. Then add a floor to `evals/baselines.py`, rules or a regex, no model, and record it. That is the number the real system has to beat.

```bash
for s in oracle always_none crasher; do
  .venv/bin/python evals/run_eval.py --system evals.baselines:$s --no-record
done
.venv/bin/python evals/run_eval.py --system evals.baselines:floor --label "floor"
```

`.venv/bin/python -m pytest -q` is all green, then commit `Eval set + scorer`. Then `/slide-note eval`, with the case mix and the harness numbers. After this commit, cases and the scorer are not edited to move a number. A label that is genuinely wrong is fixed in the open: say so in `NOTES.md`, and re-run every row that will be compared.

### The baseline

The simplest shape that could work. One model call into structured output, using `structured()` from `src/llm.py` when the task is extraction or classification, so the JSON matches a schema and nothing is parsed by hand. Or, when tools are required, `examples/agent_example.py` copied into `src/system.py` with this problem's tools. Exactly two terminal tools, one for done and one for ask. `src/agent_loop.py` already nudges once when the model stops in prose, runs same-turn work tools before the terminal tool, keeps the spend on an error, and stops at the time budget. No router, no second model, no memory, and no retrieval yet. Each of those needs an error analysis that says the single loop cannot see enough.

The system prompt is static, so it caches. Per-request values go in the user message. The prompt states policy. It does not mention eval cases, and it does not recite the scorer. Model and effort come from `TRIAL_MODEL` and `TRIAL_EFFORT`.

Tests use the fake client in `tests/fakes.py`: the request shape, one path that works, one that fails. `.venv/bin/python -m pytest -q`, then commit. `/paid-run smoke` runs three cases and prints the usage. Read every output. The cost per case should be sane, and cache reads should be above zero after the first call when the system calls the model more than once. Then `/paid-run full` with a label like `baseline: claude-opus-5-5 medium`. Append the row to `NOTES.md`. `/slide-note` gets a `design` entry, with a `--flow` diagram, and a `result` entry with `--metric`. Then go to error analysis.

If most cases error, fix the plumbing. Errors are infrastructure until they are shown to be something else.

### Reading the failures

`.venv/bin/python evals/failures.py` groups the newest run by the check that failed, with the expected value, the output, and the tool trace. Add `--bucket` or a file path to narrow it. Skip a run that `results/RESULTS.md` marks `INVALID`. The triager can do this read-only, in parallel, and it comes back with one fix and the case ids that fix should flip.

Read every failure if there are 20 or fewer. Otherwise read 20, spread across buckets, and paste the real output rather than a paraphrase. Group them into two to five categories by root cause. "Treats ingredients as a meal" is a cause. "The servings check failed" is a symptom. Then say which kind it is: a bug in the plumbing, a policy the prompt never states, a thing the model cannot do, or a label problem. A label problem is reported. It is not quietly fixed.

Pick one change for the biggest fixable group, and name the cases it should flip, and what must not move. Write the taxonomy and that choice into `NOTES.md`. `/slide-note finding` logs the top category, with one or two `--example` rows.

### One change

State the change and the hypothesis in one line. Commit first. The implementer's worktree is cut from the last commit, so uncommitted work is invisible to it.

A one-line prompt change can be made directly. Anything larger goes to the implementer, with the change, the files, the constraint that `evals/` is frozen, and the eval command. At most two at once, and only on different files. Read the diff, then `git merge` the branch it names.

`pytest`, then `/paid-run full` with a label that says what changed. Compare with the previous row by case id:

```bash
.venv/bin/python evals/failures.py --diff <before>.jsonl <after>.jsonl
```

Keep or revert, and write why:

```text
HH:MM | change | score (per bucket), $/case, p95, errors | keep/revert | why
```

Then `/slide-note`. A kept change is a `decision` entry: chose, over, because, revisit. A revert is a `reversal`. Either way, a `result` entry carries the new number.

Before a number goes on a slide, the skeptic gets the claim in the form "X raised the score from A to B because Y." If the gain is under about 10 points, or it rests on one trial, `/paid-run confirm` runs three trials first. Once the quality holds, `evals/sweep.py --dry-run` prices a model and effort sweep, and the sweep itself goes through `/paid-run`. That is the tradeoff of the same score for less money.

### Freeze

Stop features. Revert anything half-done. If the best row is not three trials yet and the budget allows, confirm it. Otherwise the number is labeled "single run" everywhere it appears. The skeptic runs on the final claim, and the sentence that survives is the one that gets repeated. `crosscheck` is the second model family, at milestones only: the eval design, a merged change, or this final claim. What it says is a hypothesis until it is checked at a file and a line.

`pytest`. Then `git diff` of `evals/` from the eval commit, to show the scorer and the cases are unchanged, or that every change is explained in `NOTES.md`. The README has to be enough for someone else to rerun it: what it does, setup, eval, the results table, and the known holes. Write down one happy-path command and one interesting failure. `NOTES.md` gets a "what I would do next" list, ranked by value per hour, with a cost on each row. `/slide-note next` logs the top few, and two or three `question` entries for the open decisions. Commit `Freeze`, then `/present`.

### The deck

`/slide-note` is how the deck stays current. One entry per thing worth telling, and the title is a claim of about eight words. A number has to trace to a results file or a command, in `--evidence`. `--notes` is what to say, including the caveat. Rebuild with `python3 slides/deck.py`. `python3 slides/story.py list` and `drop` fix a bad entry. The HTML is not where numbers get edited.

```bash
python3 slides/story.py add result "Baseline reaches 81%" --metric "81%" --evidence results/<file>.jsonl -b "single run, n=40"
python3 slides/deck.py
python3 -m http.server -d slides 8765
```

The kinds are `design` (with `--flow`), `eval`, `result` (with `--metric`), `finding` (with `--example`), `decision`, `reversal`, `process`, `next` (with `--cost`), and `question`.

About eleven slides come out of that log, plus `DESIGN.md` and `results/RESULTS.md`. One claim per slide. A custom slide, such as the production diagram, is added in `slides/deck.py` with the helpers in `slides/build.py`: `node`, `group`, `edge`, `lab`, `figure`, `cards`. On a 1280×720 slide the body is at least 24px and nothing is under 16px. Type is not shrunk to fit. Blue is the thing being discussed. A red arrow is a failure path. Verbs go on the arrows, and labels do not touch them. Paste `slides/check.js` into the browser console, fix what it reports, then look at every slide.

The layouts those helpers draw are the template at the top of this page.

## Spending money

`/paid-run` takes `smoke`, `full "label"`, or `confirm "label"`. State the cost before the command: dollars per case from the last `results/smoke.jsonl`, times cases, times trials. If there is no smoke result yet, the mode is `smoke`. If the estimate is over about $5, or over 20% of the budget that is left, stop and ask.

```bash
ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python smoke.py

ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python evals/run_eval.py --system src.system:run --workers 4 --label "<what changed>"

ANTHROPIC_API_KEY="$(security find-generic-password -s anthropic-api-key -w)" \
  .venv/bin/python evals/run_eval.py --system src.system:run --trials 3 --workers 4 --label "<claim>"

.venv/bin/python evals/failures.py
.venv/bin/python evals/sweep.py --dry-run
```

One run, in the foreground. A second copy is not started while the first is still going. `INVALID` means more than 10% of rows failed with an infrastructure error. That score is not reported. A refusal, a turn limit, or a missing terminal tool is a real failure, and it counts. `--no-record` writes nothing, which is the flag for a debug run and for a skeptic who is re-measuring. With about 40 cases, under about five points is noise. A number that will be repeated needs `--trials 3` and the printed ±, or it is labeled a single run. The score is always shown per bucket.

Defaults, if the environment does not override them: `TRIAL_MODEL=claude-opus-5-5` and `TRIAL_EFFORT=medium`. Swapping either one is a rerun, not a patch. Effort defaults to medium. `/effort high` is for the eval design and the error analysis.

## The model

`src/llm.py` is the only file that imports the SDK. Every call logs tokens, cache reads, dollars, and latency. `structured()` is the one-call path to schema-valid JSON. An unknown model costs nothing until its prices are written in `PRICES`. The prices in the file are list prices. Check the console after the smoke run before a dollar amount goes on a slide.

On Opus 5.5 there is no `thinking` parameter. Sending `disabled` returns 400, because thinking is always on. There is no forced `tool_choice`. That is also a 400. Effort goes in `output_config`. There is no `temperature`.

A static system prompt plus `cache_control` set to `ephemeral` is what turns caching on. Per-request values stay in the user message. The assistant `content` is appended unchanged. All tool results go back in one user message. `refusal`, `max_tokens`, and `pause_turn` are handled, not ignored.

The contract the runner calls is `run(inp, ctx)`. It returns `output`, `usage` with `llm_calls` and `cost_usd`, and optionally `note` and `trace`. No file under `src/` reads `evals/`. The system never sees `expected` or `bucket`.

Those rules are tests now, and they are free. `tests/test_invariants.py` fails if the system reads labels, if any file other than `src/llm.py` imports the SDK, if a secret is on disk, or if a paid script runs on import. `tests/test_project.py` lints the skills, the agents, and the docs: every path a doc names has to exist, `/paid-run` stays user-only, and a reviewer cannot edit. It also runs ruff, which looks for bugs and syntax only, not style. `slides/` has to parse as Python 3.9, because that is the system Python that builds the deck. `.venv/bin/ruff check .` is the same lint on its own. If one of these fails, fix the code or the doc. Do not weaken the test.

## The four roles

The implementer is a Sonnet session in its own git worktree, capped at 60 turns. It gets one change and the eval command. If either is missing, it stops. It does not edit the eval set, the scorer, or the data that came with the problem. Review the diff, then merge. At most two at once, on different files.

The skeptic is an Opus session with read, search, and shell. It changes no files. It assumes the headline is wrong. Its verdict is HOLDS, HOLDS WITH CAVEATS, or DOES NOT HOLD, plus the one sentence that survives. It may re-run once, with `--no-record`, and only if variance is the open question. Run it before a number goes on a slide, and again at the freeze.

The triager is Sonnet and read-only. Right after a run with failures, it returns a root-cause table and one fix, with the cases that fix should flip. It can run while the main session keeps working.

`crosscheck` is Sonnet driving the Codex CLI, read-only, and it falls back to a fresh-context review if Codex is not there. Use it at milestones, not on every edit. A finding counts only after it is checked at a file and a line. Tell a reviewer to look at correctness, and to skip style.

## One run of it

The cart agent is the project this loop was run on. A customer describes a meal. The agent returns one store's cart, or it asks one question. The metric is valid-cart rate. The code is [hailyngx/cart-agent](https://github.com/hailyngx/cart-agent). The deck is the third one at the top of this page.

The harness, before any model number, scored a label-reading cheater at 100, an always-clarify policy at 40, a system that invented an id at 0, and a keyword floor at 45. Always-clarify landing on 40 is the share of cases where a question is the right outcome.

One run of 40, not yet three trials. The baseline was 85% (typical 100, tight 70, impossible 62, ambiguous 100), at $0.057 a task, 4.1 calls, p95 16s. One sentence, that a meal is ready-to-eat mains and ingredients are allowed only when the customer asked to cook, scored 97.5% (100 / 90 / 100 / 100), at $0.049, 3.7 calls, p95 12s. It fixed five cases and broke none. A sign test on that is about p=0.06. The skeptic's verdict was HOLDS WITH CAVEATS. It becomes a claim after three trials, not before.

The six baseline misses were one cause. Dinner was filled with ingredients or snacks, and requests that could not be met were quietly rewritten into a different meal. The cases that sentence might get wrong are still open: breakfast, a request for ingredients, and groceries for a week. A party request is open too, because "party" was never defined as mains, and the label does not get edited to make the sentence pass.

Three bugs the kit now refuses, because none of them show up in a happy path: a missing terminal tool was scored as a successful refusal, items added in the same turn as the terminal tool were dropped, and calls that outlived the runner kept spending money that was not in the row.
