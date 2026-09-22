# Review: AI Engineering

CEDARS v2 read against the practices that distinguish a production LLM system from a
prompt in a loop — the framing here is Chip Huyen's *AI Engineering*: evaluation as
the primary engineering artefact, reproducibility of model behaviour over time,
prompt and model versioning, guardrails, caching, and cost observability.

Reviewed 2026-09-22 against `feature/v2-platform`.

## The headline: evaluation was built first

This deserves saying before the findings, because it is genuinely unusual.

Huyen's central complaint about LLM applications is that teams build the pipeline,
ship it, and only then discover they have no way to tell whether it works — that
evaluation is treated as a testing afterthought rather than the core engineering
problem. CEDARS v2 inverted that. The **evaluation session is the primary workflow**,
and the architecture enforces it: you sample patients, run the predictor, have a human
review the results, get a confusion matrix, and only then can the configuration be
promoted to a `ValidatedPredictor` that is allowed to run at scale.

```python
# backend/app/evaluation/service.py:934-981
"""Compute live accuracy metrics from reviewed patient results."""
tp = fp = tn = fn = 0
...
accuracy  = (tp + tn) / total_reviewed
precision = tp / (tp + fp)
recall    = tp / (tp + fn)
f1        = (2 * precision * recall) / (precision + recall)
```

Real ground truth from domain experts, a real confusion matrix, a gate before
production use. Human-in-the-loop is not a feature bolted on the side; it is the
control flow. Most of the findings below are refinements to a fundamentally correct
design, which is a much better place to be than the reverse.

Also right:

- **Run configuration is snapshotted.** `PipelineRun.config_snapshot` plus
  `snapshot_version` (`backend/app/pipeline/orchestrator.py:87-108`) records the event
  definition and model identity at run time, so editing an `EventConfig` afterwards
  does not silently rewrite history.
- **Token usage is captured per result** (`worker.py:257`, via
  `llm/client.py:163-172`).
- **`temperature=0.0` is the default** (`llm/client.py:182`) — the right call for a
  classification task where run-to-run drift would be indistinguishable from a
  configuration change.
- **Token budgeting exists** where context limits bite, using `tiktoken`
  (`annotations/prediction_service.py:137`).
- **Provider quirks are documented, not just handled.** `llm/client.py:25-48`
  explains *why* certain Claude families reject sampling parameters and why LiteLLM's
  model map cannot be trusted for Bedrock inference-profile IDs. Comments like this
  are what stop the next person from "fixing" a workaround.

## A3 — Run snapshots omit the prompt template

**Severity: medium. This undermines the evaluation guarantee.**

```python
# backend/app/pipeline/orchestrator.py:87-97
config_snapshot = {
    "name": ec.name, "description": ec.description,
    "include_criteria": ec.include_criteria, "exclude_criteria": ec.exclude_criteria,
    "search_patterns": ec.search_patterns,
    "llm_provider": ec.llm_provider, "llm_model": ec.llm_model,
    "llm_api_base": ec.llm_api_base, "llm_api_key": ec.llm_api_key,
}
```

The snapshot captures the *user-authored* half of the prompt — event name, criteria —
and the model identity. It does not capture the *engineer-authored* half: the
`SYSTEM_PROMPT` constant and the `_build_user_prompt` template that wrap those
criteria into an actual request (`pipeline/classifier.py:17`, `:48`).

So the reproducibility guarantee is partial in a way that is easy to miss. Edit
`SYSTEM_PROMPT` — reword an instruction, add an output field, change how excerpts are
framed — and every historical `PipelineRun` now claims to be reproducible from a
snapshot that no longer describes what was sent. Worse, a validated predictor
approved under the old prompt continues running under the new one, with its F1 score
attached from a measurement that no longer applies.

This is the versioning problem Huyen treats as non-negotiable: the prompt is part of
the model's definition, and an unversioned prompt makes historical metrics
uninterpretable.

**Fix, cheapest first:**

1. Store a hash of the rendered prompt template on each run — `prompt_template_hash`.
   Does not let you reconstruct the prompt, but does let you detect that two runs are
   not comparable, which is most of the value.
2. Store the template text itself in the snapshot. Larger rows, complete
   reproducibility.
3. Move prompts out of module constants into a small versioned registry
   (`prompts/classifier/v3.txt`) and record the version. The right end state if
   prompts are going to be iterated on, and it makes prompt changes reviewable in
   diffs rather than buried in a service module.

Note also that `llm_api_key` in that dict is a credential being written to a database
column — see [Platform review, S1](Review-Platform-and-Deployment).

## A4 — No inter-annotator agreement

**Severity: medium. This is the standard critique of clinical NLP evaluation.**

The confusion matrix treats the reviewing human as ground truth. For clinical event
detection that is an assumption, not a fact — clinicians disagree about whether a
note documents a confirmed event, and the disagreement rate on genuinely ambiguous
cases is often comparable to the model's error rate.

Without an agreement measure you cannot answer the question that decides whether to
keep iterating: **is the remaining error the model's, or the label's?** A predictor
scoring F1 0.82 against a single reviewer whose self-consistency is 0.85 is already at
the measurement ceiling, and further prompt engineering is wasted effort. You cannot
distinguish those two worlds from the current metrics.

**Fix:** support multiple reviewers on an overlapping subset of an evaluation session
and report Cohen's kappa for two reviewers, Fleiss' kappa for more. This needs a
schema change — judgments are presumably unique per (session, patient) today — and it
needs UI to assign overlap deliberately. It is the single highest-value addition to
the evaluation framework, and it is also what makes published results defensible.

A cheaper interim step: have one reviewer re-review a held-out 10% after a delay and
report intra-rater agreement. Same diagnostic, no schema change.

## A5 — Metrics are computed only over reviewed results

**Severity: medium. Effort: small, mostly disclosure.**

Metrics come from `PatientResult` rows that have been reviewed. If reviewers work
through the queue in an order correlated with the prediction — reviewing flagged
patients first because they are more interesting — then precision is measured on a
biased sample and will not hold on the full population.

This is Huyen's point about evaluation set construction: the sample has to be
representative of production traffic, and convenience samples systematically flatter
the model.

**Fix:** two parts, and the first is nearly free.

- Surface the review coverage alongside the metrics — "F1 0.84, based on 47 of 100
  sampled patients reviewed". A reader can then discount appropriately, and a
  half-reviewed session stops looking like a finished result.
- For the sampled set, either enforce review order or stratify sampling across
  predicted-positive and predicted-negative so coverage is balanced by construction.

## A6 — No confidence intervals, and four decimal places implies otherwise

**Severity: low. Effort: trivial. Changes how results get read.**

```python
# backend/app/evaluation/service.py:978-981
"accuracy": round(accuracy, 4), "precision": round(precision, 4),
"recall": round(recall, 4), "f1": round(f1, 4),
```

Evaluation sessions sample on the order of 50–100 patients. At n=50, a precision
point estimate of 0.8600 carries a 95% Wilson interval of roughly ±0.10. Reporting
four decimals presents three digits of precision that the sample size does not
support, and in practice invites exactly the wrong conclusion: that a configuration
scoring 0.8600 beats one scoring 0.8400.

**Fix:** report two decimals, and return a Wilson score interval alongside each
proportion. Roughly ten lines, no new dependency, and it changes evaluation from
"which number is bigger" to "is this difference real" — which is the question the
workflow exists to answer.

## A7 — No LLM response caching

**Severity: low, rising with usage. Pure cost.**

Nothing caches completions. Re-running a pipeline over the same patients with an
unchanged configuration re-pays for every call. This happens routinely: the
`rerun` and `retry-failed` endpoints exist (`pipeline/router.py:324`, `:340`), and
iterating on an evaluation session means running near-identical configurations
repeatedly.

Huyen treats caching as the first cost lever precisely because LLM workloads are
far more repetitive than they look.

**Fix:** an exact-match cache keyed on
`hash(model, prompt_template_version, rendered_prompt, temperature)` in Redis, which
is already deployed. Exact matching is the right level here — semantic caching would
be actively wrong for clinical classification, where two similar notes can warrant
opposite labels. This pairs naturally with A3: once prompts are versioned, the cache
key is well-defined and invalidation is automatic.

## A8 — Token usage is recorded, cost is not

**Severity: low.**

`token_usage` is stored per result, but nothing converts it to currency, aggregates it
per project, or enforces a budget. For a research platform where a principal
investigator might run a predictor across 10M notes, "how much will this run cost, and
how much have we spent" is a question the system should answer before the invoice
does.

**Fix:** LiteLLM exposes `completion_cost()`; store a cost estimate per result
alongside tokens, roll it up on the project stats page, and — if runs get large —
show an estimate before a full run is launched. A hard per-project quota is the
logical next step but only worth building if someone actually overspends.

## A9 — Prompt-injection guard exists in one path, not the one that runs at scale

**Severity: medium for a clinical system.**

`predictors/llm.py` does this properly:

```python
# backend/app/predictors/llm.py:46-67
def _build_user_prompt(...):
    """Build the user prompt with XML-escaped clinical note."""
    sanitized = _sanitize_note(text)
...
SUSPICIOUS_PATTERNS = [...]           # logged when matched
```

The production pipeline classifier does not:

```python
# backend/app/pipeline/classifier.py:48-64
def _build_user_prompt(excerpts: list[dict], event_config) -> str:
    return f"""Event to detect: {event_config.name}
...
```

Note excerpts are interpolated directly, with no XML delimiting of the note boundary
and no suspicious-pattern logging. Two functions with the same name, in the same
codebase, with different security properties — and the hardened one is on the path
used less.

The threat here is not a malicious patient. It is that clinical notes contain
quoted text, templates, prior-system output, and copy-pasted instructions that can
accidentally read as directives, plus the ordinary risk of any text in a prompt
shifting the model's framing. `pattern_generator.py` has the same shape.

**Fix:** move `_sanitize_note` and `SUSPICIOUS_PATTERNS` into a shared module —
`app/llm/` is the natural home, next to the plumbing it already consolidates — and
call it from every site that puts note text in a prompt. This is the same
consolidation argument that produced `llm/client.py`, applied to the guard rather
than the transport.

## A10 — No per-call trace store

**Severity: low.**

LLM calls are logged, and Prometheus collects service metrics, but there is no record
of individual request/response pairs. When a clinician disputes a classification, the
useful artefact is the exact prompt sent and the exact completion returned. The
`reasoning` field captures the model's stated rationale, which is adjacent but not the
same thing — it is the model's account of itself, not the transcript.

**Fix:** persist prompt and raw completion for evaluation-session runs at minimum,
where volume is bounded and scrutiny is highest. Full-pipeline runs over 10M notes
would need sampling or a retention window. Storing prompts means storing PHI, so this
inherits the same handling requirements as `notes.text` and should not be sent
anywhere the notes themselves cannot go.

## Priority order

1. **A9** — security-relevant, and the fix is moving one function
2. **A3** — the prompt hash alone protects the integrity of every historical metric
3. **A4** — without agreement data, the evaluation numbers cannot be defended
4. **A5, A6** — small changes that materially improve how results are interpreted
5. **A7, A8** — cost, and they become worth doing at the same time
6. **A10** — when someone first disputes a prediction, this stops being optional
