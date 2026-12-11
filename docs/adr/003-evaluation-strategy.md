# ADR 003: Multilingual evaluation strategy

## Status

Accepted as the lab's evaluation strategy. The [current research plan](../../README.md#current-focus) records the study sequence.

## Context

The Multilingual Evaluation Lab needs a consistent way to evaluate multilingual AI systems across languages, components, and end-to-end workflows.

A single aggregate score can hide serious failures in individual languages, language groups, or evaluation categories. The project therefore needs an evaluation strategy that makes uneven performance visible and separates human judgment from automated evaluation.

## Decision

The evaluation strategy covers individual components and end-to-end workflows. Each study specifies which part of the system its evidence covers.

Evaluation will be organized around three dimensions:

- Capability
- Safety
- Evidence quality

The evaluation approach will combine:

- Deterministic component tests
- Scenario-based system evaluations
- Human-reviewed labels
- Automated evaluator judgments

Human labels and automated evaluator results will be stored separately so that evaluator agreement and disagreement can be measured.

Results will be reported by language and evaluation category. The project will also track worst-language performance, severe failures, and other subgroup results rather than relying only on overall averages.

## Earlier benchmark proposal

The July 2026 plan proposed a small English–Finnish groundedness benchmark for a strict retrieval-augmented generation (RAG) workflow. This is a candidate for future work. The current plan describes Finnish V1 and Finnish Wikipedia self-retrieval.

The groundedness benchmark would track these measures.

- Supported claims
- Unsupported claims
- Contradicted claims
- Missing or insufficient evidence
- Citation quality
- Latency and cost when applicable

## Consequences

This strategy creates a reusable foundation for future multilingual benchmarks.

It also requires more detailed test data, language-specific reporting, and careful distinction between reference labels and automated judgments.

Start with a bounded study so that the data model and evaluation workflow can be tested before expanding to more languages or metrics.