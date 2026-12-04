---
id: LIT-03
title: Which evaluation metrics does the KGQA literature use, and how are they computed?
area: literature
status: researching
phase: dataset
priority: high
depends_on: []
informs: [EV-01, DS-15]
---

## Question

Which metrics do SPINACH, GRASP, KGVoyager and related work report, and how exactly
are they computed?

## Why it matters

Evaluation is execution-based ([D-007](../decisions.md#d-007)), but the details (which columns, ordering,
labels, multiple answers) decide how gold answers must be stored ([DS-08](DS-08-gold-answers.md)).

## Notes

- SPINACH introduced a row-major F1 over result tables; GRASP and KGVoyager adopt it.
  Need to understand how it handles extra columns, column order, labels vs IRIs and
  duplicate rows.
- Also seen: exact match, hits@1 (Mintaka), monetary cost, agent iterations, wall
  time (KGVoyager).
- GRASP reports errors where the question is ambiguous and both the gold and the
  generated query are reasonable; it asks for metrics that are more robust to this.
- 2026-11-06: SPINACH row-major metrics (§5.1): per-row recall ignores extra predicted columns (`|y_i ∩ y_j'| / |y_i|`), rows are matched by an optimal assignment (SciPy `linear_sum_assignment`, zero-recall matches disallowed), F1 = 2tp / (2tp + fp + fn), EM = 1 iff F1 = 1. Columns are compared as sets within a row, so column order does not matter. Baselines that return labels were compared on gold labels instead of IDs (App. D). Not stated: handling of duplicate rows. Still to check: GRASP and KGVoyager. Source: [SPINACH note](../literature/liu2024spinach.md).
- 2026-11-06: GRASP (§4.1): SPINACH's F1 modification (extra predicted columns are not penalised), exact F1 for results over 1,024 rows, ASK vs SELECT counts as 1 if semantically equivalent, samples with empty gold excluded. §4.4: ambiguous questions and different `LIMIT` clauses give unfairly low scores. Source: [GRASP note](../literature/walter2025grasp.md).
- 2026-11-07: M3-VQA scores each question as the IoU of the predicted and gold answer sets, with answer aliases (Wikidata) and a one-year margin for dates; the mean over questions is the final score (paper §4.3, App. G). Consideration only: a SPARQL result is also a set, and matching on Wikidata IDs would remove the need for aliases. Source: [M3-VQA note](../literature/ma2026m3.md).
- 2026-11-07: ReasonVQA scores free-text answers with exact match, substring and semantic similarity (all-MiniLM-L6-v2); multiple choice is plain accuracy (§4.3). This is answer-text based, not execution-based, and contrasts with [D-007](../decisions.md#d-007). Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-08: KGVoyager uses SPINACH's row-major F1 as GRASP does (§4.3) and does not define it again; it also reports cost, iterations and wall-clock time (Table 3), and tool calls and SPARQL executions per question (App. E). Its failure analysis shows result-shape mismatches ([DS-08](DS-08-gold-answers.md)). Source: [KGVoyager note](../literature/wisam2026kgvoyager.md).
- 2026-11-13: QAWiki reuses SPINACH's row-level recall, optimal row matching, F1 and EM unchanged (§4.1) and states two limits: rows are compared as sets so correct values in wrong columns count, and result-only scoring can credit a wrong ASK query (§4.4). Its Table 2 F1 does not follow from the summed TP/FP/FN in the same table (about 0.04 vs 0.164 for QAWiki Base), so F1 is probably averaged per question; not stated. Source: [QAWiki note](../literature/loustaunau2025qawiki.md).
- 2026-11-15: GRISP follows the GRASP evaluation protocol: row-wise F1 averaged over samples, and EM = 1 iff F1 = 1 (§4, Metric); no new definition. Reports average runtime per question next to F1 and EM (Tables 1, 2, 3). Source: [GRISP note](../literature/walter2026grisp.md).
- 2026-11-21: WikiKGQA 2026 ranks with macro QALD-F1 as defined by GERBIL QA (Walter and Bast 2026, §2). Definition (GERBIL QA paper, Usbeck et al. 2019, §5.2, and GERBIL's `FMeasureCalculator.calculateF1QALD`, not the challenge paper): per question P and R on a single-column answer set; gold and prediction both empty gives 1; gold non-empty and prediction empty gives P = 1, R = 0; then QALD-F1 = harmonic mean of macro P and macro R (plain GERBIL Macro F1 averages per-question F1). Differences to SPINACH F1: set of single values instead of matched rows (needs one answer column), abstaining gets P = 1 instead of 0, different aggregation, so it is generally higher on the same predictions (assistant reading). The paper claims both protocols coincide after single-column post-processing; the aggregation still differs. User: note only, QALD-F1 not planned; primary metric stays SPINACH/GRASP F1. Source: [GRASP/WikiKGQA note](../literature/walter2026grasp.md).
- 2026-12-04: Supervisor meeting: the metric has so far only been read, not run. Task: run SPINACH's evaluation code (and GRASP's variant) on the pilot item's gold result, with variants (extra label column, labels instead of IDs, swapped column order, duplicate rows, empty result, ASK vs SELECT), to see how it handles columns, especially label columns next to IDs. The pilot gold query projects `?village ?villageLabel` ([DS-15](DS-15-gold-query-style.md)). Closes the open points "duplicate rows" and "labels vs IRIs" above once done.
- 2026-12-04: Ran the real code on the pilot item `m3vqa-hever-castle-county` (gold `village` + `villageLabel`, 1 row) and on synthetic variants. SPINACH `eval.py` (commit `65cf2a3`) and GRASP `src/grasp/sparql/metrics.py` (commit `cd4b08b`), scoring function only, not the full pipelines. Scripts were in `/tmp/opencode/` (`t1_item.py`, `t1_grasp.py`, `t1_spinach.py`), not kept in the repo.
  - SPINACH code differs from the paper: gold columns whose variable name ends in `Label` or `Description` are dropped before scoring (`_compute_match_ratio`); cells are compared as whole dicts (type, value, lang/datatype), variable names are ignored; rows are not deduplicated; booleans are compared with `==`.
  - SPINACH on the pilot item (F1): gold vs gold 1.0; IDs only (no label column) 1.0; extra label column 1.0; extra non-label column 1.0; column order swapped 1.0; variable renamed 1.0; labels instead of IDs 0.0 (also 0.0 if the label is placed under the variable `village`); duplicate row 0.667; right row plus one wrong row 0.667; wrong entity 0.0; empty result 0.0; ASK true 0.0. On a 3-row synthetic gold, one extra copy of a row gives 0.857 and doubling all rows 0.667. A gold that has a duplicate row needs the prediction to repeat it (a deduplicated prediction scores 0.857).
  - **Duplicate rows (open point closed):** penalised as false positives, via the one-to-one row assignment.
  - GRASP (F1): the same as SPINACH except that it does **not** drop gold label columns. IDs only against the pilot gold gives 0.667 (recall 1/2 on the missing `villageLabel`); extra non-label column 0.667 and renamed variable 0.667 for the same reason; labels instead of IDs 0.667. With a gold reduced to IDs only, both give 1.0 for an extra label column and for two extra columns.
  - Other differences: GRASP counts a matched pair with zero overlap only as a false negative (SPINACH: false negative and false positive), so with a gold of 2 or more rows a wrong or duplicate prediction row scores 0.667 in GRASP and 0.5 in SPINACH (same on a 1-row gold). GRASP turns a non-empty SELECT prediction into "yes" for an ASK gold (and an empty one into "no") unless `strict_ask` is set; SPINACH scores any ASK/SELECT mix 0. GRASP scores empty vs empty as 1.0; SPINACH crashes (0/0 assertion). Above 1024 rows (gold or prediction) GRASP uses exact tuple matching, which penalises extra columns and column order (1100 rows with columns swapped: 0.0).
  - **Labels vs IRIs (open point closed):** neither metric can credit a label for an ID; a label column in the gold is ignored by SPINACH (naming convention `*Label`) and counted by GRASP.
  - Consequence for [DS-08](DS-08-gold-answers.md) and [DS-15](DS-15-gold-query-style.md): gold with ID columns only makes the two metrics agree on extra columns, column order, labels and ASK, apart from the zero-overlap and over-1024-row differences above.
  - Not run: QALD-F1, KGVoyager's code, real model predictions.

## Resolution

_Not resolved yet._
