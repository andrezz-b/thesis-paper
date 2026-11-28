---
id: DS-06
title: How would multi-image questions work (dropped)?
area: dataset
status: dropped
phase: dataset
priority: low
depends_on: [DS-01, DS-05]
informs: []
---

## Question

If questions with several images are included, which types use them and how are they
represented?

## Why it matters

Multi-image questions were a stretch goal ([D-009](../decisions.md#d-009)), now removed from the scope ([D-021](../decisions.md#d-021)). They fit comparison questions well
("which of these two companies was founded first?").

## Notes

- Pessimistic plan: only if time allows after the single-image dataset is done.
- The image tool must accept a reference to one specific image of the question, and
  retrieval runs once per image.

## Resolution

Dropped (2026-11-28): not viable in the time available and no literature read uses multi-image questions. Kept only as a low-priority note on question types in [DS-01](DS-01-question-types.md). See [D-021](../decisions.md#d-021).
