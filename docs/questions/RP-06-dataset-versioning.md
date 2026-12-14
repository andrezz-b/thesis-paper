---
id: RP-06
title: How is the dataset versioned, licensed and released?
area: repo
status: researching
phase: dataset
priority: low
depends_on: [RP-01]
informs: []
---

## Question

How are dataset versions tracked, under which licence are the questions and queries
released, and how is image attribution shipped?

## Why it matters

The dataset will be in a public repository ([D-011](../decisions.md#d-011)); results in the thesis must refer
to a fixed version.

## Notes

- The POC generates
  [`ATTRIBUTION.md`](https://github.com/andrezz-b/thesis-dataset-poc/blob/main/ATTRIBUTION.md)
  from Commons metadata.
- 2026-12-04: Images are served from a private Hugging Face dataset repo while
  working ([D-023](../decisions.md#d-023)). Open here: where the final release lives
  (public GitHub repo as in [D-011](../decisions.md#d-011), a public Hugging Face dataset
  in Parquet or WebDataset form, Zenodo for a DOI), and how the image files are
  shipped with it. The shared store has a manifest (`index/images.jsonl`) with the
  sha256 and licence of every file, which can feed `ATTRIBUTION.md`.
- 2026-12-05: Decided direction ([D-029](../decisions.md#d-029)): the full dataset is released on Hugging Face, built by a pipeline finalised after the pilot (questions, gold queries, query and index images, attributions). Still open: public or private, the licence of questions and queries, how versions are tagged (e.g. HF revisions), and whether a Zenodo DOI is also wanted.
- 2026-12-05: Versions use Hugging Face features (revisions and tags), [D-030](../decisions.md#d-030). Public or private and the licence of questions and queries are on the agenda of the supervisor meeting 2026-12-09 (`meetings/2026-12-09/notes.md`, items 5 and 6).
- The licence of the questions and queries can differ from the image licences.
- 2026-12-09 (supervisor meeting, as reported by the user): the dataset does not need to be public, but it should preferably be redistributable (linked to the image source rule, [D-034](../decisions.md#d-034)). Licence of questions and gold queries: the supervisor said it does not matter much and that most papers use CC BY; leaning CC BY 4.0 [Tentative, [D-033](../decisions.md#d-033)]. Image licences stay per file. Hugging Face (noted for the meeting): 100 GB for private repos, good scripting API; used for images now and probably the whole dataset later ([D-029](../decisions.md#d-029)). Open: whether to publish at release or keep private; the effect of CC BY-SA images (share-alike) on the published image set; Zenodo not planned.
- 2026-12-14 (user): CC BY applies to the questions and gold queries, images keep their existing per-file licences, the Hugging Face dataset stays private for now ([D-033](../decisions.md#d-033), decided). Still open: when and whether to make it public, and how CC BY-SA images affect the published image set (assistant question, not answered).
- 2026-12-14: the iNaturalist 2021 terms may forbid redistributing dataset images, which matters for species items (see [DS-12](DS-12-query-images-and-leakage.md)); CC BY-SA images (most GLDv2) bring share-alike for the published image set.

## Resolution

_Not resolved yet._
