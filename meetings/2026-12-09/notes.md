# Supervisor meeting 2026-12-09: metric run (T1), gold query style (T2) and text search indexes (T3)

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

## Image embedding model (IX-03)

Not decided; to be chosen after a run on the pilot items. Working default: CLIP ViT-B/32 (POC).

| # | Candidate | Type | Why |
| --- | --- | --- | --- |
| 1 | CLIP ViT-B/32 | image-text | POC baseline, cheap |
| 2 | CLIP ViT-L/14 | image-text | literature default (OVEN, M3-VQA) |
| 3 | SigLIP 2 | image-text | used by PMSR, newer than CLIP |
| 4 | DINOv3 (or DINOv2) | image only | likely good at image-to-image instance retrieval; not used in the notes' papers |
| 5 | EmbeddingGemma 2 | multimodal (text, image, video, audio) | recent Google model; MIEB-lite 65.67 per model card, no instance retrieval result, not verified beyond the card |

Plan: top-k recall of the entity's index image per query image, same distractors for all
models. Literature: no paper in the notes compares image encoders systematically.
Jina and Qwen3-VL-Embedding left out (heavy). Details: [IX-03](../questions/IX-03-embedding-models.md).

## T3: text search indexes (AG-06, DS-04, AG-02)

Task from 2026-12-04: how do SPINACH and GRASP get their entity and property search, can it
be reused, and what does it cost? Everything below was run or read on 2026-12-05
(details and caveats in [AG-06](../questions/AG-06-text-search-indexes.md)). No decision.

- **SPINACH:** live Wikidata API `wbsearchentities`; one call returns the top 8 items and
  top 4 properties (label, ID, description, datatype).
- **GRASP:** its own `search-rdf` indexes (entities: fuzzy; properties: embeddings with
  Qwen3-Embedding-0.6B). The paper's description is outdated. Prebuilt Wikidata index is
  public: 5.4 GB download (built 2026-03-30), 15 GB unpacked, 91.9M entities, about 3 GB RAM,
  loads in 2 s.
- **KGVoyager:** indexes classes only and assumes `rdf:type`, which Wikidata does not use;
  its build failed on the okn.us Wikidata endpoints. Not an option for us.
- **Local build on a slice:** 1M entities: 10 s, 1.2 GB RAM, 150 MB (about 15 GB for all
  entities). 14k properties with embeddings on CPU: 454 s, 3.6 GB RAM. The public QLever
  rejects the full index queries (30 s of query time per 60 s per IP).

### Search quality (592 queries, gold ID in top 10)

| | API @1 | API @10 | GRASP @1 | GRASP @10 |
| --- | --- | --- | --- | --- |
| Entities (445) | 0.89 | 0.99 | 0.93 | 0.98 |
| Properties (147) | 0.92 | 1.00 | 0.90 | 1.00 |

Equal quality on labels, aliases and some phrasings. The API wins on prefixes, accents and
abbreviations (8 queries), GRASP on case (4). Caveat: mostly easy queries, popular entities.

### Wikidata API rate limit (measured)

Sequential calls: about 20 succeed, then HTTP 429 with `Retry-After` up to about 55 s; about
0.5 to 1 call per second sustained, per IP. The 592-query run took 59 min instead of a few
minutes. Stacks with the unknown CampusAI limits ([AG-04](../questions/AG-04-gemma-hpc.md)).

### Local QLever (DS-04)

Not needed for search quality. It has no search API (the text index is separate). Full
Wikidata: about 110 GB download, about 20 billion triples, 5 h indexing, about 500 GB index.
It would freeze the SPARQL snapshot; the text search is independent of it (API live, GRASP
prebuilt 2026-03-30).

### Desync risk (GRASP index with live WDQS)

The prebuilt index is from 2026-03-30, WDQS is live. Entities created later are missing and
renamed ones differ, so the agent may fail to find a gold entity for reasons unrelated to its
quality. The API is live and not affected. Possible new acceptance criterion (gold and
answer-path entities and properties findable in the index used) and a limitation to discuss.

### Options (assistant leaning, not decided)

(a) API with a cache; (b) GRASP's prebuilt index (15 GB, no rate limit, fixed snapshot);
(c) own index (needs a local QLever for a full entity set). Idea: the agent prototype counts
endpoint errors and rate limits, runs the prebuilt index in parallel on each search and logs
mismatches, with observability added to the loop ([AG-04](../questions/AG-04-gemma-hpc.md)).

## Query image source (D-005, DS-12)

Not decided. D-005 bundles three rules: query images come from Commons only, the query
image differs from the index image, and licences are followed with attribution. Only the
first blocks the seed datasets (details and consequences in [DS-12](../questions/DS-12-query-images-and-leakage.md)).

- **Blocked now:** Encyclopedic-VQA, InfoSeek and OVEN iNaturalist/Cars/Food rows, all of
  M3-VQA's `images.zip`, WikiVQABench's 162 untitled images. GLDv2 rows (ReasonVQA, OVEN,
  InfoSeek, Encyclopedic-VQA landmarks) pass.
- **Option 1:** any source with a recorded, redistributable licence, author and source URL
  (CC BY, CC BY-SA, CC0, PD). Commons stays the default.
- **Option 2:** any source for evaluation, but publish only redistributable images and ship
  the rest as references.
- Kept in both: query image differs from the index image, no near-duplicate (AC-09).
- Assistant leaning, not decided: option 1 first, option 2 only if too few items remain.

## For the meeting

1. Is the minimal, ID-only gold style (D-026) acceptable, so the two metrics agree?
2. Is rewriting yes/no questions as SELECT instead of ASK acceptable?
3. Is the entity written directly in the triple (no `BIND`) acceptable?
4. Typed literals (counts, dates): should the metric check be run before more items?
5. Release: should the Hugging Face dataset be public at release (RP-06)?
6. Licence for the questions and gold queries (image licences stay per file): CC BY-SA, CC0 or other (RP-06)?
7. Image embedding model: is comparing these five on the pilot and choosing afterwards fine, or should another candidate be included (IX-03)?
8. Text search for the agent (AG-06): API with cache, GRASP's prebuilt index, or an own
   index? The API allows only about 0.5 to 1 call per second per IP; search quality is equal.
9. Should the agent prototype log rate limits and compare API vs prebuilt index on real
   agent queries, and is a local QLever (about 500 GB) for a frozen snapshot worth it (DS-04),
   or is live WDQS with dated gold results enough?
10. Using GRASP's index (2026-03-30) with live WDQS can desync: new, renamed or merged
    entities may be missing from the index. Add an acceptance criterion that the gold entity
    and answer-path entities and properties are findable in the index used, and list the
    snapshot mismatch as a limitation (AG-06, DS-09)?
11. Query images (D-005, DS-12): may a query image come from a non-Commons source with a
    recorded, redistributable licence (option 1), or should the dataset also use images we
    cannot redistribute and publish references only (option 2)? Does the licence of the
    published dataset change if iNaturalist photos are included?
