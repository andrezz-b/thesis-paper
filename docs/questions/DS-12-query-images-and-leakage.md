---
id: DS-12
title: How are query images selected, and how is leakage prevented?
area: dataset
status: researching
phase: dataset
priority: medium
depends_on: []
informs: [IX-01, RP-01]
---

## Question

Which Commons photo becomes the query image for an entity, which quality rules apply,
and how is it ensured that the image or its metadata does not give the answer away?

## Why it matters

If the query image is identical to the index image, retrieval becomes trivial. If the
photo shows the name, the task becomes reading text.

## Notes

- Decided: query images are Wikimedia Commons photos of the same entity, different
  from the image in the index; Commons licences are followed and attributions are
  generated ([D-005](../decisions.md#d-005)).
- Open:
  - Source of candidates: P18 vs the entity's Commons category vs Commons
    structured data ("depicts", P180).
  - Quality filters.
  - Entities with only one image: probably excluded.
  - Near-duplicate photos (e.g. perceptual hash).
  - Visible text or logos naming the entity.
  - File names and captions must never reach the agent.
- 2026-11-07: ReasonVQA takes images from Visual Genome (objects linked to Wikidata via WordNet synsets) and Google Landmarks v2 (annotated with Wikimedia URLs that lead to Wikidata entities) (§3.1, App. 1.2). Licences of these images are not discussed in the paper. Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-12: RETINA's leakage controls (Sec. 3.1, App. A.1 to A.3): (1) the question refers to the depicted entity only by a demonstrative; (2) BM25 top-5 check on the question text (37 % retrievable before paraphrasing, 25 % after; those removed); (3) query images and document images from separate pools with a perceptual-hash duplicate check (hash size 8, distance <= 10); (4) human removal of questions solvable without the image, containing the answer, or with lexical or explicit image cues. User: since the user verifies all questions, (1) and (4) can become acceptance conditions; (2) and (3) are automatable (the hash check relates to the near-duplicate item above). Source: [Lee et al. note](../literature/lee2025breaking.md).
- 2026-11-28: WikiVQABench starts from a WIT image and takes the QNode of its article; it is not verified that the entity is the depicted object, and only annotators catch mismatches (§3.1, §3.5). Questions are written from the caption plus triples, so they can leak the entity class (Listing 2: "the temple in the image"); no leakage controls are reported. Contrast: we choose the entity first and then a photo of it ([D-005](../decisions.md#d-005)). Source: [WikiVQABench note](../literature/shbita2026wikivqabench.md).
- 2026-12-04: Image size rule: 960 px Commons thumbnail for all roles ([D-022](../decisions.md#d-022)). Checked: Commons thumbnails keep EXIF/XMP/comment fields (20 of 50 files had descriptive ones, some naming the entity, e.g. ImageDescription "Burg Lichtenfels"); they are removed losslessly at download ([D-024](../decisions.md#d-024)). Minimum size (300 px) and aspect ratio (3:1) are tentative in the protocol (AC-16).

## Resolution

_Not resolved yet._
