---
id: DS-15
title: How simple or human-readable should the gold queries be?
area: dataset
status: open
phase: dataset
priority: medium
depends_on: []
informs: [DS-08, RP-03, EV-01]
---

## Question

Should gold queries be minimal and close to the gold queries of existing KGQA
datasets (SPINACH, QAWiki, WDQL), or written for human readability as the current
protocol does (an `?entity` variable bound with `BIND`, `SERVICE wikibase:label` for
label columns, helper columns outside `answer_vars`)?

## Why it matters

The gold query is the reference for execution-based evaluation ([D-007](../decisions.md#d-007)). Extra columns and
label columns change what the result table looks like and how the row-major F1 treats
it ([LIT-03](LIT-03-kgqa-metrics.md), [DS-08](DS-08-gold-answers.md)). Closer alignment with existing datasets also makes the
dataset easier to compare and to explain. The protocol (S-05, AC-06) and the existing
pilot item follow the current style and would need a re-check if the style changes.

## Notes

- 2026-12-04: Supervisor meeting. The pilot item `items/m3vqa-hever-castle-county` was
  written by an agent following the current protocol (S-05) and is "for humans": `BIND(wd:Q1132683 AS ?entity)` is redundant (the entity could be written directly in the triple), and
  `SERVICE wikibase:label` adds label columns (`villageLabel`) that are probably not needed.
  The supervisor asked whether the queries should be simpler and aligned with existing
  KGQA datasets. Dataset protocol 0.5.1 (S-05) currently says: bind the entity with
  `BIND`, use the label service for readability, helper columns allowed but outside
  `answer_vars`. Related: the user is unsure about QAWiki's general style
  ([DS-08](DS-08-gold-answers.md), 2026-11-13).
- Options (not decided): (a) keep the current readable style; (b) minimal style: entity
  written directly in the triples, only answer columns projected (IDs), no label
  service; (c) minimal queries stored, labels added only when displaying.
- Plan: collect gold queries from SPINACH, QAWiki and WDQL, compare their
  patterns, and run the SPINACH metric on label-column variants ([LIT-03](LIT-03-kgqa-metrics.md)) before deciding.
  If the style changes, update the protocol with the `curation-protocol` skill and
  re-review the pilot item.
- 2026-12-04: Metric result ([LIT-03](LIT-03-kgqa-metrics.md)): on the pilot item a gold `villageLabel` column is ignored by SPINACH's scorer (name ends in `Label`) but counted by GRASP's (IDs only scores 0.667 against it). With ID columns only in the gold, both metrics agree on extra columns, column order, variable names and ASK handling. User leaning (not decided): option (b) or (c) for the labels, i.e. no label columns in gold; ASK gold queries disallowed (a yes/no question has to be rewritten as a SELECT). The `BIND(... AS ?entity)` point is not discussed yet.
- 2026-12-04 (user): no change to the protocol or the acceptance criteria yet. When resolving this question, also update PROTOCOL.md (S-05, AC-06, the `boolean` answer type in `labels.answer_type`, `answer_vars` becoming all projected variables), via the `curation-protocol` skill, and rewrite and re-review the pilot item `m3vqa-hever-castle-county` (gold query, `gold_result.json`, criteria).

## Resolution

_Not resolved yet._
