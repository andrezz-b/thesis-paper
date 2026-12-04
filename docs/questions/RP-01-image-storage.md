---
id: RP-01
title: Where are images stored?
area: repo
status: decided
phase: dataset
priority: high
depends_on: []
informs: [RP-06]
---

## Question

How are index images and query images stored and distributed for the (public) dataset
repository?

## Why it matters

Affects repository size, reproducibility and licence compliance.

## Notes

- Options:
  - commit to git (the
    [POC](https://github.com/andrezz-b/thesis-dataset-poc/tree/main/examples) commits
    512 px thumbnails);
  - git-LFS;
  - Google Drive or similar;
  - store only Commons URLs and fetch them with a reproducible download script plus a
    local cache.
- Assistant suggestion (not decided): URLs + script + cache, which keeps the repo
  small and attribution exact.
- 2026-12-04: Options compared with the user; Google Drive (about 10 GB shared with
  Gmail, slow for thousands of small files) and Git LFS (1 GB free) were dropped in
  favour of Hugging Face (100 GB private free, files per folder under 10k, under 100k
  per repo; source: huggingface.co/docs/hub/storage-limits). Decided in
  [D-023](../decisions.md#d-023).
- The repo will be public ([D-011](../decisions.md#d-011)). Commons licences (often CC BY-SA) allow
  redistribution with attribution.

## Resolution

Query and index images stay in the item folders in git; distractor images go into a
shared store (once per Commons file), mirrored to a private Hugging Face dataset repo;
all images are 960 px Commons thumbnails. The place of the final public release moves to
[RP-06](RP-06-dataset-versioning.md). See [D-022](../decisions.md#d-022), [D-023](../decisions.md#d-023).
