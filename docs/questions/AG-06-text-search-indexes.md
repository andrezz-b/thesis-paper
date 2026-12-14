---
id: AG-06
title: Which text search indexes (entities, properties) does the agent use, and how are they provided locally?
area: agent
status: researching
phase: dataset
priority: medium
depends_on: []
informs: [AG-01, AG-02]
---

## Question

The agent needs entity and property search. Can the indexes of SPINACH (Wikidata search
API) and GRASP (own prefix-keyword and embedding indexes, prebuilt) be reused, or must
they be rebuilt and served locally, and at what cost?

## Why it matters

Search quality decides whether the agent can ground entity and property IDs
([AG-02](AG-02-tool-set.md): removing search lowers SPINACH's F1 from 46.4 to 25.3). A local index
also matters for reproducibility, rate limits and a possible offline setup
([DS-04](DS-04-endpoint-snapshot.md), [AG-04](AG-04-gemma-hpc.md)). Currently it is unknown how these indexes are built, where they come from
and how they would run locally.

## Notes

- 2026-12-04: Raised in the supervisor meeting; the user states that this is "all an
  unknown" at the moment.
- Known so far (from notes, not verified by running anything): SPINACH uses the
  Wikidata search API; GRASP builds its entity and property indexes from two SPARQL
  queries per KG (Wikidata: 85M entities, 6 GB index) and releases the code and indices
  ([DS-04](DS-04-endpoint-snapshot.md) 2026-11-06, [AG-01](AG-01-own-agent-vs-grasp.md)). Leaning (user, from [DS-04](DS-04-endpoint-snapshot.md)): the Wikidata search API
  is enough; not decided and not checked against GRASP's index.
- Options (not decided): (a) Wikidata search API; (b) reuse GRASP's prebuilt indexes;
  (c) build an own local index (from SPARQL or a dump), e.g. with BGE-M3 embeddings
  from CampusAI ([AG-04](AG-04-gemma-hpc.md)).
- Plan: see the task list in the supervisor-meeting notes: find how both are built and
  whether prebuilt files can be downloaded, try a local build on a slice (time, size,
  RAM), and compare search quality for the entities and properties of the existing
  items.
- 2026-12-05 (T3, assistant ran everything below; scripts and data in `/tmp/opencode/t3/`,
  not in the repo; no decision, to discuss with the supervisor):
  - **SPINACH:** live Wikidata API `wbsearchentities` (`wikidata_utils.py`, `search_span`);
    one `search_wikidata(string)` call returns the top 8 items plus the top 4 properties,
    each with label, ID, description and datatype (`part_to_whole_parser.py`).
  - **GRASP (commit `cd4b08b`, v0.7.0) differs from the paper:** built with the
    `search-rdf` library; entities use a **fuzzy** index, properties an **embedding**
    index (the prebuilt one uses Qwen3-Embedding-0.6B, not mxbai). Data comes from the SPARQL
    queries in `queries/` (`grasp data`, `grasp index`).
  - **Prebuilt index is public:**
    `https://ad-publications.cs.uni-freiburg.de/grasp/kg-index/wikidata.tar.gz`, 5.4 GB
    (built 2026-03-30), 15 GB unpacked (entities data 11 GB + fuzzy index 3.8 GB, properties
    297 MB embeddings), 91.9M entity items, 12.9k properties (not 85M as in the paper).
    Download took 15 min, unpack 1 min, load about 2 s, about 3 GB RAM. The tarball holds
    only entities and properties (no classes or literals). Needs Python 3.12 and the
    dependencies (install about 10 min); property queries also need the embedding model from
    Hugging Face (one-time download), and embedding a query on CPU takes about 0.25 s.
  - **Public QLever cannot rebuild it:** the endpoint allows 30 s of query time per 60 s per
    IP (HTTP 429). GRASP's property index query (usage-count score) is rejected even alone;
    the prebuilt entity query scores every entity by its triple count over the whole graph.
  - **Local build on a slice** (public QLever, my own cheaper queries): 1,025,187 entities
    with at least 10 sitelinks: data 4.6 s + fuzzy index 5.4 s, 1.2 GB RAM, 150 MB (extrapolates
    linearly to about 15 GB for all entities, matching the prebuilt size; a full rebuild needs
    a local QLever, see [DS-04](DS-04-endpoint-snapshot.md)). 14,107 properties with
    Qwen3-Embedding-0.6B on CPU (16 cores): 454 s, 3.6 GB RAM, 320 MB. The entity download was
    cut off by the QLever budget, so the slice is the top by sitelinks, not random.
  - **Search quality, API vs GRASP prebuilt** (592 queries: label, lowercase, first alias and
    some hand-written phrasings for 163 entities and 66 properties; targets are the gold
    entities and properties of 150 random WikiWebQuestions dev questions plus the pilot item
    and the four POC examples; hit = gold ID in the top 10): entities API @1 0.89 / @10 0.99,
    GRASP @1 0.93 / @10 0.98; properties API @1 0.92 / @10 1.00, GRASP @1 0.90 / @10 1.00.
    Of 445 entity queries 8 are found only by the API (prefix and short forms such as "Hever",
    accents such as "Michael Bublé", abbreviations "CA", "AU") and 4 only by GRASP (case
    ("nintendo", "simba"), "Mount St. Helens"). Caveats: mostly exact labels and aliases
    (easy); only 20 agent-style phrasings (4 for entities); popular WWQ entities; GRASP's
    index is a 2026-03-30 snapshot; a few of my guessed IDs for the POC entities were wrong
    (Q37156 is IBM), the queries used the real labels.
  - **API rate limit measured** (60 sequential calls per pace, descriptive User-Agent, one
    IP, anonymous): pause 0.5 s gave 20 OK and 40 HTTP 429; 0.1 s gave 10 OK and 50 429; no
    pause gave 60 429. The reply is "too many requests" with `Retry-After` 1 to 55 s: a burst
    of about 20 calls, then blocked for up to a minute, so about 0.5 to 1 call per second
    sustained. The 592-query comparison took 59 min (about 6 s per query, a successful call
    takes 0.2 s) because of this. Limit is per IP; authenticated access not tested.
  - **Local QLever has no search API:** nothing like `wbsearchentities`; GRASP's indexes are
    separate `search-rdf` structures built from SPARQL results. A local QLever would only be
    the data source (and would allow GRASP's score query to run). Full Wikidata on QLever
    (Qleverfile.wikidata): about 110 GB compressed download (5 to 7 h), about 20 billion triples,
    about 5 h indexing, about 20 GB RAM, about 500 GB index on disk (this machine has 103 GB
    free). A text index of your own snapshot is independent of the SPARQL snapshot; the API is
    always live, the GRASP prebuilt index is 2026-03-30.
  - **Options with costs:** (a) API: no setup, same measured quality, but rate-limited, live,
    needs internet, no parallel runs. (b) prebuilt GRASP index: 5.4 GB download, 15 GB disk,
    about 3 GB RAM, no rate limit, fixed snapshot, offline after fetching the embedding model.
    (c) own index: needs a local QLever for a full entity set, only a popularity slice is cheap.
    Assistant leaning, not decided: API with a cache for the prototype, (b) for experiments,
    (c) only if [DS-04](DS-04-endpoint-snapshot.md) needs a frozen snapshot or offline runs. Offline HPC would also need a
    local model, since CampusAI is reachable only through the DTU VPN ([AG-04](AG-04-gemma-hpc.md)).
  - **Not checked:** authenticated API limits, WDQS limits under agent load, real agent
    search strings (the prototype will log them, see [AG-04](AG-04-gemma-hpc.md)), GRASP's fuzzy index on the thesis items'
    obscure entities.

- 2026-12-05 (user, desync risk; not decided): if the agent uses GRASP's prebuilt index
  (2026-03-30 snapshot) together with live WDQS ([D-031](../decisions.md#d-031)), the two can drift apart: entities created
  after the snapshot are missing from the index, and renamed, merged or deleted entities
  have other labels or aliases. The gold query still runs on WDQS, but the agent might not be
  able to find the gold entity (or an entity on the answer path) through search, so the
  item fails for a reason unrelated to the agent. The Wikidata API stays in step with live
  WDQS, the image index is our own, and properties rarely change. Consequences to discuss:
  (1) a possible new acceptance criterion for the dataset ([DS-09](DS-09-generation-pipeline.md)): the gold entity and the
  entities and properties on the answer path are findable by their label in the search index
  used (rank within the returned top k); an item that fails is rejected or flagged; the
  criterion would have to be re-run if the index or snapshot changes; (2) a limitation for
  the thesis discussion: search results come from a snapshot that differs from the live
  graph, and a label-based findability check does not prove that the agent's own search
  phrasings find the entity ([EV-01](EV-01-metrics.md) and the prototype logging, [AG-04](AG-04-gemma-hpc.md)). Not checked: how many entities were
  created or renamed since 2026-03-30; whether the pilot item's entity is in the index.
- 2026-12-09 (supervisor meeting, as reported by the user): (8) the supervisor suggests a permanent API cache (every Wikidata API search response stored and reused) to try in the agent prototype; otherwise use GRASP's prebuilt index with additional entity checks when constructing the dataset. (10) The findability checks (gold entity and answer-path entities and properties findable in the index used) are an accepted approach; the snapshot mismatch is listed as a limitation. (9) No local QLever (too large for the user's machine). Recorded as [D-035](../decisions.md#d-035) (tentative: the choice between cache and prebuilt index depends on the prototype). Open: what the cache key is and how stale entries are handled, the prototype's logging of rate limits and mismatches (idea from the meeting notes, not discussed).
- 2026-12-14 (user): will track mismatches (search index vs live WDQS) and rate-limit behaviour in the prototype. User's expectation: a permanent cache means running the test set twice, once to fill the cache and once as the normal run. Assistant correction: this only works if the agent issues (nearly) the same search strings in both runs. LLM agents are not deterministic, so the second run will also ask new strings, and every cache miss goes to the live API with its rate limit (about 0.5 to 1 call per second). So the cache fills over several runs, hits grow with repeats, and a run with a warm cache is faster and not identical in conditions to a cold run. Options: a strict replay mode (cache-only, misses reported) for the scored run; fixed temperature or seeds; budget the first run's time (at about 6 s per query under rate limits). Not decided. The user left the findability rule (top-k, reject vs flag) open; it relates to the desync note above and the new acceptance criterion in [DS-09](DS-09-generation-pipeline.md).
- 2026-12-14 (user): findable means top 10 ([D-035](../decisions.md#d-035)); cache warm-up is a thesis limitation; the prototype reports cache hits and misses next to rate-limit events and index mismatches. Reject-or-flag for items that fail the findability check is still open.
- 2026-12-14 (user): items failing the findability check are flagged, not rejected.
- 2026-12-14 (user): cache hits and misses are run diagnostics, not reported metrics ([EV-01](EV-01-metrics.md)).

## Resolution

_Not resolved yet._
