---
id: DS-01
title: Which question types will the dataset contain?
area: dataset
status: open
phase: dataset
priority: high
depends_on: [LIT-02]
informs: [DS-02, DS-03, DS-06, DS-09, DS-11, RP-03]
---

## Question

Which question types (and along which axes) does the dataset cover, and roughly in
what proportions?

## Why it matters

Drives which part of Wikidata is suitable ([DS-02](DS-02-wikidata-subset.md)), the hop depth ([DS-03](DS-03-hop-depth.md)), the
curation process ([DS-09](DS-09-generation-pipeline.md)) and the record format ([RP-03](RP-03-dataset-format.md)).

## Notes

- Initial ideas (before research): first order / single-hop, multi-hop, comparison,
  yes/no, list, count. To be formalised from [LIT-02](LIT-02-question-type-taxonomy.md).
- Decided: the depicted entity is never named in the question ([D-004](../decisions.md#d-004)).
- Comparison questions need two entities. With one image, the second has to be named
  in the text. Questions with a second image were dropped from the scope
  ([DS-06](DS-06-multi-image-questions.md), [D-021](../decisions.md#d-021)); at most a low-priority idea for
  comparison questions, not planned.
- Possibly quotas per type, so results can be reported per type.
- 2026-11-04 (supervisor meeting): types should be labelled per item ([DS-14](DS-14-question-labels.md)) and
  cover a difficulty range ([DS-13](DS-13-difficulty-levels.md)).
- 2026-11-07: M3-VQA builds parallel questions from human-written templates per relation type with category placeholders, and answers them with SPARQL on Wikidata (paper §4.1). Source: [M3-VQA note](../literature/ma2026m3.md).
- 2026-11-07: ReasonVQA's question types are defined by the Wikidata property and hop count only (no comparison, count or boolean); see [LIT-02](LIT-02-question-type-taxonomy.md). Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-13: QAWiki's answer-type categories (entity, entity-set, numeric, temporal, boolean, miscellaneous attribute; §3.1) are another possible axis; see [LIT-02](LIT-02-question-type-taxonomy.md). Source: [QAWiki note](../literature/loustaunau2025qawiki.md).

## Resolution

_Not resolved yet._
