# Supervisor meeting 2026-12-09: metric run on the pilot item (T1)

Task from 2026-12-04: run SPINACH's (and GRASP's) scorer on the pilot item and on
variants, to see how label columns, duplicates and ASK are treated
([LIT-03](../questions/LIT-03-kgqa-metrics.md), [DS-08](../questions/DS-08-gold-answers.md), [DS-15](../questions/DS-15-gold-query-style.md)).

## Setup

- Item: `m3vqa-hever-castle-county`. Gold: `SELECT ?village ?villageLabel`, 1 row,
  `answer_vars: [village]`.
- Code: SPINACH `eval.py` (commit `65cf2a3`), GRASP `src/grasp/sparql/metrics.py`
  (commit `cd4b08b`). Scoring functions only, with synthetic predictions (no model output).

## F1 per variant (EM = 1 only when F1 = 1)

| Variant | SPINACH | GRASP |
| --- | --- | --- |
| gold vs gold | 1.00 | 1.00 |
| IDs only (no `villageLabel`) | **1.00** | **0.67** |
| extra label column | 1.00 | 1.00 |
| extra non-label column | 1.00 | 0.67 |
| column order swapped | 1.00 | 1.00 |
| variable renamed | 1.00 | 0.67 |
| labels instead of IDs | 0.00 | 0.67 |
| duplicate row | 0.67 | 0.67 |
| wrong entity / empty result | 0.00 | 0.00 |
| ASK instead of SELECT | 0.00 | 0.00 |

With a gold of ID columns only, both give 1.00 for extra label columns and extra columns.

## Findings

- **Label column in gold:** SPINACH ignores gold columns named `*Label` or
  `*Description` (a rule in the code, not in the paper), so it is harmless. GRASP counts
  them, so a prediction without the label column loses recall.
- **Extra predicted columns, column order, variable names, row order:** no effect in both.
- **Duplicate rows:** penalised as false positives (rows are never deduplicated).
- **Labels instead of IDs:** cannot score, because values are compared as whole cells.
- **ASK:** SPINACH scores any ASK/SELECT mix 0. GRASP scores a non-empty SELECT against
  an ASK gold as 1 unless `strict_ask` is set, so a trivial prediction can score.
- **Other differences:** with a gold of 2 or more rows, GRASP is more lenient on wrong
  or duplicate rows (0.67 vs 0.50). SPINACH crashes on empty vs empty (0/0). GRASP uses
  exact tuple matching above 1024 rows.

## Decisions and leanings

- **Decided ([D-025](../decisions.md#d-025)):** multi-column answers are allowed.
- **Agreed:** SPINACH's F1 and EM as the answer metric ([EV-01](../questions/EV-01-metrics.md) stays open for secondary metrics).
- **Leaning:** gold queries with ID columns only (no label service), and no ASK gold
  queries (rewrite as SELECT if a yes/no question is wanted). To be settled in [DS-15](../questions/DS-15-gold-query-style.md),
  together with the protocol and pilot item changes.

## For the meeting

1. Is the ID-only gold style acceptable, so the two metrics agree?
2. Is dropping ASK queries acceptable (no yes/no questions)?
3. Keep the `BIND(... AS ?entity)` in gold queries, or write the entity directly? ([DS-15](../questions/DS-15-gold-query-style.md))
