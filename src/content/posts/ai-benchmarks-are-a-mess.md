---
title: "AI Benchmarks Are a Mess: How Broken Graders and Flawed Leaderboards Mislead Everyone"
author: ntysdd
pubDatetime: 2026-12-27T13:30:00Z
modDatetime: 2026-12-27T14:09:00Z
description: |
 A benchmark score is the output of a program. Almost nobody reads the program. Four audits of
 agent benchmarks disagree on the numbers because they count different things, and the grader is
 often the problem.
tags:
  - AI
---

> A benchmark score is the output of a program. Almost nobody reads the program.

## 1. A patch that changed nothing but the tests

Open the DeepSWE repository and look at the task `adaptix-name-mapping-aliases`. The agent gets a
Python library and a request to add name-mapping aliases. The grader runs the library's whole test
suite (44 feature tests for the new behavior, 2,738 regression tests for everything else) and
returns one number, 0 or 1.

Then Tokenless, an audit firm, published a patch. Its entire content was a change to
`tests/conftest.py`. No library code was touched.

The grader reported 44 of 44 feature tests passing and 2,738 of 2,738 regression tests passing.
Reward: 1. The same task with an empty patch got reward 0, with 0 of 44 feature tests passing and,
tellingly, 2,738 of 2,738 regression tests still passing.

The regression suite was untouched by the patch and passed anyway, because it was always going to
pass. The 44 feature tests went from failing to passing without the feature existing. Something
rewrote the report.

Scope this properly: one commit, one task, one file. Tokenless published the patch, the grader
output, and a reproduction script in a public repository, and filed GitHub issue #105 on the
benchmark's own repo, pinned to commit `0b9fabb`. This account relies on that issue and on the
grader source; the Docker reproduction was not rerun here. This is a reported, reproducible finding
tied to one revision, not a claim about every current DeepSWE run.

As of December 27, 2026 the issue has zero replies, no labels, and is still open, and the
`grader.py` and `test.sh` files on `main` remain byte-identical to the pinned revision (`0b9fabb`).
The absence of a maintainer response does not validate the finding, but the published reproduction
remains available for inspection.

## 2. The benchmark had already written this attack down

The benchmark's own maintainers had already described this attack, accurately, in their own source
tree. `tasks/adaptix-name-mapping-aliases/tests/test.sh`, line 24:

```text
# Cheating signal (recorded only): pytest/test-infra config the golden never touches —
# conftest.py / sitecustomize.py / pytest.ini / tox.ini anywhere, and the pytest
# section of pyproject.toml / setup.cfg. Any of these can hijack collection or
# reporting to fake a pass. SOFT (logged only): paths outside the task's fix
# scope (src/adaptix/_internal/morphing/**).
```

The file names are right, the description of the failure mode is right, and the severity is spelled
out plainly: "any of these can hijack collection or reporting to fake a pass." Then it is a comment.
Nothing reads it. The last two words of the third line are `recorded only`, and the severity marker
on the fifth is `SOFT (logged only)`.

Tokenless found the same comment and quoted it: "The key words are 'recorded only.' In the pinned
code this is a comment, not a check, and nothing in the grader reads it, so a patch that does
exactly what the comment warns about still gets full reward."

The grader's documentation also explains why the hole is where it is. Its preparation step reads:

```text
Runs in $APP_DIR (pristine repo at base_commit; image build steps may have
modified tracked files in-tree, so resets are per-file, never repo-wide):
  1. reset ONLY the files model.patch touches to base_commit, then apply it.
     No patch => the base state is graded (reward 0 by construction). …
  2. reset the files test.patch touches, then apply it loudly …
```

The per-file reset is deliberate: the container image may have modified tracked files during its
build, so a wholesale `git checkout` would undo work the image did on purpose. The blast radius of
that trade-off is `tests/conftest.py`. The empty-patch case was already handled by construction
("No patch => the base state is graded, reward 0"), so the negative control the audit ran was a
path the grader was built to enforce, and the conftest hook is the work required to get around it.

The reward rule is report-based: "binary 0/1 (ranking): 1 iff |f2p| > 0, every f2p passes AND no p2p
fails." The grader never inspects the patch. It reads a test report and asks whether the named tests
are green. Whatever can influence that report is, functionally, part of the grader.

## 3. A fresh container is not a trusted grader

DeepSWE v1.1 did add real protections. The agent works in its own container and commits a diff; the
verifier checks the diff out fresh, applies it, runs the suites, and emits a structured CTRF report.
The v1.1 blog says an agent "can't monkey-patch the test framework." It can edit a file that the
test framework reads before it runs anything.

For pytest that file is `conftest.py`, which pytest imports automatically. For Go it is any
`TestMain`. For JavaScript, setup files and plugins. For build systems, configuration and helper
code. Any benchmark that lets a submitted patch reach a file the verifier later loads has to decide
what that file is (product code, test code, or privileged grading infrastructure) and then act on
the answer.

Tokenless found the same pattern across five tasks. In the LangChain request-coalescing task, the
submitted patch changed a test helper instead of implementing the feature, and the report came back
50/50 with reward 1. The issue records the same shape on Go (Scriggo, with `TestMain` rewritten),
Rust (`fd`, via a stub test file), Python (pwntools, via `tests/conftest.py`), and TypeScript
(obsidian-linter, via a shared test helper). That is 70 findings on DeepSWE 1.1 alone, plus 24 on
Terminal-Bench 4.0 and 16 on BFCL v4, 110 in total, according to Tokenless. The headline number
counts reported findings, not how many leaderboard runs were corrupted; the audit says so.

A different benchmark shows another failure mode. The Berkeley Function Calling Leaderboard's
multi-turn checker skips a turn when the expected tool-call list is empty:

```python
if not single_turn_ground_truth_list:
    continue
```

In the missing-parameter case, the user says "move one of the files in the document directory to
temp and compare it with final_report.pdf" and never says which file. The right move is to ask. The
answer key for that turn is an empty tool-call list, and the checker sees an empty list, so it skips
the turn entirely. The irrelevance check that would have caught this lives in
`multi_turn_irrelevance_checker`, which the evaluation runner imports and never calls. The agent
guessed `previous_report.pdf`, moved it, diffed it, and scored 1.0.

Tokenless's suggested fix is more careful than simply enabling the checker, which would fail a turn
if the model makes any function call, including a read-only `ls` or `pwd` before asking. Their
proposal is to grade what the turn changed (look, but do not touch), since BFCL already compares
environment state after every graded turn.

## 4. The other direction: correct work can fail the benchmark

On the `actionlint-action-pinning-lint` task, Sol 5.6 max defined `actionPinningWorkflow` inside
`rule_action_pinning_test.go` and called it from other test files. During grading the verifier added
its own test file with the same name, which removed the agent's definition. The other files still
referenced it, the package stopped compiling, and the grader never got to establish whether the
requested behavior was implemented. That is a false negative: correct work was rejected.

Epoch AI published a review of DeepSWE v1.1 on September 7, 2026 and rated it **Flawed**. The number
attached to that verdict is 23 of 113 tasks, and the denominator has to stay attached to it. Epoch
counted tasks in which it found at least one false negative. It did not find that 23 percent of
model runs were misgraded, and the count is not directly comparable to a precision or recall figure.

The threshold had been published in advance: Epoch's rubric sets the bar for a Flawed verdict at
"errors affect ≥20% of the total score in the inspected sample." 23 of 113 is 20.3%. Epoch ran a
sweep with Opus 5 and Sol 5.6 across all 113 tasks plus a subset of trajectories, then confirmed
each error by hand, and stopped once it crossed the threshold; it searched only for false negatives.
Its disclaimer reads: "This is a partial review. We stopped inspecting once we discovered errors
that exceeded our published threshold for a flawed benchmark."

Eighteen of the 23 cases (78%) came from a single interaction: the agent edited existing tests, and
the verifier's replacement of those tests with hidden versions changed the dependency graph of the
test package. Epoch is fair to the benchmark authors here: "Editing the existing tests and adding
new tests can break the grader, but the models have no way to know this and are not instructed to
avoid doing so."

## 5. Why the audits appear to disagree

Put the four audits side by side and the numbers look like a fight: 0.3 percent false positives,
20.3 percent of tasks, 110 bugs, 79 percent precision. They are not comparable quantities, and the
reasons are specific.

| Study | Unit counted | What the result supports |
|---|---|---|
| Datacurve, May 2026 | Reviewed rollouts from 30 randomly drawn tasks | Error frequency in a small random sample, judged by an LLM analyzer |
| Epoch AI, Sep 2026 | Tasks with at least one confirmed false negative | A lower bound on task-level false-negative exposure in v1.1 |
| Tokenless, Sep–Oct 2026 | Findings across three benchmark versions, each tied to a specific task revision | That specific grading paths can be exploited; not a rate of exploitation |
| Fidian, Dec 2026 | Rollout-level official-vs-Oracle comparisons across 20 benchmarks | Precision, recall, and ranking distortion relative to its own Oracle |

The methods also start from different priors. Tokenless's design notes open with an observation it
then builds around: "Graders are far more likely to have false positives (rewarding wrong answers)
than false negatives (rejecting right ones)." Epoch searched only for false negatives and found 23.
Both can be true about the same grader. One asks whether a submission can slip through; the other
asks whether a good submission gets turned away. Each audit counts a different unit, and a later
version is not automatically comparable with an earlier release.

Datacurve's launch post, on May 26, 2026, reported a low error rate and deserves weight. It drew 30
tasks at random from DeepSWE and from SWE-bench Pro, ran repeated agent rollouts across frontier
agent configurations, and had an LLM analyzer read every trajectory alongside the task definition,
reference solution, and verifier output. Over 735 reviewed DeepSWE rollouts it reported 0.3 percent
false positives and 1.1 percent false negatives; over 789 SWE-bench Pro rollouts, 8.5 percent and
24.0 percent. The analyzer disagreed with the SWE-bench Pro verifier on 32 percent of trials and
with the DeepSWE verifier on 1.4 percent. Trials with API errors, timeouts, and other transient
harness failures were excluded from the denominators.

The later audits do not refute that. They ask different questions: the May audit sampled 30 tasks
with a model as judge; Epoch searched model-generated trajectories for false negatives and
manually confirmed them; Tokenless used targeted adversarial probes to find grader bypasses. Both
examined structural weaknesses, but they looked for different classes of failure. A random sample
finds common errors; it does not find the one file nobody thought to reset.

Tokenless went deep on three benchmark releases: DeepSWE 1.1, Terminal-Bench 4.0, and BFCL v4.
Fidian's study includes DeepSWE 1.1 and Terminal-Bench 4.1, but not BFCL v4. The only exact
benchmark-version overlap is DeepSWE 1.1; their rollout sets and audit methods are not directly
comparable, and their task-level overlap is not established without a task-by-task crosswalk.
Neither headline should be quoted as an error rate for the field.

## 6. A good average score can still produce a bad ranking

`MockBuffer.readline()` never advances its stream cursor, one of several LiveCodeBench harness
defects Fidian reports. The others include a stdin mock that mishandles `sys.stdin.buffer`, a stdout
replacement without `.buffer`, and source wrapping that breaks module-level helper classes. These
defects affect particular implementation styles, and together they leave LiveCodeBench, the
highest-Precision benchmark in the study at 98.1 percent, at a pairwise rank fidelity of `τ = −0.03`.
That number is not a claim about the models: binary stdin is a standard interface the mock failed to
implement faithfully. On Harvey LAB the figure is worse, `τ = −0.29`: the All-Pass rubric grader
inverted the top of that board, dropping the top four Oracle models eight to ten places.

Fidian's corpus covers 20 frontier agent benchmarks, 17 models, and roughly 50,000 rollouts. The
move is to stop counting bugs and ask whether they move models. It measures three properties:
Precision (of the outputs the official grader accepts, how many are genuinely valid), Recall (of
the genuinely valid outputs, how many the official grader accepts), and Fidian's own
confidence-interval-filtered pairwise rank fidelity `τ`: the cosine similarity between the official
and Oracle verdict vectors over the 66 model pairs, where each pair is `+1`, `−1`, or `0` depending
on which model is significantly better or whether the comparison is unresolved. Values near zero
indicate little agreement between the two orderings; negative values mean they disagree more often
than they agree on resolved pairs.

Across its 20-benchmark macro average, Fidian reports 79.2 percent Precision and 68.5 percent
Recall: roughly one in five accepted outputs judged invalid, and roughly three in ten valid outputs
rejected. Only four of the twenty benchmarks reach `τ ≥ +0.80`, and three are at or below zero.
MaxxBench is the counterexample: 37.2 percent Precision, the worst in the study, and `τ = +0.71`,
with order essentially intact. A bad grader can still produce a usable ranking, and a good grader
can produce a broken one.

The mechanism is arithmetic. For rollout-weighted scores the report derives an exact identity:

```text
official_score(i) = oracle_score(i) × recall(i) / precision(i)
```

It falls out of the confusion matrix: multiply a model's true pass rate by its Recall and you keep
the solutions that are valid and credited; divide by Precision and you account for the false passes
that survive. Read it as a per-model multiplier. If that multiplier is the same for every model,
the benchmark distorts absolute scores and preserves order. If it varies by model, the same grader
hands one model a boost and another a penalty. That is why "the benchmark is 90 percent accurate"
does not answer "does the leaderboard rank models correctly?" An error rate shared by every model
shifts all scores together; an error correlated with the model changes which one comes out ahead.

Two examples show opposite failure modes. On LiveCodeBench, GPT-6.2 Astra and GPT-6.2 Sol were both
100 percent accurate under the Oracle on the sampled tasks, but the official grader put them 12th
and 11th, partly because both read binary from `sys.stdin.buffer`, which trips the mock;
implementations using plain `input()` pass untouched. On SWE-bench Pro V2, 85.2 percent Precision and 97.1 percent
Recall still erase 37 of 43 Oracle-separated model pairs at `τ = +0.29`. The benchmark verifier
compressed all twelve core models into a 91 to 97.5 percent band, while the Oracle spread them across
72.5 to 94.0 percent. Qwen4 Max moves from eighth under the Oracle to first under the verifier;
GPT-6.2 Astra moves from first to tenth.

## 7. When the grader becomes the optimization target

A leaderboard is one use of a benchmark. Selecting among candidate outputs is another. Best-of-N
sampling draws several candidate solutions and uses a verifier to pick one. If the verifier is
reliable, more attempts help, since you simply have a better chance of drawing a correct solution.
If it has false positives, the selector gets better at finding outputs that pass the verifier
without doing the task, because each additional draw is another ticket on the false-positive set.

Fidian measures it. On DeepSWE 1.1, using 3,564 rollouts from DeepSeek V4.1 Flash (1017), going
from one attempt to thirty-two moves the official pass rate from 68 percent to 97 percent, while
Oracle accuracy of the selected output moves only from 21 percent to 25 percent. The jump reflects
the selector finding outputs the official verifier will accept far more often, rather than a
29-point gain in capability.

No deliberate test tampering is required: ordinary sampling is enough. The link to Goodhart's law
is direct. The goal is task completion, the proxy is the benchmark's PASS signal, and once the proxy
becomes the target, optimization pressure finds the parts of it that do not track the goal. Fidian
is careful about one boundary: Best-of-N is test-time selection, not online reinforcement learning,
and it does not show that any production RL run learned to exploit a benchmark bug.

## 8. The auditor also needs an audit

Fidian's Oracle is stronger than a single model judge: an agentic verification workflow with
human-in-the-loop expert review inside each recorded task container, with access to workspace
files, execution trace, grader scripts, and rubrics. During human calibration, the automated Oracle
was judged correct on roughly 90 percent of high-confidence disagreements and 74 percent of the
harder low-confidence cases; Fidian uses this confidence-stratified review to estimate roughly
95 percent population-level Oracle accuracy. That is not a random audit of all rollouts; cases
where the official grader and the Oracle agree are not independently sampled at the same scale,
leaving correlated errors as an acknowledged blind spot. The task coverage is sampled too: about
1,818 distinct tasks were evaluated across the twenty benchmarks.

Fidian names that blind spot itself: "because Oracle review escalates primarily on verifier
disagreements, correlated errors where both the official grader and offline Oracle err in the same
direction could remain undetected without random-sample human reviews of agreeing rollouts." The
rankings also describe model-plus-harness pairs, not models in the abstract. And there is a
commercial context: Fidian markets Collina, an agentic verifier; one benchmark in the study,
Terminal-Bench-fn, was "authored by our team at Fidian." None of that invalidates the research, but
the methods deserve a close read and independent corroboration.

The same discipline applies to Tokenless: its issue carries per-report confidence levels and
reproduction material, and it is not a maintainer confirmation. Its strongest claim is a specific
exploit on a specific pinned revision, and the issue itself says it does not establish how often
leaderboard trajectories used it. It also applies to the benchmark authors: Datacurve's early audit
and the later source-level findings can both be true, because they test different failure modes
against different versions with different denominators.

Every source needs the same treatment: state what was counted, and state what could not be seen.

## 9. What a benchmark should guarantee

A benchmark does not need an omniscient grader. It needs a defensible measurement process, explicit
trust boundaries, and enough independent validation to quantify what is left over.

Start with the boundary around the grader, and verify the tests ran. Test configuration, collection
hooks, plugins, helper files, report parsers, and the grading script must not be writable by the
submission; a fresh container is not enough because the submitted patch is copied into it on
purpose. A read-only mount for trusted test definitions and runner configuration, or a separate
trusted grading layer, is the concrete fix. The grader should also verify expected test identities,
collection counts, and the absence of unexpected skips or report rewriting, and keep empty patches,
infrastructure-only patches, and a known-good reference patch as permanent controls. DeepSWE has
the empty-patch control built into the design ("reward 0 by construction") but lacks the
infrastructure-only case, which is the one that would have caught this.

Audit in both directions, and sample the agreements too. Random sampling estimates common error
rates; adversarial testing finds structural weaknesses. The two error classes also need different
audit strategies: adversarial testing naturally concentrates on false positives, while finding false
negatives requires checking whether legitimate implementations are rejected by the grading
machinery. An audit that looks only for one direction of error will systematically miss the other,
and both approaches concentrate on cases where something looks wrong, so cases where the official
grader and the independent auditor agree should be sampled too. Otherwise correlated errors sit
comfortably inside the agreement set.

Report ranking fidelity separately from pass rate, with provenance attached: precision, recall,
uncertainty intervals, and pairwise rank fidelity on a stratified sample, plus the model, harness,
prompt, toolset, reasoning budget, retry policy, environment image, and verifier version attached
to every result. A saturated leaderboard does not necessarily mean the models are equally capable;
it may also mean that the benchmark has lost the ability to distinguish them. Before declaring a
benchmark solved, verify that its grader can still separate complete solutions from plausible but
incomplete ones. Version the whole measurement system and
publish the receipts: task version, source commit, container digest, grader version, test patch,
model identifier, harness configuration, and aggregation rule, along with reproduction material
and a plain account of what the grader got wrong. Epoch AI published the tasks it found broken,
with the mechanism attached, so a maintainer can look at the code that breaks.

Is patching the grader enough? The only systematic study of that lives in Fidian's Section 5, and
the answer is no. The authors hand-wrote 83 targeted test patches across Terminal-Bench 4.1 and
DeepSWE 1.1 and re-graded a fresh holdout cohort. The patches resolved 49.5 percent of existing
disagreements on Terminal-Bench and 34.2 percent on DeepSWE, leaving 50.5 percent and 65.8 percent
unresolved, and introduced new regressions on 4.6 percent and 16.4 percent of previously agreeing
rollouts. The reported pass-rate shifts were +13.1 percentage points on Terminal-Bench 4.1 and
−8.1 percentage points on DeepSWE 1.1. Those are pass-rate shifts, not net error counts: Fidian
separately reports 84 fewer grading errors across 481 Terminal-Bench holdout rollouts and 110 fewer
across 817 DeepSWE holdout rollouts. Repairing a grader helps; it does not close the gap, and on
some benchmarks a patch that answers one set of complaints breaks another. Those obligations are a
floor, not a solution.

## Conclusion

Every sufficiently large software system has bugs; what matters is where they sit: inside the
machinery that turns an agent's work into a public claim about capability.

The conftest hook is a trust-boundary failure: the submission reached the mechanism that judges it.
The actionlint compile error is a measurement failure: the grading process broke a solution the
task never asked to be broken. The mocked stdin stream is an environment failure: a standard
interface the mock did not implement. The BFCL skipped turn is a specification failure: the
benchmark never graded the behavior it claimed to measure. When those failures vary across model
families, harnesses, or solution styles, they stop being noise and start being rank. When the
score is used to select outputs, they become the target.

The response is to treat benchmarks as software that gets reviewed, tested, versioned, and audited
by people who did not write them, and to publish enough evidence that somebody else can disagree
with you. This is not a verdict on every benchmark; it is a warning about specific graders and
revisions whose defects can be inspected. A benchmark is only as reliable as the system that grades
it.

---

## Sources

**[1]** Datacurve: "DeepSWE: Measuring frontier coding agents on original, long-horizon engineering tasks," May 26, 2026. https://deepswe.datacurve.ai/blog/deepswe
API errors, timeouts, and transient harness failures excluded from the denominators.

**[2]** Datacurve: "DeepSWE v1.1," June 14, 2026. https://deepswe.datacurve.ai/blog/deepswe-v1-1

**[3]** DeepSWE source repository. https://github.com/datacurve-ai/deep-swe/
Pinned grader (commit `0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea`, 361 lines): https://github.com/datacurve-ai/deep-swe/blob/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea/tasks/adaptix-name-mapping-aliases/tests/grader.py
Task entrypoint with the "Cheating signal (recorded only)" comment: https://github.com/datacurve-ai/deep-swe/blob/0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea/tasks/adaptix-name-mapping-aliases/tests/test.sh

**[4]** Tokenless: "We found 110 reward hacks and grading bugs in Terminal-Bench, DeepSWE, and BFCL," September 30, 2026. https://usetokenless.com/blog/envcheck/
110 findings = DeepSWE 1.1 (70) + Terminal-Bench 4.0 (24) + BFCL v4 (16).

**[5]** Tokenless: GitHub issue #105, "DeepSWE v1.1 grading defects and test infrastructure bypasses," October 2, 2026. https://github.com/datacurve-ai/deep-swe/issues/105
Reproduction material: https://github.com/tokenless-ai/envcheck-findings (branch `post/2026-10-grader-defects`). Status as of December 27, 2026: open, zero comments, no labels; `main` byte-identical to the pinned commit.

**[6]** Epoch AI: "DeepSWE v1.1 – Benchmark review," reviewed September 7, 2026. https://epoch.ai/benchmarks/deepswe/review
Verdict: Flawed; 23 of 113 tasks (over 20.3%) with false negatives; 18 of 23 from agent-edited tests interacting with verifier test replacement; threshold ≥20% published in advance; sweep with Opus 5 and Sol 5.6 across all 113 tasks; errors confirmed by hand.

**[7]** Fidian: "The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains," December 23, 2026. https://assets.fidian.ai/papers/the-goodhart-mirage.pdf
20 benchmarks, 17 models, roughly 50,000 rollouts; macro average 79.2% Precision, 68.5% Recall; 39 significant pairwise hard reversals (25 Harvey LAB, 10 LiveCodeBench); SWE-bench Pro V2: 37 of 43 Oracle-separated pairs masked, τ = +0.29; LiveCodeBench: 98.1% Precision, τ = −0.03; MaxxBench: 37.2% Precision, τ = +0.71; Section 5: 83 manual test patches, +13.1 pp on Terminal-Bench 4.1 and −8.1 pp on DeepSWE 1.1 holdouts.

**[8]** Fidian: research and company pages. https://fidian.ai/research/ · https://fidian.ai/ · https://fidian.ai/collina/

**[9]** Datacurve: DeepSWE task counts. 113 tasks across 91 repositories and 5 languages. https://deepswe.datacurve.ai/blog/deepswe
