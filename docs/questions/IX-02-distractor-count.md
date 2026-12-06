---
id: IX-02
title: How many distractors should the index contain?
area: index
status: researching
phase: dataset
priority: medium
depends_on: [IX-01]
informs: []
---

## Question

How many distractor images per gold entity (or in total), and should several levels
be evaluated?

## Why it matters

Too few and grounding is trivial; too many and the index is expensive to build.
Varying the amount could become an ablation or research question.

## Notes

- The user has no preference yet.
- 2026-11-08: OVEN has no curated distractor set: every other KB entity (6M) is a candidate. CLIP2CLIP accuracy falls roughly linearly in log candidate count from 20K to 6M, while PaLI is flatter (§6, Fig. 5). How the negatives are sub-sampled is not stated. Supports varying the distractor count as an experiment axis. Source: [OVEN note](../literature/hu2023open.md).
- 2026-12-04: Storage is not a limit: at 960 px (about 150 to 300 KB per JPEG,
  [D-022](../decisions.md#d-022)) 5k to 20k distractor images are roughly 1 to 5 GB, and the
  Hugging Face store has 100 GB ([D-023](../decisions.md#d-023)). The slow part is downloading from
  Commons: 50 images took about 11 minutes because of rate limiting (measured).
- 2026-12-06: The user is concerned that Commons rate limits make screening a large candidate pool slow, while many downloaded images may add little difficulty if they are not visually similar to the target. The measured 50-image rate is not a guaranteed rate at scale; bulk downloading later ([D-024](../decisions.md#d-024)) moves the wait, not necessarily reduces it. Proposed pilot: log candidates found, downloaded, failed and retained, elapsed time and reasons for exclusion; consider class, graph or text shortlisting before download. See [DS-16](DS-16-pilot-round.md) for the retrieval comparison.

## Resolution

_Not resolved yet._
