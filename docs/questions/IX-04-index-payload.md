---
id: IX-04
title: What does the index store per entity?
area: index
status: decided
phase: dataset
priority: low
depends_on: []
informs: [AG-02]
---

## Question

Which payload is stored with each vector (QID only, label, description), and how many
images per entity go into the index?

## Why it matters

Determines what the image tool returns to the agent.

## Notes

- Leaning: QID only. The agent can look up labels through SPARQL.
- POC payload: `{ qid, label, image }`. Answers are never stored in the index (see
  the conventions in the POC's
  [AGENTS.md](https://github.com/andrezz-b/thesis-dataset-poc/blob/main/AGENTS.md)).
- 2026-11-07: M3-VQA stores per entity the Wikipedia summary and the first page image (image corpus), plus at least 3 page sections (text corpus) (paper App. D.3, F.4). Source: [M3-VQA note](../literature/ma2026m3.md).
- 2026-11-08: OVEN's entity representation is the name (text) plus the first infobox image; a black image when the entity has none (§2 footnote 2, §3, §5.1). Infobox images exist for 2,032,340 of 6,063,945 entities. Source: [OVEN note](../literature/hu2023open.md).
- 2026-11-13: KnowCoL represents an entity by its Wikipedia description plus the mean embedding of its lead images, falling back to the text embedding when there is no image (Eq. 4, 5, 12). Contrasts with the QID-only payload we lean towards. Source: [KnowCoL note](../literature/zhou2025seeing.md).
- 2026-12-05: Checked Q1132683 (Hever Castle) on live WDQS: label "Hever Castle", description "Grade I listed country house in Hever, Kent, England, UK". The description answers the pilot item's question (village), so it is excluded. Pilot `distractors.json` already carries `label` per distractor.
- 2026-12-06: Pilot item `reasonvqa-yubileyny-patron-saint`: the P18 shows the interior, the query the exterior; whether a non-P18 file may be the single index image is raised in [DS-12](DS-12-query-images-and-leakage.md) (supervisor meeting question 12).
- 2026-12-09: the one-image-per-entity rule is relaxed for the pilot: when the P18 shows a different view than the query, an alternative image may be the index image, with fields recording why the P18 was not used and the alternative image ([D-036](../decisions.md#d-036), tentative; details in [DS-12](DS-12-query-images-and-leakage.md)). Still one index image per entity.
- 2026-12-14: the alternative index image is implemented in protocol 0.7 as the fields `p18_override_reason` and `index_image_alt`; the index image must stay a Commons file ([D-036](../decisions.md#d-036), tentative).

## Resolution

The index stores the QID and the English label per entity; the tool configuration decides whether the label is returned (possible ablation, no extra SPARQL query needed). Descriptions are never stored because they can contain the answer. One image per entity (P18); multiple images per entity are a limitation and discussion point. See [D-032](../decisions.md#d-032).
