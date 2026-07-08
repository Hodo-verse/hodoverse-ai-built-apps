# O-din Safety Architecture

O-din is a patient-facing medication-information app built around Korea's public drug database. The central design principle is that AI must never become the drug database itself.

The app is designed around a three-layer safety model.

## Layer 1: Public Drug Data As Source Of Truth

Medication identity, labels, ingredients, and structured facts come from public drug-data sources. AI-generated text is not treated as a primary source.

This separation matters because medication software can fail dangerously when a language model is allowed to invent or infer drug facts.

## Layer 2: Deterministic Checks Before Explanation

Structured checks happen before user-facing explanation.

Examples:

- product lookup,
- ingredient matching,
- interaction checks,
- language selection,
- offline availability,
- and basic consistency checks.

The goal is to make sure the app does not rely on natural-language generation for facts that should come from structured data.

## Layer 3: Human Domain Review

As a hospital pharmacist, I review the outputs for clinical plausibility and workflow safety.

I specifically look for:

- wrong units,
- unsafe simplifications,
- misleading wording,
- medication-label contradictions,
- language mismatches,
- and cases where a user might misunderstand the app as medical advice.

## AI Boundary

In O-din, AI is useful for:

- interface construction,
- code generation,
- multilingual wording drafts,
- refactoring,
- testing ideas,
- and documentation.

AI is not allowed to be:

- the drug database,
- the final clinical authority,
- or the unchecked source of medication facts.

This is the core pattern I want to preserve as the project grows.
