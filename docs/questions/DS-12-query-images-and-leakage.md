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
- 2026-12-06: **[D-005](../decisions.md#d-005) is probably too strict; to be discussed with the supervisor (meeting 2026-12-09, question 11).** Assistant analysis, no decision yet. [D-005](../decisions.md#d-005) bundles three rules: (1) the query image is from Commons only, (2) it differs from the index image, (3) licences are followed and attribution recorded. It was inherited from the POC, which only used Commons and did not know the seed datasets. Only (1) blocks anything; (2) and (3) stay under every option.
  - **Options.** Option 1: any source with a recorded, redistributable licence, author and source URL (CC BY, CC BY-SA, CC0, PD); Commons stays the default. Option 2: any source for evaluation, but publish only redistributable images and ship the rest as references (IDs or URLs). Option 3 (smaller, assistant suggestion): Commons only, but accept dataset-supplied images when the Commons file is traceable. User leaning: option 1 or 2.
  - **Blocked by the Commons-only rule today (data cards in `dataset/exploration/`).** Encyclopedic-VQA: iNaturalist query images (about 89 % NC) fail, only landmark rows pass. InfoSeek: only GLDv2 rows pass (about 1/3 of human rows); non-Commons licences were never checked ("out anyway"). OVEN: GLDv2 only (5.6 % of the human set). M3-VQA: nothing of `images.zip` usable although 6 source datasets have permissive licences (e.g. FGVD CC BY 4.0); every item needs a new Commons image (S-03). WikiVQABench: 162 untitled images untraceable, to be dropped. RETINA: iNat/GLDv2 query images "not Commons-style". ReasonVQA is not affected (GLDv2 100 % Commons). The loss is mostly species (iNaturalist), cars, food and aircraft, where Commons has few well-labelled photos.
  - **Where [D-005](../decisions.md#d-005) is referenced and would change.** Docs: [D-005](../decisions.md#d-005) in `decisions.md` (needs a superseding D-NNN, not an edit), `THESIS.md` l. 134, [DS-09](DS-09-generation-pipeline.md) (l. 52, 60: licence condition; ReasonVQA landmark-only filter), `literature/skipped.md` (GLDv2 skipped "we take images from Commons"; reasoning to revisit), `meetings/2026-11-24/questions.tex` (cites only the "different photo" part). Dataset: `AGENTS.md` ("Commons only"), `PROTOCOL.md` principle 4, S-03, S-07, AC-08, AC-09 (via the `curation-protocol` skill, version bump), `RATIONALE.md`, `CHANGELOG.md`, `items/_template/item.yaml` and `item.yaml` of existing items (`commons_file`, `author`, `license`, `source_url` assume Commons), `tools/commons.py`, `tools/store.py`, `tools/image.py`, `tools/validate.py`, `mise run image`, `add-item` skill ("ask for a Commons file"), the cards' [D-005](../decisions.md#d-005) verdicts.
  - **Consequences if loosened (option 1).** (a) Item schema: a source-neutral image block (source name, file or URL, author, licence, source URL, retrieval date) instead of `commons_file`. (b) `tools/image.py` needs a non-Commons path (URL download plus manual licence entry, or an iNaturalist API lookup); the 960 px resize and metadata stripping ([D-022](../decisions.md#d-022), [D-024](../decisions.md#d-024)) must apply to all sources. (c) Leakage checks differ: iNat and dataset images have no Commons file name or description to strip, but may carry their own EXIF. (d) Licence check (AC-08) becomes a whitelist of redistributable licences; NC licences excluded. (e) Entity-image link: Commons P180/category evidence is lost for non-Commons photos, so the user must verify that the photo shows the entity (AC-10/AC-13 by eye). (f) Share-alike (CC BY-SA, most of GLDv2) applies to the published image set; to settle with the dataset licence ([RP-06](RP-06-dataset-versioning.md)). (g) Index image stays P18 (Commons), so the query image is always a different source from the index image, which makes AC-09 easier for non-Commons sources.
  - **Consequences if option 2.** Evaluation can use any image, but the public release has no images for some items; `fetch-images` style reconstruction ([RP-01](RP-01-image-storage.md)) and reproducibility need a documented fetch path, and linkrot is a risk. Licence still has to be recorded to know what is redistributable.
  - **Follow-up once decided (not done yet).** New decision superseding [D-005](../decisions.md#d-005) via the `thesis-description` skill; protocol bump via `curation-protocol`; re-open the "not usable" verdicts on the Encyclopedic-VQA, InfoSeek, OVEN, M3-VQA and WikiVQABench cards and recount usable rows per source; check non-Commons source licences that were marked "not checked"; update the tools and the item template. Until then the work continues under [D-005](../decisions.md#d-005) (GLDv2 and Commons-category items are unaffected).
- 2026-12-06: **Index image vs query view (pilot item `reasonvqa-yubileyny-patron-saint`; to be discussed with the supervisor, meeting 2026-12-09, question 12).** The entity's P18 (Yubileyny Sports Palace, [Main arena in1.JPG](https://commons.wikimedia.org/wiki/File:Main_arena_in1.JPG)) shows the building *interior*, the seed query image is the *exterior* at night. The two are different files ([D-005](../decisions.md#d-005) holds) but show different parts of the entity, so image retrieval from query to index would be unfair or impossible. The user passed AC-14 as `unsure` and, for now, used another Commons exterior ([Yubileyniy in SPB.jpg](https://commons.wikimedia.org/wiki/File:Yubileyniy_in_SPB.jpg)) as the index image, which deviates from S-07 ("index image = P18") and from [D-032](../decisions.md#d-032) ("one image per entity, the P18"). Not decided; the protocol does not define this case. Options (assistant suggestions): (1) reject the item when the P18 does not show the same kind of view; (2) allow a non-P18 Commons file as the index image, recorded as a deviation and uploaded to Wikidata P18 or not; (3) allow several index images per entity (contradicts [D-032](../decisions.md#d-032), which treats it as a limitation); (4) pick the query image so that it matches the view of the P18 (the seed image is then not used). Open sub-questions: how to decide "same kind of view" (manual AC, perceptual or CLIP similarity threshold?), and whether the index image may name the entity (the facade lettering "Дворец спорта Юбилейный" is visible in the chosen file; index images are not shown with the question). Related: [IX-04](IX-04-index-payload.md) (payload, one image per entity), [DS-07](DS-07-related-entity-images.md).

## Resolution

_Not resolved yet._
