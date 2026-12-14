---
id: DS-08
title: How are gold queries and gold answers defined, frozen and verified?
area: dataset
status: researching
phase: dataset
priority: high
depends_on: [LIT-03, DS-04]
informs: [RP-03, EV-01]
---

## Question

What does a gold record contain (query, result, which columns), how are gold results
frozen in time, and how is each gold query checked for correctness?

## Why it matters

Evaluation compares the results of the predicted and gold queries ([D-007](../decisions.md#d-007)), so the gold
result defines what "correct" means.

## Notes

- Decided: execution-based evaluation ([D-007](../decisions.md#d-007)).
- Tentative (as in the
  [POC gold queries](https://github.com/andrezz-b/thesis-dataset-poc/blob/main/README.md)):
  the gold query hard-codes the depicted entity, e.g.
  `BIND(wd:Q219691 AS ?product)`. This keeps image grounding separately measurable.
- Open points:
  - **Answer columns:** which projected columns count. POC queries also project
    intermediate variables and labels.
  - **Snapshot:** store gold results with a date (see [DS-04](DS-04-endpoint-snapshot.md)).
  - **Verification:** the query runs and returns a non-empty, stable result; a human
    checks it; optionally an independently written second query gives the same
    result.
  - **Edge cases:** multiple valid answers, ties, yes/no questions (ASK queries).
- 2026-11-06: SPINACH gold queries are real queries run on the live Wikidata Query Service, kept only if non-empty and under 10 MB, with optimisation, formatting and `mwapi` clauses removed (§3, §3.1, App. C.3); no snapshot date is stated. Source: [SPINACH note](../literature/liu2024spinach.md).
- 2026-11-07: Possible shortcut (user idea, not decided): derive a first gold query from ReasonVQA items; recorded in [DS-09](DS-09-generation-pipeline.md). Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-08: KGVoyager failure analysis (App. F, Table 9): 18% of complete failures (28 of 156) are answer-representation errors, where the content is analogous to the gold but the form differs: result shape (20, e.g. extra label columns), SELECT instead of ASK (4), label instead of IRI (4). Relevant for which columns count and for yes/no questions. Source: [KGVoyager note](../literature/wisam2026kgvoyager.md).
- 2026-11-13: QAWiki writes each gold query "as generally as possible" (property paths such as `P131*/P17?/P30?` so the entity can be swapped) and allows several gold queries per question; gold returns identifiers only (§3.4, §4.1). User is unsure about both; recorded as options, not adopted. Its query tags no ties and incomplete (§3.5) are handled by exclusion here ([DS-09](DS-09-generation-pipeline.md)). Result-only scoring can credit a wrong query, especially for ASK (§4.4). Source: [QAWiki note](../literature/loustaunau2025qawiki.md).
- 2026-11-20: Ma et al.'s answer-derivability check (does the answer follow from the evidence? §4.1) supports verifying that the gold answer follows from the query result; for us this means running the gold SPARQL on the snapshot ([DS-04](DS-04-endpoint-snapshot.md)). Their mismatch finding comes from InfoSeek answers built from Wikidata triples but evaluated against Wikipedia (§3.1). Source: [Ma et al. note](../literature/ma2026identifying.md).
- 2026-12-04: First pilot item (`m3vqa-hever-castle-county`, curated 20 min, accepted by all 16 criteria on protocol 0.5.1) has the gold query `SELECT ?village ?villageLabel WHERE { BIND(wd:Q1132683 AS ?entity) ?entity wdt:P131 ?village . SERVICE wikibase:label {...} }`, `answer_vars: [village]`, so `villageLabel` is a helper column; frozen on live WDQS (1 row, 2026-12-02). Supervisor (2026-12-04): check how the metric treats such label columns by running it ([LIT-03](LIT-03-kgqa-metrics.md)), and consider simpler gold queries closer to existing datasets; the style question is split out as [DS-15](DS-15-gold-query-style.md). Answer columns stay open until both are done.
- 2026-12-04: Metric run done ([LIT-03](LIT-03-kgqa-metrics.md)). Which columns count: SPINACH ignores gold columns named `*Label` / `*Description` and counts all others; GRASP counts every gold column. Extra predicted columns are free in both. Order, variable names and row order do not matter in either. User leaning (not decided): gold has ID columns only, no label columns, which makes both metrics agree on columns. Multi-column answers are allowed (user, [D-025](../decisions.md#d-025)).
- 2026-12-04: Edge case yes/no (ASK): SPINACH scores any ASK/SELECT mix 0; GRASP scores a SELECT prediction against an ASK gold as 1 if it is non-empty (unless `strict_ask`), so a trivial prediction can score. User leaning (not decided): disallow ASK gold queries; if a yes/no question is wanted, it has to be rewritten as a SELECT. Whether to rewrite or skip such questions is to be decided during dataset creation (user).
- 2026-12-14: freezing plan: re-run all test-set gold queries in one pass and freeze the results with timestamp and endpoint before the agent evaluation ([D-038](../decisions.md#d-038), tentative; see [DS-04](DS-04-endpoint-snapshot.md)).

## Resolution

_Not resolved yet._
- 2026-12-04: Answer columns and the ASK edge case are settled by [D-026](../decisions.md#d-026) ([DS-15](DS-15-gold-query-style.md)): every projected variable is an answer column (entity IDs or literals), no label columns, no ASK (yes/no questions are rewritten as SELECT). The entity is written directly in the triple, no `BIND`. Still open here: snapshot ([DS-04](DS-04-endpoint-snapshot.md)), verification, ties and multiple valid answers.
