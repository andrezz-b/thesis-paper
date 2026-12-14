---
id: DS-17
title: How are alternative Commons images for an entity found programmatically (Commons Query Service)?
area: dataset
status: open
phase: dataset
priority: medium
depends_on: []
informs: [DS-12, IX-04]
---

## Question

Can the Commons Query Service (SPARQL over Commons structured data) be used from our pipeline to find other images of an entity (e.g. an exterior view when the P18 shows the interior)? It needs an account and programmatic access is not officially supported; a workaround extracts the login cookie. Is it stable and legitimate enough, and what query finds suitable images (e.g. via `depicts`, P180)?

## Why it matters

[D-036](../decisions.md#d-036) allows an alternative Commons image as the index image when the P18 does not fit. The Wikidata-category route used by the pilot agent can return unrelated images; the supervisor suggested the Commons Query Service as more stable (meeting 2026-12-09).

## Notes

- 2026-12-14: Raised by the user to track and resolve. Not investigated yet. To check: how the account and cookie workaround works and its terms of use, rate limits, which Commons data covers the entity (how many files have P180 for it), and how results compare with the category route on the pilot items (e.g. `reasonvqa-yubileyny-patron-saint`).

## Resolution

_Not resolved yet._
