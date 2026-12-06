---
id: IX-01
title: How are distractor images chosen for the image index?
area: index
status: researching
phase: dataset
priority: high
depends_on: [DS-02]
informs: [IX-02]
---

## Question

Which entities are added to the shared image index as distractors (noise) besides the
gold entities?

## Why it matters

Distractors decide how hard image grounding is. They can also serve as an evaluation
axis ([IX-02](IX-02-distractor-count.md), [FR-01](FR-01-research-questions.md)).

## Notes

- Initial idea: images of entities in the same or a closely related category.
- Options: same class (P31), sibling or parent classes, nearest neighbours in
  embedding space (hard negatives), random.
- Decided: one shared index ([D-006](../decisions.md#d-006)). The gold entities of one question then also act
  as distractors for the others.
- POC: 26 entities per example (1 gold + 25 of the same class). For the
  [egg chair](https://github.com/andrezz-b/thesis-dataset-poc/tree/main/examples/egg-chair)
  the gold entity was not in the top 5, which shows how hard look-alike distractors are.
- 2026-11-07: M3-VQA adds about 5 hard negatives per entity: embed Wikipedia summaries (all-mpnet-base-v2), take the 20 nearest with FAISS, sample 5 at random; retrieval runs over the whole constructed knowledge base (paper App. D.3). The similarity is textual, not visual. Leaning (user, not decided): choose distractors that are `instance of` the same class; text-similarity neighbours could be an additional distractor source. Source: [M3-VQA note](../literature/ma2026m3.md).
- 2026-11-07: KVQA's open-world setting uses all 69K reference identities as distractors for visual entity linking (§Knowledge Graph, §Approach); no hard-negative selection. Source: [KVQA note](../literature/shah2019kvqa.md).
- 2026-11-07: ReasonVQA has no image distractors; its distractors are answer choices (random dates within +-10 years, numbers in a range, literals of the same property; §3.2.2). If its items are reused ([DS-09](DS-09-generation-pipeline.md)), image distractors still have to be added. Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-08: OVEN's distractors are all other Wikipedia entities, no similarity-based selection; see [IX-02](IX-02-distractor-count.md) for the candidate-size effect (§6, Fig. 5). Source: [OVEN note](../literature/hu2023open.md).
- 2026-11-12: RETINA defines hard distractors as documents whose main entity matches the query image; once the visual shortcut is gone, MuKA retrieves them more often than the gold document on the unseen subset, and in 14.5 % of cases where one is retrieved, 78 % of those had only distractors in the top 5 (Sec. 5.2, Fig. 5). Supports look-alike distractors for the shared index. Source: [Lee et al. note](../literature/lee2025breaking.md).
- 2026-11-20: Ma et al. insert the distractor into the query image, not into an index (§5.1), so their results are not direct evidence for an index-distractor strategy. Source: [Ma et al. note](../literature/ma2026identifying.md).
- 2026-11-21: PMSR App. M: look-alike retrieved images lowered accuracy even with the oracle text present (86.6% to 78.7%); details in [LIT-04](LIT-04-distractor-literature.md). Source: [PMSR note](../literature/choi2025progressive.md).
- 2026-12-06: The Pakistan tower pilot item raised the user's concern that many Commons images may not yield visually similar distractors, so the index might find the gold entity too easily. This is a concern, not a measured result: the item's candidates and retrieval ranks have not been checked here. Multiple photos of the gold entity are not negative entities; same-class entities are not necessarily visually similar, and suitable negatives may vary by item. See [DS-16](DS-16-pilot-round.md) for a proposed pilot measurement and [IX-02](IX-02-distractor-count.md) for download cost.
  - Candidate approaches (assistant suggestions, not decided): same/related classes, manually checked visually similar entities, text or graph neighbours as a download shortlist, visual nearest neighbours from a downloaded image pool, a general entity pool, or a mixture. Visual mining depends on the model and existing pool; manually verify that negatives depict other entities and are not duplicates or mislabeled. A high score can also reflect near-duplicate gold/query photos, while incompatible views can cause unfair failures ([DS-12](DS-12-query-images-and-leakage.md)).

## Resolution

_Not resolved yet._
