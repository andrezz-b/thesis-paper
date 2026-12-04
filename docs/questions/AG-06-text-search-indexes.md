---
id: AG-06
title: Which text search indexes (entities, properties) does the agent use, and how are they provided locally?
area: agent
status: open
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

## Resolution

_Not resolved yet._
