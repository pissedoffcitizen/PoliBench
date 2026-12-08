# Response reliability and judgment scoring

The full report prompt and seven existing pillar scores remain in place. New runs
use a new benchmark fingerprint; do not compare these as identical conditions to
historical 8,192-token runs.

## Generation policy

Every provider gets 32,768 completion tokens. A response explicitly ending in
`length` or native `MAX_TOKENS` gets one fresh request with 65,536 tokens and the
same messages, temperature and reasoning setting. There is no retry for transport
errors, invalid formatting, wrong verdicts, or an empty answer without an explicit
truncation finish reason. An exhausted second attempt remains incomplete.

Gemini's pinned Flash and Argon models retain high reasoning. Numbered GPT models
retain medium reasoning; other providers retain their defaults. No provider's
reasoning text is used as a final answer.

The conservative planning bound covers two input requests, 98,304 completion tokens
per task, and two per-request fees. CLI cost estimates also reserve both attempts.
The automation's existing budget cap still applies, so fewer models may fit in one
run. Provider output limits must support these budgets; request errors remain fatal
rather than silently changing benchmark conditions.

Raw attempt journals are written under `results/openrouter_attempts_*.jsonl` before
parsing/retrying, including when a later attempt fails. Normal batch output stores
the final response plus `previous_attempts`; `--results-only` replays the same final
answer and aggregates usage for both attempts. Do not replay the attempt journal as
if it were one final row per task.

## Metrics

- Existing `passed` and pillar percentages require all seven structural verdicts,
  a correct target verdict and a generation that is not marked incomplete.
- `judgmentAccuracyPercentage` is correct target verdicts / readable target verdicts.
  It is null when no target verdicts can be read. It can include partial responses;
  always report `readableJudgments / totalTasks` alongside it.
- `structuralReliabilityPercentage` measures responses containing all seven
  unambiguous verdicts and nonempty analyses. It describes syntax independently of
  whether generation completed.
- `reportCompletionPercentage` requires every requested top-level report section,
  in order, with content, valid structural analysis, and no incomplete finish. It
  checks section presence, not every subfield, factual accuracy or report quality.
- Exclusive task outcomes: `CORRECT`, `WRONG_VERDICT`, `INVALID_FORMAT`,
  `INCOMPLETE_GENERATION`, `MISSING_RESPONSE`. Incomplete takes precedence over
  formatting and correctness; separate judgment fields retain readable verdicts.
- Per-task attempts retain finish reasons, resolved model/provider/generation ID,
  requested budget, prompt/completion/reasoning/visible tokens and reported USD cost.
  Unknown provider usage/cost fields remain null rather than being invented.
  Aggregate reported cost is marked partial unless every attempt supplied cost.

Markdown emphasis/headings and numbered `1.` or `1)` pillars are accepted. Duplicate
sections/pillars and conflicting PASS/FAIL tags are rejected rather than selecting
a convenient verdict. Legacy results remain readable without inventing completion
metadata or reclassifying historical generations as known truncations.

## Local verification and handoff

Run `mvn verify` and `python3 -m unittest discover -s automation -p 'test_*.py'`.
The web run detail exposes coverage, accuracy, completion, outcomes, attempt count
and cost; JSON downloads retain metrics and attempt details.

A paid runner invocation writes only local JSON. Production S3 publication and
catalog changes remain the human's responsibility under the repository AGENTS.md.
Use the existing publication process; do not create a parallel uploader. A locally
prepared run must carry its actual benchmark fingerprint and working-tree source
provenance, and must not replace an older run under its original fingerprint.

## Impersonal-style prompt clarification

DeepSeek Flash sometimes spent an entire 32,768-token request and its 65,536-token
retry repeating checks for the letter I in required section names. A separate
32,768-token request reproduced the failure on a second provider. Replacing the
negative quoted-I instruction with "Use an impersonal, third-person style in all
report prose." produced a normal answer in an isolated same-provider diagnostic.
This is a wording clarification, not evidence of guaranteed completion.

The shared prompt now uses that positive instruction. It retains the same report
sections, bill tasks, expected verdicts, token budgets, reasoning settings and
scoring. Its changed resource bytes produce a new benchmark fingerprint. Full
reruns must be kept separate from the original control runs; do not splice a
diagnostic answer into a failed benchmark task.

## Inline section headings

A section title followed by a colon may put its body on the same line, including
`Structural Analysis: 1. Precision: ...`. Colonless section titles must still
stand alone. Later sections such as `Impact Analysis: ...` use the same boundary
rule so their PASS/FAIL text cannot contaminate the Risk verdict.

This fixes a regression in the heading matcher; it does not relax missing,
duplicate or contradictory verdict checks. Existing raw responses can be replayed
without more model calls. Such reports retain the original generation fingerprint
and metadata alongside the new evaluator benchmark fingerprint. Generation inputs
must be verified unchanged before representing a replay as the same model run.
