---
id: LIT-01
title: Does a benchmark with image + question + gold SPARQL already exist?
area: literature
status: decided
phase: dataset
priority: high
depends_on: []
informs: [FR-01, DS-01, DS-09]
---

## Question

Is there already a dataset or benchmark that pairs an image and a question with an
executable gold SPARQL query (over Wikidata or another KG)? How does this thesis
differ from the closest work?

## Why it matters

The working assumption is that no such dataset exists. That claim motivates the
dataset part of the thesis, so it must hold up. The answer also shapes the research
questions ([FR-01](FR-01-research-questions.md)).

## Notes

Closest candidates found so far (details and links in
[`../related-work.md`](../related-work.md)). For each, check: is gold SPARQL
released? Is the entity in the image named in the text? Which KG? Multi-hop? Is an
image index with distractors provided? Are agentic systems evaluated?

- **M³-VQA** (ACL 2026): uses SPARQL over Wikidata (QLever) to extract answers,
  multi-entity and multi-hop, evaluates agentic retrieval. Closest so far; check
  whether the queries are released.
- **ReasonVQA** (ICCV 2025): 1–3 hop questions generated from Wikidata.
- **WikiVQABench** (2026): knowledge-grounded VQA from Wikipedia and Wikidata,
  multiple-choice.
- **KVQA** (AAAI 2019): persons, Wikidata, reference images for visual entity linking.
- **InfoSeek** (EMNLP 2023), **Encyclopedic-VQA** (ICCV 2023), **ViQuAE** (SIGIR 2022):
  entity-centric knowledge VQA; answers, not SPARQL.

Likely gap (to be confirmed): executable gold SPARQL + a shared image index with
distractors + evaluation of agentic text-to-SPARQL systems.

Expected output: a comparison table in `related-work.md` and a short gap statement in
`THESIS.md`.
- 2026-11-04 (supervisor meeting): visual knowledge graphs were suggested as
  inspiration for visual papers; see [LIT-05](LIT-05-visual-knowledge-graphs.md).
- 2026-11-07: M3-VQA checked (paper, GitHub repo, Hugging Face dataset). Released fields are question, answers, answer aliases, image entity names (labels, no Wikidata IDs), Wikipedia evidence sentences and URLs; there is no SPARQL and no QIDs. SPARQL was used only during construction of the parallel questions (paper §4.1); QLever was used for entity linking (App. D.2). So M3-VQA does not release image + question + gold SPARQL and contrasts with the planned dataset. Other candidates (ReasonVQA, WikiVQABench) are still unchecked. Source: [M3-VQA note](../literature/ma2026m3.md).
- 2026-11-07: KVQA checked (full paper). Gold answers come from SPARQL over Wikidata (RDF dump of 2018-05-05) but the queries are deliberately not released (S3, p. 8879). Entities are persons only, identified by face; no agentic system, baselines are memory networks. So KVQA does not release image + question + gold SPARQL and contrasts with the planned dataset. Source: [KVQA note](../literature/shah2019kvqa.md).
- 2026-11-07: ReasonVQA checked (paper, project page, demo, code repository). Wikidata, 1 to 3 hops, images from Visual Genome and Google Landmarks v2; the released items are question + answer (open-ended or multiple choice), SPARQL is used only to link objects and fetch facts (§3.1, App. 1.2). The project page and demo do not mention SPARQL, the code repository held only a LICENSE file on 2026-11-07, and the Hugging Face release (checked later the same day) has per question the main-entity QID, a route of QIDs, the last property and the hop count, but no SPARQL. Questions name the class ("this church"), there is no image index and only plain vision-language models are evaluated (§4.2). So ReasonVQA does not provide image + question + gold SPARQL and contrasts with the planned dataset. WikiVQABench is still unchecked. Source: [ReasonVQA note](../literature/tran2025reasonvqa.md).
- 2026-11-08: InfoSeek checked (full paper, [note](../literature/chen2023can.md)). The Wikidata split (1.3M) turns triples for 300 relations into questions with human-written templates (§3.2); each question comes from one triple, so single-hop. The depicted entity is not named (hypernym placeholder). No gold SPARQL is described or released. Only pipelines and end-to-end models are evaluated, no agent. Contrasts with our gold-SPARQL, agentic setup, like the other benchmarks above.
- 2026-11-08: OVEN checked (full paper, [note](../literature/hu2023open.md)). It is the standalone identification step: image + intent query (entity not named; annotators rewrote the human-set queries so no other object fits, App. 10.2) linked to one of 6,063,945 English Wikipedia entities (dump 2022-10-01). Output is an entity, no gold SPARQL, no KG reasoning, no agent; entities not shown in the image are left to follow-up work (InfoSeek). Contrasts with our setup. Possible source of example images and entities (user's view), but a lower one than ReasonVQA, whose multi-hop questions are linked through SPARQL. Source: [OVEN note](../literature/hu2023open.md).
- 2026-11-12: RETINA checked (full paper, [note](../literature/lee2025breaking.md)). Wikipedia text KB, not Wikidata; 120k generated training questions and a 2k human-curated test set; the question never names the depicted entity (demonstrative phrase), but there is no SPARQL or graph query, only a gold Wikipedia document; no agent, retrievers plus a fixed VILA-13B reader (Sec. 3, 5.1). Contrasts with our setup; relevant for the related-entity-image idea ([DS-07](DS-07-related-entity-images.md)).
- 2026-11-13: KnowCoL (Zhou et al., AAAI 2026, [note](../literature/zhou2025seeing.md)) does OVEN identification only: image + text query to a Wikidata QID, evaluated solely on OVEN (harmonic mean 38.8, Table 1). No SPARQL, no multi-hop questions, no agent. It uses Wikidata as a training signal (TransE embeddings of a 32,122-entity subgraph aligned with CLIP embeddings), not at inference. Contrasts with our setup. Source: [KnowCoL note](../literature/zhou2025seeing.md).
- 2026-11-15: Encyclopedic-VQA checked (full paper, [Encyclopedic-VQA note](../literature/mensink2023encyclopedic.md)). Knowledge base is free-form Wikipedia text (2M articles, snapshot 2022-08-13), not a graph; gold is an answer string plus the supporting Wikipedia section, no SPARQL (§4, §4.1). The subject is named only by its super category (§4). Single-hop, multi-answer and two-hop (chained through a bridge entity, §4.3); 1M triplets. No image index is released; the Google Lens experiment uses an external web-scale index (§5.3, App. C). Models get a fixed article or section in the prompt, no agent (§5). Contrasts with our setup.
- 2026-11-20: Ma et al. (ECCV 2026, [note](../literature/ma2026identifying.md)) audit InfoSeek and E-VQA and add a distractor entity to the query image; it is audit work, not an image + question + gold-SPARQL benchmark. Evaluation uses Wikipedia articles/evidence, no executable graph queries (§4, §6.1). It reports unsupported annotations in about 1% of E-VQA and 22% of InfoSeek and ambiguous questions in 59% and 47% (§3.1, §3.2). Contrasts with our setup. Source: [Ma et al. note](../literature/ma2026identifying.md).
- 2026-11-28: WikiVQABench checked (paper, arXiv HTML v1). 344 multiple-choice image questions kept from 2,369 LLM-generated candidates (14.5%) after human curation; built from WIT images and captions plus verbalised Wikidata triples of the article's entity (§3, §3.5). SPARQL is used only to fetch the triples of the QNode (§3.1); no gold SPARQL, no image index (distractors are LLM-written text answers), and only plain VLMs are evaluated (§5). So it does not provide image + question + gold SPARQL and contrasts with the planned dataset. The HF release was not checked. Source: [WikiVQABench note](../literature/shbita2026wikivqabench.md).
- 2026-11-28: after the evidence above and a discussion with the supervisor, the user confirmed the gap exists and the dataset is a valid contribution ([D-020](../decisions.md#d-020)).

## Resolution

No benchmark found releases image + question + executable gold SPARQL over Wikidata
with a shared image index with distractors and agentic evaluation. The closest works
(M³-VQA, ReasonVQA, WikiVQABench, KVQA, InfoSeek, Encyclopedic-VQA, OVEN, RETINA)
each lack gold SPARQL and/or the index and agent setting (see Notes). Confirmed with
the supervisor: the gap exists and the dataset is a valid contribution. See [D-020](../decisions.md#d-020).
