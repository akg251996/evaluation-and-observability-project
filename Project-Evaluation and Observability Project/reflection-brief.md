# Reflection Brief — Evaluation and Observability Capstone

**Name: Gaea Titus E**
**Date: 18 November 2026**

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts — a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Linux 6.6.97+ |
| Python version | Python 3.13.0 |
| Date run | 18 November 2026 |
| Ran any system live? (which) | No. I used the permitted offline/replay paths.|

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed, 3 skipped (01-policy-pipeline/tests.txt) |
| Routing output file | 01-policy-pipeline/routing-test.txt |
| auto_approve / human_review / spot_check counts | N/A / N/A / N/A — live pipeline not run; offline routing fallback captured in 01-policy-pipeline/routing-test.txt |

**1a. Retry boundary.** From your perturbation run (a required field removed), paste the escalation
record. How many API calls did the system make, and why is retrying a futile case worse than
escalating it?

> In the perturbation evidence, the null required field was classified as missing_source. The test test_ac_01_04_missing_source_halts_immediately verified that processing stopped without entering another retry, with assert result.final_attempt_index == 1. Because missing_source means the required information is absent from the source document, another model attempt cannot recover that information. Escalating immediately therefore avoids unnecessary API usage, latency, and cost while preventing unsupported values from being generated.

**1b. Reading the router.** Pick one `human_review` record from your routing output. Which of the
three signals (confidence, reviewer, integration) sent it to a human? If you had trusted the model's
confidence alone, what would have happened?

> Because I used the permitted offline routing fallback rather than the live pipeline, my evidence comes from 01-policy-pipeline/routing-test.txt. The test test_ac_04_06_high_confidence_plus_reviewer_disagreement_still_routes_to_human_review shows a high-confidence extraction being routed to human_review because the independent reviewer disagreed. The reviewer signal therefore overrode confidence. If confidence alone had been trusted, the record could have been auto-approved despite the independent review disagreement.

**1c. Where the aggregate lies.** Run the calibration snippet. Quote the one cell whose accuracy lags
its confidence, plus the overall figure. What does slicing by `policy_type × field` catch that a
single number hides?

> In 01-policy-pipeline/calibration.txt, the umbrella / exclusions cell had n=2, confidence 0.93, accuracy 0.00, and Brier score 0.865, while the overall Brier score was 0.291. Slicing by policy_type × field exposes a severe local weakness that the aggregate figure hides: the system was highly confident on umbrella exclusions even though none of those predictions were correct.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 25 passed (02-mortgage/tests.txt) |
| Document run | 02-mortgage/appraisal-output.txt |
| Classified type | appraisal |

**2a. Two guarantees.** Paste your discrepancy-run output. Tool use already forces valid JSON, yet the
validator still catches a bad sum. Why are these two different guarantees? Name one error each cannot
catch.

> In 02-mortgage/income-sum-mismatch.txt, the extraction was valid structured output, but the validator reported "consistent": false for total_monthly_income, with "calculated": 9642.17, "stated": 10892.17, and "delta": -1250.0. Forced tool/schema use guarantees the output has the required JSON structure and data types, but it cannot guarantee that mathematically related values agree. Conversely, the arithmetic validator can detect an incorrect sum but cannot detect malformed JSON before it has valid structured fields to evaluate. The two safeguards therefore protect different failure boundaries.

**2b. Refusing to fabricate.** Run on a document missing a field. Paste that field's output. Why null
instead of an invented value? Point to the schema choice that allows it.

> In 02-mortgage/income-missing-bonus.txt, the output contained "bonus_monthly": null; the missing bonus was not invented. A null value correctly represents that the source document was silent about that field. The extraction schema permits nullable fields, allowing the system to distinguish “not provided by the document” from a fabricated numeric value such as zero.

**2c. Normalization.** Quote one field where the source text and extracted value differ in format
("about 2,400 sq ft" → `2400`). Why normalize at extraction time rather than downstream?

> In 02-mortgage/appraisal-output.txt, the informal square-footage text was normalized to "gross_living_area_sqft": 2400. Normalizing during extraction gives downstream underwriting and validation logic a predictable numeric representation instead of requiring every consumer to interpret formatting such as commas, words, or approximate units independently.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed (03-supply-chain/tests.txt) |
| Briefing file | 03-supply-chain/investigation-normal.txt |
| Section the conflict landed in | Contested |

**3a. Annotate, don't arbitrate.** Quote one conflicting-metric pair from your briefing — both values,
sources, dates. Give one way a reader is better served by the preserved conflict than by a single
reconciled number.

> In 03-supply-chain/investigation-normal.txt, on_time_delivery_rate was reported as 95.0% by supplier_audit dated 2026-04-10, while logistics reported 78.0% dated 2026-04-05. The briefing preserved the pair under Contested rather than combining them into one value. A reader is better served by retaining both attributed measurements because the disagreement remains visible and can be investigated using the source and date instead of being hidden behind an artificial average or arbitrarily selected number.

**3b. Source goes dark.** Run with `--simulate-timeout`. Paste the part of the briefing showing the
failed source. How is "unreachable" handled differently from "nothing to report," and why does the run
still finish?

> In 03-supply-chain/investigation-timeout.txt, the run reported Sources unavailable: logistics unavailable (timeout) but still completed the briefing. The logistics-dependent late_shipment_count moved to Incomplete with missing source: timeout reading logistics. “Unreachable” is therefore explicitly represented as a source failure rather than interpreted as evidence that there was nothing to report. The coordinator can still finish because failure of one source is isolated instead of terminating the entire multi-source investigation.

**3c. Dates as a guardrail.** Quote two claims about the same supplier with different dates. How does
requiring a date stop a time difference from reading as a contradiction?

> The normal briefing records two claims about the same supplier metric on different dates: supplier_audit reported on_time_delivery_rate = 95.0% on 2026-04-10, while logistics reported 78.0% on 2026-04-05. Preserving the dates prevents the system from automatically treating measurements taken at different times as equivalent observations. The difference may represent a genuine source conflict, a change over time, or a difference in measurement methodology, so the provenance should remain visible rather than being collapsed into one number.

---

## 4. Synthesis

**4a. One principle.** Name the single moment in your runs (system + artifact) where *evaluate the
output, don't trust the model's word* most clearly caught something a trusting design would have
shipped.

> The clearest example was System 2 in 02-mortgage/income-sum-mismatch.txt. The extractor produced valid structured output, but the independent consistency validator reported "consistent": false for total_monthly_income, with "calculated": 9642.17, "stated": 10892.17, and "delta": -1250.0. A design that trusted the model's structured output alone could have shipped an internally inconsistent result. This showed that valid output still needs independent evaluation.

**4b. Confidence ≠ correctness.** Pick the system where this mattered most, and explain why using
something you observed.

> This mattered most in System 1. In 01-policy-pipeline/calibration.txt, the umbrella / exclusions slice had confidence 0.93 but accuracy 0.00, with a Brier score of 0.865, while the overall Brier score was 0.291. The model was therefore highly confident in a slice where the observed predictions were incorrect. This demonstrates why confidence cannot be treated as correctness and why sliced evaluation and independent routing signals are necessary.

**4c. Apply it.** Describe a real workflow where an LLM pulls structured results from messy input.
Which pattern — validated retry with escalation, independent review with deterministic routing, or
provenance-preserving conflict annotation — would you reach for first, and what would you instrument
to know when it broke?

> In my monitoring work, an LLM could extract structured incident information from Dynatrace, NNMi, SolarWinds, and ServiceNow updates, such as affected host, alert type, availability state, timestamp, probable cause, and required action. I would first use validated retry with escalation because missing or inconsistent operational data should never be invented. I would instrument schema-validation failures, missing required fields, retry counts, escalation rates, extraction confidence, and discrepancies between extracted values and source records. A rise in validation failures or escalations would indicate that the input format or extraction behavior had changed and needed investigation.
