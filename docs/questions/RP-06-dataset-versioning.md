---
id: RP-06
title: How is the dataset versioned, licensed and released?
area: repo
status: open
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
- The licence of the questions and queries can differ from the image licences.

## Resolution

_Not resolved yet._
