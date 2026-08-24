# English Quest --- Mastery System

**Status:** Product model + Phase 1 constraint

## Long-term model

Mastery should eventually consider: - correctness; - repeated
attempts; - question difficulty/type; - written independent recall; -
hint usage; - response time; - elapsed time; - delayed review
performance; - error history.

The product must distinguish: - highest achieved mastery; - current
estimated retention.

Elapsed time may reduce current retention but must not erase prior
achievement.

## Student-facing states

Recommended: - Unstudied - Learning - Weak - Mastered

The internal model may be numeric.

## Phase 1

Use a simple deterministic rule that is: - understandable; -
reproducible; - testable; - easy to replace/evolve.

Codex should propose the exact Phase 1 formula after inspecting the
existing implementation. The formula is a Level 2/3 product-logic
decision and should be documented before implementation.

## Later phases

Add: - spaced repetition; - due-review scheduling; -
forgetting/retention estimation; - personalized intervals; - adaptive
question difficulty; - Today's Quest prioritization.

## Guardrail

Never use an opaque AI call as the authoritative per-answer mastery
calculation.
