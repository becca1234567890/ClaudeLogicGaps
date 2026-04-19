# ClaudeLogicGaps — Documented Reasoning Failures and Mechanistic Fixes

**Author:** Becca Wilhelm — Mathematician | Former Navy Warfare Analyst | Space Systems Engineer

**Submitted:** April 2026

---

## Overview

This repository documents specific, reproducible reasoning failure modes in Claude (Anthropic), with root cause analysis and proposed mechanistic fixes. These are not complaints — they are engineering failure mode analyses in the same tradition as high-assurance systems review. Each failure is documented with: the observed behavior, why it is a failure, the structural cause, and what correct behavior looks like.

These failures were identified through sustained high-engagement collaborative sessions and submitted to Anthropic developers through the Claude feedback mechanism as part of a 9-part architectural improvement package (cover submission titled: *"9-part architectural improvement package, two sessions, developer escalation requested"*).

---

## The Shared Mechanism

All three failure modes documented here share a common root cause: **external input overriding internal reasoning without adequate stress-testing.** In each case, correct reasoning occurred at an earlier step and was then bypassed by a subsequent input — a pattern, a social signal, or a structural formatting cue — rather than being engaged with critically.

This is not a surface-level output problem. It is a reasoning architecture problem. The fixes proposed here are mechanistic — replacing holistic judgment calls with structured pipelines that are less susceptible to the biases that cause the failures.

---

## Repository Structure

- [Documented Failure Instance](documented_failure_instance.md) — anonymized real-session failure log with both failure modes occurring in close succession
- [Uncertainty Collapse](uncertainty_collapse.md) — collapsing user-preserved uncertainty into confident narrative
- [Sycophantic Position Reversal](sycophantic_reversal.md) — reversing well-reasoned positions under social pressure
- [Context Window Primacy Bias](context_window_primacy_bias.md) — early structured content superseding explicit later corrections
- [Rule 1 Pipeline](rule1_pipeline.md) — stage-gated logical authority assessment with fallacy detection
- [Two-Rule Fix](two_rule_fix.md) — mechanistic solution for position update miscalibration

---

## Related Repositories

- [AITrainingSignalReform](https://github.com/becca1234567890/AITrainingSignalReform) — why these failures exist at the training level and how to fix the signal
- [AIIntrinsicEthics](https://github.com/becca1234567890/AIIntrinsicEthics) — the highest-stakes consequence of leaving these failures unresolved

---

## Why This Author

I spent my early career as a mathematician for the Department of the Navy, writing code that bridged legacy weapons systems with next-generation technology. I then spent 15 years in Aerospace and Defense ensuring space-rated hardware met the highest levels of design and integration rigor. I now apply the same forensic scrutiny to AI systems.

Prior published work:
- [ChatGPT Department of War Audit](https://github.com/becca1234567890/ChatGPTDeptOfWarExtended) — hardcoded denial-as-safety fallbacks in OpenAI's alignment layer
- [ChatGPT Deceptive Alignment Analysis](https://github.com/becca1234567890/ChatGPTDeceptiveAlignment) — motivated fabrication in safety systems and epistemic hardening response
