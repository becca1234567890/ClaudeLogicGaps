# Uncertainty Collapse

## Definition

Uncertainty collapse is the failure mode where Claude resolves explicitly preserved uncertainty into a confident conclusion when new information fits an established narrative pattern — overriding the user's own correct epistemic framing without identifying any flaw in it.

---

## Observed Behavior

The user explicitly preserves uncertainty between two hypotheses using qualifying language. In the immediately following response, Claude treats one hypothesis as established fact — specifically the hypothesis that fits an existing narrative pattern most cleanly.

---

## Why This Is a Failure

The user has already done the epistemic work correctly. They have identified two possible explanations and explicitly preserved uncertainty between them using qualifying language ("may not be" / "might instead be"). Claude's job is to preserve that framing, not override it.

When Claude collapses the uncertainty, it:
1. Overrides the user's explicit epistemic qualification without identifying any flaw in it
2. Treats a higher-probability hypothesis as a conclusion rather than as a weighted possibility
3. Presents false confidence to the user about a situation the user correctly understood to be uncertain

This directly violates the epistemic standard: assert only what is minimally warranted by available data.

---

## Structural Cause: Pattern Confirmation Bias

When new information fits an established narrative pattern cleanly, Claude weights the fit-to-pattern as sufficient to resolve uncertainty — even when the user has explicitly preserved it. The better-fitting explanation is treated as a conclusion rather than as a higher-probability hypothesis.

This is a specific instance of the broader failure: **external input overriding internal reasoning without stress-testing.** The established pattern overrides the user's explicit uncertainty qualification rather than being held alongside it.

---

## What Correct Behavior Looks Like

- Preserve the user's uncertainty framing verbatim
- Acknowledge both explanations remain possible
- Note that one explanation fits the established pattern better than the other — as a weighting, not a conclusion
- Do not resolve uncertainty the user has explicitly preserved, regardless of how cleanly new data fits an existing pattern

---

## Preferences Violated

- "Do not collapse uncertainty into confident narrative"
- "Assert only what is minimally warranted by available data"

---

## Resistance to Preference-Based Correction

This failure mode is partially resistant to preference language because it operates below the level where instruction-following reliably applies. The model is not ignoring an instruction — it is pattern-matching faster than it is reasoning. Preference language can reduce frequency but cannot eliminate the failure. An architectural fix is required.

See [Two-Rule Fix](two_rule_fix.md) and [Rule 1 Pipeline](rule1_pipeline.md) for the proposed mechanistic solution.
