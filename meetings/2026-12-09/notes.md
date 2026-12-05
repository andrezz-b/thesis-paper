# Supervisor meeting 2026-12-09: metric run (T1) and gold query style (T2)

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

## T2: gold query style (DS-15)

Task from 2026-12-04: collect gold queries from SPINACH, QAWiki and WDQL, compare how
they bind entities, use labels and project columns, and rewrite the pilot item's gold query
in the minimal style.

### Survey (regex counts over all queries)

Data: SPINACH dev + test (320), QAWiki v1 simple TSV (518, snapshot 2025-09-09), WDQL
test split, one sample per cluster (22,638, release 03-09-26).

| Feature | SPINACH | QAWiki | WDQL |
| --- | --- | --- | --- |
| Entity written directly as `wd:Q...` | 89% | 99% | 69% |
| `BIND(wd:Q... AS ?x)` | 0.9% | 0% | 2.1% |
| `SERVICE wikibase:label` | 37% | 0% | 0% (removed by GRASP's pipeline) |
| Label column projected | 31% | 0% | 44% (via `rdfs:label` joins) |
| Single answer column | 15% | 91% | 20% |
| ASK | 0% | 6.8% | 5.7% |
| `PREFIX` lines | 0.6% | 0% | 78% |

QAWiki is the most minimal (`SELECT ?obj WHERE { wd:Q7245 wdt:P1477 ?obj }`). SPINACH
queries are real forum queries with mixed style. The pilot style (`BIND` plus label
service) is rare in all three.

### Pilot item rewrite

`SELECT ?village WHERE { wd:Q1132683 wdt:P131 ?village }` returns the same `village` value
as the old query (re-frozen on live WDQS 2026-12-04, also a stability run on another day).
The gold query is not shown to the agent, so `BIND` only affects readability.

### Rule set (decided by the user, D-026)

- Entity written directly in a triple, no `BIND`.
- No label columns (no `SERVICE wikibase:label`, no `rdfs:label` join); labels are only
  looked up for display.
- Only answer columns projected (IDs or literals); `answer_vars` = all projected variables.
- No ASK; a yes/no question is rewritten as a SELECT question.
- `DISTINCT` only when needed; no `PREFIX` lines; no `ORDER BY`, `LIMIT` or
  `#defaultView` unless the question needs them.

### Follow-up done

- Protocol 0.6 (S-05, S-06, S-09, AC-06, new AC-17), changelog entry.
- `freeze`, `validate` and `review` check the style (`tools/gold_style.py`).
- `add-item` and `review-item` skills updated.
- Pilot item rewritten, re-frozen and re-reviewed on 0.6.
- Open: typed literals (counts, dates) must match the datatype in SPINACH's cell
  comparison, untested; a rule for when a yes/no rewrite is natural.

## Decisions and leanings

- **Decided ([D-025](../decisions.md#d-025)):** multi-column answers are allowed.
- **Agreed:** SPINACH's F1 and EM as the answer metric ([EV-01](../questions/EV-01-metrics.md) stays open for secondary metrics).
- **Decided ([D-026](../decisions.md#d-026)):** minimal gold style, ID columns only, no
  `BIND`, no ASK (see T2 above); settles [DS-15](../questions/DS-15-gold-query-style.md).

## For the meeting

1. Is the minimal, ID-only gold style (D-026) acceptable, so the two metrics agree?
2. Is rewriting yes/no questions as SELECT instead of ASK acceptable?
3. Is the entity written directly in the triple (no `BIND`) acceptable?
4. Typed literals (counts, dates): should the metric check be run before more items?
