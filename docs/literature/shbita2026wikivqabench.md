---
key: shbita2026wikivqabench
title: "WikiVQABench: A Knowledge-Grounded Visual Question Answering Benchmark from Wikipedia and Wikidata"
authors: ["Basel Shbita", "Pengyuan Li", "Anna Lisa Gentile"]
year: 2026
venue: "arXiv.org"
url: "https://arxiv.org/abs/2605.21479"
pdf: "https://arxiv.org/pdf/2605.21479"
arxiv: "2605.21479"
doi: "10.48550/arXiv.2605.21479"
s2_id: "3ae28a76e467a053607b44ea9c1c5db8918a2ea9"
code: "https://github.com/open-compass/VLMEvalKit"
data: "https://huggingface.co/datasets/ibm-research/WikiVQABench"
status: reviewed
relevance: medium
read_depth: full
informs: [LIT-01, DS-02, DS-09, DS-12, DS-14]
themes: [vqa, wikidata, dataset-construction]
added: 2026-11-22
reviewed: 2026-11-28
candidates:
  - id: "arXiv:2407.12735"
    title: "EchoSight: Advancing Visual-Language Models with Wiki Knowledge"
    via: recs
    priority: medium
    why: "Image-to-Wikipedia retrieval followed by LLM answering, evaluated on InfoSeek and E-VQA; a retrieval baseline for the image index (IX-03, EV-02, AG-02). Judged from abstract and citing sentences."
bibtex: |
  @misc{shbita2026wikivqabench,
    doi = {10.48550/ARXIV.2605.21479},
    url = {https://arxiv.org/abs/2605.21479},
    author = {Shbita, Basel and Li, Pengyuan and Gentile, Anna Lisa},
    keywords = {Computer Vision and Pattern Recognition (cs.CV), Artificial Intelligence (cs.AI), FOS: Computer and information sciences, FOS: Computer and information sciences},
    title = {WikiVQABench: A Knowledge-Grounded Visual Question Answering Benchmark from Wikipedia and Wikidata},
    publisher = {arXiv},
    year = {2026},
    copyright = {Creative Commons Attribution 4.0 International}
  }
---

# WikiVQABench: A Knowledge-Grounded Visual Question Answering Benchmark from Wikipedia and Wikidata

## TL;DR

A small (344 items), human-curated multiple-choice VQA benchmark. Wikipedia images (from WIT)
and their captions are combined with Wikidata triples of the article's entity; an 8B LLM drafts
questions and distractors, and annotators keep 14.5% of them (§3.5). It matters for the thesis
as a worked example of LLM-generated, human-curated, Wikidata-grounded image questions, with
rejection criteria and a Wikidata predicate analysis. It is not a SPARQL benchmark.

## Problem and contribution

- Problem: VQA benchmarks mostly test perception; knowledge-based ones (OK-VQA, A-OKVQA,
  KVQA) have restricted domains, open-ended answers, and do not enforce that outside
  knowledge is needed or give verifiable structured ground truth (§1, §2).
- Contribution (§1): the benchmark, a generate-then-curate construction method, an evaluation
  of 15 VLMs, and the released data and code.

## Method

Pipeline (§3, Fig. 2):

1. Start from a WIT image-caption pair; take the source Wikipedia article URL and resolve it
   to a Wikidata QNode through the Wikipedia API (§3.1).
2. Fetch all outgoing triples of that QNode with SPARQL against the Wikidata endpoint, no
   filtering at this stage (§3.1). Relations with protected attributes (age, gender,
   sexual orientation, race, religion, ...) are discarded (§3).
3. Filter predicates: keep only those with at least 10 occurrences in the WIT-aligned corpus,
   drop identifier-like predicates (label matches ID, identifier, number, code, username,
   URL, website) (§3.2). Frequencies come from a random sample of about 400k Wikidata
   entities aligned with WIT images (Table 1).
4. Verbalise the remaining triples to sentences, resolving labels and nested references such
   as quantity units (§3.2).
5. Granite-3.3-8B-Instruct gets the caption plus verbalised triples and writes single-sentence
   questions with one correct single-word answer and three wrong ones. The prompt forbids
   referring to the caption or triples directly (§3.3, Listing 1).
6. Normalise the output into a JSON schema (§3.4).
7. Human review in a custom UI: annotators see the image, question and options with the
   correct answer marked; they approve, reject, or revise (§3.5, App. A, Fig. 4).

## Data / benchmark

- Is gold SPARQL released? No. SPARQL is used only to fetch the triples of the QNode (§3.1);
  the release has image, question and options. Whether the HF data contains the QNode or
  triples: not stated in the paper, not checked.
- Is the depicted entity named in the question text? Not stated as a rule. The prompt says
  to relate questions to the image and not to cite caption or triples (§3.3); the examples
  say "the temple in the image" (Listing 2). Note the QNode is that of the source article,
  not verified to be the depicted object (assistant reading of §3.1).
- Which knowledge graph? Wikidata, queried live at the public endpoint
  (query.wikidata.org); no snapshot date stated (§3.1).
- Multi-hop? The introduction speaks of multi-hop reasoning chains and entity-based and
  multi-hop capabilities (§1, §3), but only triples directly connected to the entity are
  retrieved (§3.1). Assistant reading: questions are essentially single-hop on the KG; the
  paper does not give hop counts. Question types: Table 2 (by first word), Table 3
  (semantic category), answer types in §4.
- Image index and distractors? No image index. Distractors are the three LLM-written
  wrong answers (§3.3), not distractor images.
- Agentic systems evaluated? No; 15 VLMs answer directly (§5).
- Size, splits, licence: 344 images/questions from 2,369 candidates (§3.5). Splits: not
  stated. Dataset licence: not stated in the paper (the paper itself is CC BY 4.0).
  Data on Hugging Face, code in VLMEvalKit (§1, footnotes 1 and 2).

Distributions:

- Question type (first word, Table 2): Which 46.5%, What 38.7%, Who 3.8%, When 2.6%,
  Where 2.0%, Other 6.4%.
- Semantic category (Table 3): Object/Thing 26.1%, Location 25.9%, Knowledge Identifier
  18.6%, Date/Time 14.5%, Person 14.0%, Other 0.9%.
- Answer type (§4): 1,087 Descriptive, 179 Numeric, 110 Alphanumeric (e.g. MeSH tree codes).
- Wikidata predicate and object frequencies (Table 1): P31 instance of 846,144, P625
  coordinate location 320,776, P106 occupation 165,531, P279 subclass of 123,876, P166
  award received 55,738; objects Q5 human 267,990, Q16521 taxon 62,940, Q4830453 business
  14,734, Q33999 actor 11,259, Q515 city 8,850.

## Key results

- 15 VLMs, accuracy on 344 four-way questions (Table 4): InternVL3-78B 75.6%, Claude-Opus-4-6
  70.3%, Claude-Sonnet-4-6 66.3%, Llama-3.2-90B 65.7%, Qwen3-VL-32B 64.0%, Qwen3-VL-8B 63.1%,
  ... SmolVLM-256M 24.7% (chance 25%).
- Authors see a plateau at 63-66% for the 8B-90B models (§5).
- Difficulty = number of the 15 models that fail a question; mean 7.0, 4 questions solved
  by all, 6 by none, roughly unimodal (§5, Fig. 3).
- Curation: 344 of 2,369 accepted or accepted with revisions (14.5%); 2,025 rejected for
  factual errors, insufficient knowledge requirement or visual-text inconsistency (§3.5).
  No breakdown per rejection reason.

## Limitations

Authors say (§6):

- Small size; limited statistical power for per-category comparisons.
- Wikipedia/Wikidata focus limits generalisation.
- Multiple choice does not capture open-ended reasoning.
- LLM-assisted generation may add subtle biases.

We see (assistant reading):

- The acceptance criteria are three sentences only; no guidelines, annotator count or
  agreement are reported.
- No baseline without the image or without choices, so "knowledge necessity" is judged by
  annotators and not measured.
- The "multi-hop" wording is not backed by the retrieval (direct triples only).
- Answer-type counts (1,087 + 179 + 110 = 1,376 = 4 x 344) apparently count all answer
  options, not questions.
- Closed models are cited without further version details (§5).

## Relevance to the thesis

- [LIT-01](../questions/LIT-01-existing-image-sparql-benchmarks.md): contrast. A Wikidata-grounded image benchmark, but multiple choice, without gold
  SPARQL, without an image index and without agents (§3, §5). Not a competitor for
  image + question + gold SPARQL; cite as related work.
- [DS-09](../questions/DS-09-generation-pipeline.md): adopt / cite. Generate with an LLM from KG facts, then curate by hand; 14.5%
  acceptance shows how many candidates are lost (§3.5). Supports the human-curated approach
  ([D-016](../decisions.md#d-016)).
- [DS-02](../questions/DS-02-wikidata-subset.md): adopt. The predicate/object frequency analysis over WIT-aligned entities
  (§3.2, Table 1) and its filters (frequency threshold, drop identifier predicates) is a
  basis for what counts as well connected.
- [DS-14](../questions/DS-14-question-labels.md): adopt. Question type, answer type and semantic content as candidate labels (§4,
  Tables 2-3); question type is purely lexical.
- [DS-13](../questions/DS-13-difficulty-levels.md): contrast / cite. Difficulty as the count of models failing a question (§5,
  Fig. 3); a model-based measure.
- [LIT-02](../questions/LIT-02-question-type-taxonomy.md): cite. Types by wh-word are shallow; no KGQA-style taxonomy (§4).
- [DS-12](../questions/DS-12-query-images-and-leakage.md): cite. WIT image-caption pairs as the source of Wikipedia images (§3).

## Citable claims

- Existing knowledge-based VQA benchmarks (OK-VQA, A-OKVQA, KVQA) are limited by restricted
  entity or domain coverage and open-ended answers, and few enforce knowledge necessity or
  provide structured, verifiable ground truth (§1, §2).
- WikiVQABench builds candidates from WIT images, captions and verbalised Wikidata triples
  with an LLM and then has humans verify correctness, visual-text consistency and
  knowledge necessity (§3, §3.5).
- Only 344 of 2,369 generated candidates (14.5%) survived human curation (§3.5).
- Most Wikidata facts attached to Wikipedia images fall into a few relations (instance of,
  coordinate location, occupation, subclass of, award received) in a sample of about 400k
  entities (§3.2, Table 1).
- Evaluated VLMs reach 24.7% to 75.6% accuracy (§5, Table 4).

## My notes

- Good possible source of examples
- Cite for human curated approach
- Discard multiple choice
- Use acceptance criteria for discarding examples (if they publish them, or just reinforce our current ones)
- Use their analysis of wikidata triples as a basis for what is well connected question
- Semantic content, question type and answer type as possible tags

## Open doubts

- Does the HF release include QNodes or triples? Check the dataset card (licence, splits).
- Annotator count, guidelines and agreement are not reported.
- Whether VLMs were shown the caption: not stated (§5).
- Whether the QNode (from the article) is really the depicted entity.
