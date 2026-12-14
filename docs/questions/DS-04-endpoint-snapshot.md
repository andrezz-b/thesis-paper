---
id: DS-04
title: Which Wikidata endpoint and snapshot should be used (WDQS, QLever, dump)?
area: dataset
status: researching
phase: dataset
priority: high
depends_on: []
informs: [DS-02, DS-08, AG-02, AG-06]
---

## Question

Against which Wikidata endpoint or snapshot are gold queries built and agents
evaluated? The user wants a formal pros/cons comparison.

## Why it matters

Live Wikidata changes over time, so gold answers drift. Endpoint speed and timeouts
also affect the statistics for [DS-02](DS-02-wikidata-subset.md) and agent runs.

## Notes

Options (claims to verify):

- **Live Wikidata Query Service (WDQS):** official and current; query timeout
  (about 60 s); data changes continuously; the graph was reportedly split (scholarly
  articles moved to a separate endpoint), so check what is in the main graph.
- **QLever Wikidata endpoint (University of Freiburg):** very fast for large
  aggregates; used by GRASP and M³-VQA; check update frequency and whether a fixed
  snapshot can be referenced.
- **Local dump (e.g. own QLever instance):** fully reproducible; heavy
  (the full dump is billions of triples).

Whatever is chosen, gold results should be frozen with a date ([DS-08](DS-08-gold-answers.md)).
- 2026-11-06: SPINACH used the live Query Service (60 s limit); QLever on the latest dump failed for their ToG baseline (App. D). Source: [SPINACH note](../literature/liu2024spinach.md).
- 2026-11-06: GRASP uses the public QLever endpoints (§3) and builds its own entity and property search indices from two SPARQL queries per KG (§3.4; Wikidata: 85M entities, 6 GB index, Table 3); SPINACH uses the Wikidata search API. Leaning (user): the Wikidata search API is enough as a search tool, since the thesis is Wikidata-only ([D-003](../decisions.md#d-003)); not decided. Not checked: how the Wikidata API ranks results compared to GRASP's index. Source: [GRASP note](../literature/walter2025grasp.md).
- 2026-11-07: KVQA used a fixed Wikidata RDF dump (2018-05-05) as its snapshot (§Knowledge Graph). Source: [KVQA note](../literature/shah2019kvqa.md).
- 2026-11-13: QAWiki evaluates gold and predicted queries on the live Query Service in the same time frame and lists changing results as a limitation (§4.2, §4.4); no snapshot date. Source: [QAWiki note](../literature/loustaunau2025qawiki.md).
- 2026-11-21: Precedent: WikiKGQA 2026 fixes one Wikidata version (provided dump, 21B triples, or the challenge endpoint) so results match the evaluation version (§2); the GRASP authors load the dump into their own local QLever for control over load and limits, using no QLever-specific extensions (§3). Recorded as precedent; no change of leaning (user). Source: [GRASP/WikiKGQA note](../literature/walter2026grasp.md).
- 2026-12-04: The dataset pilot uses the live WDQS (gold result frozen 2026-12-02, protocol 0.5.1). Whether the SPINACH/GRASP text search indexes can be reused or must be rebuilt locally is tracked in [AG-06](AG-06-text-search-indexes.md); it interacts with this choice (a local QLever or dump would also allow a local index).
- 2026-12-05: Working decision for the pilot (user): live WDQS with gold results frozen with timestamp and endpoint, [D-031](../decisions.md#d-031) (tentative). The endpoint for the released dataset stays open, so the question stays `researching`.
- 2026-12-05 (T3 research, no decision, for the supervisor): a local QLever of the full dump is large: about 110 GB compressed download (5 to 7 h), about 20 billion triples, about 5 h indexing with about 20 GB RAM, about 500 GB index on disk (QLever `Qleverfile.wikidata`; this machine has 103 GB free). QLever has no `wbsearchentities`-like search, so the text search is independent of the SPARQL snapshot: the Wikidata API is always live, GRASP's prebuilt index is a 2026-03-30 snapshot, and an own index of the same dump needs the local QLever to build. The public QLever limits each IP to 30 s of query time per 60 s, which blocks GRASP's full index queries. Details and measurements: [AG-06](AG-06-text-search-indexes.md). KGVoyager's feasibility study (Table 2) could not build the Wikidata class or entity index on the okn.us endpoints (Jena failed, QLever timed out), and Wikidata does not use `rdf:type` (App. B); a failure of that endpoint, not of the method, and the method is not used here ([D-003](../decisions.md#d-003)). Source: [KGVoyager note](../literature/wisam2026kgvoyager.md).
- 2026-12-09 (supervisor meeting, as reported by the user): no local QLever, as the full dump (about 500 GB index) is too large for the user's machine ([D-035](../decisions.md#d-035)). Remaining options: live WDQS with dated, frozen gold results ([D-031](../decisions.md#d-031), still tentative) or the public QLever. Whether the supervisor explicitly agreed to live WDQS for the release was not reported; asked back.
- 2026-12-14 (user): plan is to re-run all test-set gold queries on live WDQS in one pass, freeze the results, and only then run the agent on the test set, [D-038](../decisions.md#d-038) (tentative). The agent can only reach what WDQS held at its run time, so a gold result and a later agent query can differ if Wikidata changed in between; the one-pass freeze plus a dated record bounds this. Not yet discussed with the supervisor.
- 2026-12-14 (user): the plan to re-run and freeze all test-set gold queries before the agent runs is confirmed ([D-038](../decisions.md#d-038), decided). The endpoint for the release (live WDQS vs QLever) is not stated separately; the question stays `researching`.

## Resolution

_Not resolved yet._
