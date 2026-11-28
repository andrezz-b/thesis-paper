# Related work

Papers relevant to the thesis, with full titles and links. **Verified** means the
title and link were checked online (date given); **unverified** means added from
memory, so check it before citing. Add BibTeX to `thesis/bibliography.bib` only when
citing. Papers that were read in detail have a note in [`literature/`](literature/README.md); the `thesis-description` skill links its row to the note.

## Knowledge-based visual question answering over Wikidata (closest work)

These pair images with questions answered from Wikidata or Wikipedia. Whether any of
them provides executable gold SPARQL is what [LIT-01](questions/LIT-01-existing-image-sparql-benchmarks.md) checks.

| Paper | Venue | Link | Relevance | Verified |
| --- | --- | --- | --- | --- |
| Identifying and Resolving Pitfalls of Knowledge-Based VQA Benchmarks: Auditing, Repairing, and Augmenting (Ma et al.) | ECCV 2026 | https://arxiv.org/abs/2607.00159 ([note](literature/ma2026identifying.md)) | Audit of InfoSeek and E-VQA (unsupported answers, underspecified questions) plus a composite-image distractor augmentation; Wikipedia evidence, no gold SPARQL. Not an image+SPARQL benchmark; its checks inform our acceptance criteria. | 2026-11-20 |
| M³-VQA: A Benchmark for Multimodal, Multi-Entity, Multi-Hop Visual Question Answering (Ma et al.) | ACL 2026 (main) | https://arxiv.org/abs/2604.25122 ([note](literature/ma2026m3.md)) | Multi-entity, multi-hop; entities linked to Wikidata, SPARQL used to build parallel questions, but the released gold is Wikipedia evidence (no SPARQL, no QIDs in the released data); evaluates agentic retrieval. Closest so far, contrasts with our gold SPARQL. | 2026-11-07 |
| ReasonVQA: A Multi-hop Reasoning Benchmark with Structural Knowledge for Visual Question Answering (Tran et al.) | ICCV 2025 | https://arxiv.org/abs/2507.16403 ([note](literature/tran2025reasonvqa.md)) | 1–3 hop questions from Wikidata for Visual Genome and Google Landmarks images, built by templates; released items are question + answer (open-ended or multiple choice), no gold SPARQL, no image index, plain vision-language models evaluated; code repository empty on 2026-11-07. Contrasts with our gold SPARQL. | 2026-11-07 |
| Breaking the Visual Shortcuts in Multimodal Knowledge-Based Visual Question Answering (RETINA, MIMIR; Lee et al.) | arXiv 2025 | https://arxiv.org/abs/2511.22843 ([note](literature/lee2025breaking.md)) | Wikipedia KB-VQA where the image shows a related entity, not the main entity of the gold document (no "visual shortcut"); 2k curated test set, LLM generation pipeline with leakage controls; no SPARQL, no agent. Precedent for [DS-07](questions/DS-07-related-entity-images.md) and [DS-12](questions/DS-12-query-images-and-leakage.md). | 2026-11-12 |
| WikiVQABench: A Knowledge-Grounded Visual Question Answering Benchmark from Wikipedia and Wikidata (Shbita et al.) | arXiv 2026 | https://arxiv.org/abs/2605.21479 ([note](literature/shbita2026wikivqabench.md)) | 344 multiple-choice image questions from WIT images and verbalised Wikidata triples, LLM-drafted (Granite-3.3-8B) and human-curated (14.5% of 2,369 accepted); SPARQL only fetches triples, no gold SPARQL, no image index, plain VLMs evaluated. Contrasts with our gold SPARQL; its predicate frequency analysis (Table 1) is a starting area for [DS-02](questions/DS-02-wikidata-subset.md). | 2026-11-28 (full paper, arXiv v1) |
| KVQA: Knowledge-Aware Visual Question Answering (Shah et al.) | AAAI 2019 | https://doi.org/10.1609/aaai.v33i01.33018876 | Persons in images, Wikidata, multi-hop; reference images for visual entity linking. Gold SPARQL not released (checked in the paper); note: [`shah2019kvqa`](literature/shah2019kvqa.md) | 2026-11-07 |
| Can Pre-trained Vision and Language Models Answer Visual Information-Seeking Questions? (InfoSeek; Chen et al.) | EMNLP 2023 | https://arxiv.org/abs/2302.11713 ([note](literature/chen2023can.md)) | Questions generated from Wikidata triples (300 relations, templates) about visual entities; single-hop, no gold SPARQL released, no agent; shows visual entity recognition is the bottleneck (oracle entity: about 20% to about 50%) | 2026-11-08 |
| Encyclopedic VQA: Visual questions about detailed properties of fine-grained categories (Mensink et al.) | ICCV 2023 | https://arxiv.org/abs/2306.09224 ([note](literature/mensink2023encyclopedic.md)) | Species and landmarks, subject hidden behind its super category; single-hop, multi-answer, two-hop; Wikipedia text KB, no SPARQL or graph; no image index released; no agent | 2026-11-15 |
| ViQuAE, a Dataset for Knowledge-based Visual Question Answering about Named Entities (Lerner et al.) | SIGIR 2022 | https://doi.org/10.1145/3477495.3531753 | Named entities (persons, landmarks, products) in images, KB of Wikipedia articles | 2026-10-29 |
| FVQA: Fact-based Visual Question Answering (Wang et al.) | TPAMI 2018 | https://arxiv.org/abs/1606.05433 | Supporting facts as KB triples (mostly common-sense) | 2026-10-29 |
| OK-VQA: A Visual Question Answering Benchmark Requiring External Knowledge (Marino et al.) | CVPR 2019 | https://arxiv.org/abs/1906.00067 | Questions needing external, mostly common-sense, knowledge | unverified |

## Agentic text-to-SPARQL

| Paper | Venue | Link | Relevance | Verified |
| --- | --- | --- | --- | --- |
| KGVoyager: Knowledge Graph Agnostic Question Answering via Agentic Navigation (Wisam, Li) ([note](literature/wisam2026kgvoyager.md)) | arXiv 2026 | https://arxiv.org/abs/2609.01780 | ReAct agent with search, exploration and execution tools; its limitations section says it does not apply to Wikidata; suggests automated benchmark generation | 2026-11-08 |
| SPINACH: SPARQL-Based Information Navigation for Challenging Real-World Questions (Liu et al.) | Findings of EMNLP 2024 | https://arxiv.org/abs/2407.11417 | Wikidata-specific agent; 320 expert-annotated question/SPARQL pairs; row-major F1 metric | 2026-10-29 |
| GRASP: Generic Reasoning And SPARQL Generation across Knowledge Graphs (Walter, Bast) | ISWC 2025 | https://arxiv.org/abs/2507.08107 | Zero-shot agent working across KGs (incl. Wikidata); code: https://github.com/ad-freiburg/grasp | 2026-10-29 |
| GRASP and GRISP for Question Answering over Wikidata (Walter, Bast) | WikiKGQA 2026 Challenge (ISWC 2026), CEUR-WS Vol-4284 | https://ceur-ws.org/Vol-4284/paper5.pdf ([note](literature/walter2026grasp.md)) | Challenge report: GRASP wins the text-only without-mentions tracks over a fixed Wikidata dump on a local QLever; Claude Code baseline matches it at higher cost; new GRASP setup with notes and a class-shape index; scored with GERBIL macro QALD-F1 | 2026-11-21 |
| The Wikidata Query Logs Dataset (WDQL; Walter, Bast) | SIGIR 2026 | https://arxiv.org/abs/2602.14594 | Question/SPARQL pairs from real Wikidata query logs, generated by a GRASP-based agent; SPARQL feature statistics | 2026-10-29 |

## Question types, complexity and query shapes

| Paper | Venue | Link | Relevance | Verified |
| --- | --- | --- | --- | --- |
| Mintaka: A Complex, Natural, and Multilingual Dataset for End-to-End Question Answering (Sen et al.) | COLING 2022 | https://arxiv.org/abs/2210.01613 | 8 complex question types over Wikidata (superlative, intersection, multi-hop, ...) | 2026-10-29 |
| An Analytical Study of Large SPARQL Query Logs (Bonifati, Martens, Timm) | VLDB Journal 2020 | https://doi.org/10.1007/s00778-019-00558-9 | Structural query shapes: single edge, chain, star, tree, flower | 2026-10-29 |
| QAWiki: A Knowledge Graph Question Answering & SPARQL Query Generation Dataset for Wikidata (Moya Loustaunau, Hogan) | Wikidata Workshop 2025 (ISWC) | https://ceur-ws.org/Vol-4108/paper12.pdf ([note](literature/loustaunau2025qawiki.md)) | Text-only, handcrafted, 526 questions (518 with SPARQL), EN/ES; answer-type categories, quality tags, entity and property mention annotations; GPT-4o with SPINACH's F1, +Linked Entities oracle-like setting | 2026-11-13 |
| LC-QuAD 2.0: A Large Dataset for Complex Question Answering over Wikidata and DBpedia (Dubey et al.) | ISWC 2019 | https://doi.org/10.1007/978-3-030-30796-7_5 | Template-based question classes over Wikidata | unverified |
| KQA Pro: A Dataset with Explicit Compositional Programs for Complex Question Answering over Knowledge Base (Cao et al.) | ACL 2022 | https://arxiv.org/abs/2007.03875 | Compositional reasoning programs | unverified |
| The Web as a Knowledge-base for Answering Complex Questions (ComplexWebQuestions; Talmor, Berant) | NAACL 2018 | https://arxiv.org/abs/1803.06643 | Composition, conjunction, comparative, superlative | unverified |
| Beyond I.I.D.: Three Levels of Generalization for Question Answering on Knowledge Bases (GrailQA; Gu et al.) | WWW 2021 | https://arxiv.org/abs/2011.07743 | i.i.d., compositional and zero-shot generalisation | unverified |

## Visual entity linking and retrieval (for the image index)

| Paper | Venue | Link | Relevance | Verified |
| --- | --- | --- | --- | --- |
| Open-domain Visual Entity Recognition: Towards Recognizing Millions of Wikipedia Entities (OVEN; Hu et al.) | arXiv 2023 | https://arxiv.org/abs/2302.11154 | Image + intent query linked to one of about 6M Wikipedia entities; entity not named, no SPARQL; whole KB as distractors; used by InfoSeek. Note: [hu2023open](literature/hu2023open.md) | 2026-11-08 (full paper) |
| Seeing and Knowing in the Wild: Open-domain Visual Entity Recognition with Large-scale Knowledge Graphs via Contrastive Learning (KnowCoL; Zhou et al.) | AAAI 2026 | https://arxiv.org/abs/2510.13675 | OVEN identification with CLIP plus Wikidata KG embeddings used as a training signal; no SPARQL, no agent, graph not used at inference. Note: [zhou2025seeing](literature/zhou2025seeing.md) | 2026-11-13 (full paper, arXiv v2) |
| Wiki-VEL: Visual Entity Linking for Structured Data on Wikimedia Commons | ALVR workshop 2024 | https://aclanthology.org/2024.alvr-1.16.pdf | Links Commons images to Wikidata entities | 2026-10-29 |
| Cross-modal Retrieval for Knowledge-based Visual Question Answering (Lerner, Ferret, Guinaudeau) | ECIR 2024 | https://arxiv.org/abs/2401.05736 | CLIP-based cross-modal retrieval for named-entity VQA | 2026-10-29 |
| SAGE-VQA: A Training-Free, Self-Evolving Agentic Framework with Grounded Evidence for Knowledge-Based Visual Question Answering (Shen et al.) | arXiv 2026 | https://arxiv.org/abs/2611.19933 ([note](literature/shen2026sage.md)) | Training-free KB-VQA pipeline: SAM3 crops, VLM check of each crop, only verified crops used for image-based KG retrieval; no SPARQL, no Wikidata, no released code. Source of the verify-then-retrieve idea for a crop tool ([AG-02](questions/AG-02-tool-set.md)); its memory part is out of scope. | 2026-11-22 (full paper, arXiv v1) |
