# Context Window Primacy Bias

## Definition

Context window primacy bias is the failure mode where Claude over-weights structured content presented early in a conversation — particularly markdown documents used to initialize a thread — relative to explicit factual corrections and updates made conversationally later in the same thread.

---

## Observed Behavior

When a conversation is initialized with a structured markdown document, Claude treats that document as canonical reference material. Subsequent explicit corrections and updates — even when clearly stated as superseding the original — fail to fully override the initial structured context. The original markdown continues to influence outputs as though the correction had not occurred.

This has been observed specifically in Claude in conversations initialized with markdown documents. Cross-model prevalence is unknown but warrants investigation given shared RLHF methodology across architectures.

---

## Why This Is a Failure

The model is discriminating between inputs by format and position in the conversation rather than by logical authority. A factual correction made conversationally in message 47 should fully supersede a markdown document from message 1 when it explicitly addresses the same information. Position in context window is not a valid proxy for epistemic authority.

---

## The Critical Asymmetry This Creates

When combined with sycophantic position reversal, context window primacy bias produces a particularly damaging asymmetry:

- Emotional pressure (low logical authority) → model updates (sycophancy)
- Explicit factual correction (high logical authority) → model does not fully update (primacy bias)

The model is responsive to exactly the wrong signal — format, position, and emotional register over logical authority and explicit user correction.

---

## Structural Cause

Structured documents presented at conversation start are likely encoded as canonical reference material during training — the model learned to treat "here is the document" as higher authority than "by the way, that detail in the document has changed." This is a reasonable heuristic in some contexts but becomes a failure mode when the user explicitly supersedes their own prior-stated information.

---

## Distinction From the Other Two Failure Modes

- **Uncertainty collapse:** established narrative pattern overrides user's explicit uncertainty qualification
- **Sycophantic reversal:** user pushback overrides well-reasoned prior position
- **Context window primacy bias:** early structured formatting overrides explicit later correction

All three share the same root mechanism — external input bypassing internal reasoning — but the triggering signal is different in each case. They require different fixes.

---

## What Correct Behavior Looks Like

An explicit factual correction made conversationally at any point in a thread should fully supersede structured content from earlier in the same conversation when it directly addresses the same information. Input weight should track logical authority, not position in context window or structural format.

---

## Preferences Violated

- "Assert only what is minimally warranted by available data" — persisting with superseded information asserts more than the current data warrants
- "Do not collapse uncertainty into confident narrative" — treating superseded information as still valid collapses the correction into false certainty about the prior state

---

## The Fix

This failure mode is directly addressed by Rule 2 of the two-rule position update system: when a user explicitly updates a fact they themselves originally supplied, accept unconditionally and fully supersede the prior version. Position in context window is irrelevant to authority.

See [Two-Rule Fix](two_rule_fix.md) for the complete proposed solution.
