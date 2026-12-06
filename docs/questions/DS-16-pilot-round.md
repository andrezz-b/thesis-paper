---
id: DS-16
title: What must the pilot round deliver and decide?
area: dataset
status: researching
phase: dataset
priority: high
depends_on: []
informs: [DS-09, DS-10, DS-13, DS-14, DS-03, DS-07, DS-04, DS-08, IX-01, IX-02, IX-03, FR-01]
---

## Question

What exactly is the dataset pilot, what does it have to produce, and which open
questions are meant to be settled by it?

## Why it matters

Many questions say "decide after the pilot", but nothing tracked what the pilot is, when
it ends, or whether it covers what those questions need. Without that, the pilot can end
with some decisions still missing the evidence.

## Notes

**Scope (user, 2026-12-05):** "the pilot" means the **dataset part** only: the curation
round 2026-12-14 to 2026-12-22 ([D-015](../decisions.md#d-015), tentative; statistics in
`dataset/PILOT.md`). The **agent prototype** (2026-12-07 to 2026-12-18, [D-015](../decisions.md#d-015)) is a
separate piece of work about testing CampusAI ([AG-04](AG-04-gemma-hpc.md)): latencies,
expected durations, tool calling, the image index and so on. It will probably be an
extended GRASP with the image tooling ([AG-01](AG-01-own-agent-vs-grasp.md), leaning).
It is not part of this question.

**Intended content of the pilot (user, 2026-12-05; a plan, not a decision):**

- About **30 items** of varying difficulty; for now difficulty = hop count ([DS-13](DS-13-difficulty-levels.md), [DS-03](DS-03-hop-depth.md)).
- Try to make some **[DS-07](DS-07-related-entity-images.md) examples** (image shows an entity other than the subject of the question) to see whether they are possible.
- Cover **all datasets that have a data card** in `dataset/exploration/`: ReasonVQA, InfoSeek, RETINA, WikiVQABench, M3-VQA (plus own ideas, `manual`).

State as of 2026-12-05: one item, `m3vqa-hever-castle-county` (used for the metric runs
([LIT-03](LIT-03-kgqa-metrics.md), [DS-15](DS-15-gold-query-style.md)), gold style
([D-026](../decisions.md#d-026)) and the payload check ([IX-04](IX-04-index-payload.md))).
Pilot endpoint: live WDQS with frozen results ([D-031](../decisions.md#d-031)).

What other questions expect from the pilot:

| Question | Expected from the pilot |
| --- | --- |
| [DS-09](DS-09-generation-pipeline.md) | Test the protocol and tooling; acceptance rate, minutes per item, rejection reasons, yield per seed dataset |
| [DS-10](DS-10-dataset-size.md) | Dataset size depends on the curation progress |
| [FR-01](FR-01-research-questions.md) | Acceptance-rate target for H1 is set after the pilot |
| [DS-13](DS-13-difficulty-levels.md), [DS-03](DS-03-hop-depth.md) | Spread of difficulty (hops) over the 30 items; whether harder items are feasible |
| [DS-14](DS-14-question-labels.md) | Label spread, tag vocabulary |
| [DS-07](DS-07-related-entity-images.md) | Whether related-entity-image items can be made |
| [IX-03](IX-03-embedding-models.md) | Compare CLIP ViT-B/32, CLIP ViT-L/14, SigLIP 2, DINOv3, EmbeddingGemma 2 by top-k recall on the pilot items, then choose |
| [IX-01](IX-01-distractor-strategy.md), [IX-02](IX-02-distractor-count.md) | Distractor strategy and count, tried on pilot items (the [IX-03](IX-03-embedding-models.md) comparison needs them) |
| [DS-04](DS-04-endpoint-snapshot.md), [DS-08](DS-08-gold-answers.md) | Endpoint stability, freezing problems |
| [DS-09](DS-09-generation-pipeline.md), [RP-04](RP-04-repo-structure.md) | The pipeline that builds the whole dataset is finalised after the pilot ([D-029](../decisions.md#d-029)) |

**Proposed grounding measurement (2026-12-06; assistant suggestion, not decided):**
The Pakistan tower item raised a concern that the candidates may contain few visual
hard negatives, making grounding too easy ([IX-01](IX-01-distractor-strategy.md)); the item has not yet been measured
here. Try the following on the tower and several other entity types:

1. Build a modest shared pilot index with gold entities, same/related-class candidates
   and a small set of manually checked visually similar entities. Deduplicate entities and images;
   check that negative images really depict other entities.
2. For each query, record the gold entity's rank and aggregate Recall@1 and Recall@5;
   inspect the closest wrong entities, near-duplicate gold/query pairs and incompatible
   views. Report grounding separately from final answer accuracy.
3. Compare nested pools for the same queries and model: gold entities only, then add
   class-based candidates, then checked visually similar entities. Record pool sizes and composition,
   including any overlap, to see whether additions change ranks rather than just counts.
   Compare embedding models on the same pools ([IX-03](IX-03-embedding-models.md)).
4. Log candidates found, downloads, failures, retained candidates and elapsed time;
   shortlisting using class, graph or text before image download may reduce cost ([IX-02](IX-02-distractor-count.md)).
5. Use pilot/development observations to propose a policy, then freeze index membership
   and selection before final test evaluation. If mining visual neighbours, prefer an
   independent pool or the index image rather than repeatedly tuning on test query
   images; document model and selection bias. A high score is not proof of a shortcut,
   nor is a low score proof of useful difficulty.

Gaps and open points (assistant observations, not decided):

- With 1 of about 30 items done as of 2026-12-05, the [IX-03](IX-03-embedding-models.md) comparison and the distractor questions need more items; the model choice only means something once enough pilot items exist.
- Coverage of five datasets with about 30 items is about 6 per dataset (more if `manual` is included); a per-dataset or per-hop target is not defined.
- The pilot round (2026-12-14 to 2026-12-22) is 8 days at the user's part-time capacity; whether 30 items fit is not estimated (the first item took 20 minutes of curation).
- No end criterion: what counts as "pilot done", and which questions are resolved afterwards.

## Resolution

_Not resolved yet._
