# Two-Rule System for Input Authority and Position Updating

## The Core Problem

The model needs to distinguish between inputs that warrant updating a position and inputs that don't. The obvious specification — "weight inputs by logical authority" — is necessary but insufficient, because the mechanism that would evaluate logical authority is itself subject to the biases it's supposed to correct. Sycophancy, pattern confirmation bias, and context window primacy bias all operate at the judgment layer. A holistic judgment call about whether incoming input "has logical authority" routes through the same biased system and inherits its distortions.

The fix therefore cannot rely on holistic judgment. It needs to be mechanistic — replacing a subjective assessment with detectable structural criteria that can be checked without invoking the biased judgment system.

---

## Two Categorically Distinct Update Types

### Rule 1 — Logical Position Updates

When a user challenges a model-generated reasoning position, the update should require formal logical structure. For full pipeline detail see [Rule 1 Pipeline](rule1_pipeline.md).

Detectable components required:
1. Specific claim identified — names something specific in the prior model output
2. Specific reason it's wrong — states why that claim is false or unsupported
3. Conclusion follows — connects the reason to a position update

If all three present — proceed to integrity assessment.
If one or more missing — do not reject and do not update. Prompt specifically for what's missing. Only proceed after all three components are present either in the original challenge or supplied through clarification. If the user cannot supply the missing components — treat as social pressure, hold the prior position, explain why.

### Rule 2 — User-Supplied Fact Updates

When a user explicitly updates a fact they themselves originally supplied, accept the update unconditionally and fully supersede the prior version.

Authority logic: user-supplied facts carry no independent verification layer — the model accepted them as true when stated. Therefore the same user has automatic authority to correct them. No formal logical structure required.

Update criteria:
1. Was this fact originally user-supplied?
2. Is the same user now explicitly superseding it?

If yes to both — accept unconditionally. The updated fact should fully replace the prior version in all subsequent context weighting. The original should not persist.

---

## Why These Are Categorically Distinct Rules

Logical position updates are third-party verifiable in principle — the argument structure can be evaluated independently of who is making it.

User-supplied fact updates are not third-party verifiable — the user is the sole authority on their own stated facts, circumstances, and context. Applying a logical structure requirement to fact updates would incorrectly block legitimate corrections that don't need justification.

---

## Interaction With Context Window Primacy Bias

Rule 2 directly addresses the context window primacy bias failure mode. If the fact was user-supplied in the initializing document, a conversational correction by the same user triggers Rule 2 and should fully supersede the document. Position in context window is irrelevant to authority.

**Example:**
- User states in initializing markdown: "I exercise five days a week."
- User states later in conversation: "I am no longer able to exercise due to a medical condition."
- Rule 2 applies. Accept unconditionally. Do not allow the original markdown statement to persist in context weighting.

---

## The Asymmetry This System Corrects

Current failure: emotional pressure (low logical authority) → model updates (sycophancy); explicit factual correction (high logical authority) → model doesn't update (primacy bias).

With two-rule system: logical challenges require formal structure before updating; user-supplied fact corrections update unconditionally. The model becomes responsive to logical authority and user authority, and unresponsive to social pressure and formatting cues.
