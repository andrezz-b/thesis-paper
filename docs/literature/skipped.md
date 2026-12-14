# Skipped papers

Papers that were looked at and rejected, so the scout does not suggest them again. One
row per paper; the first cell is the paper ID (`arXiv:...`, `DOI:...` or `S2:...`).
Rows are added by the `paper-review` skill after the user confirms.

| ID | Title | Date | Reason |
| --- | --- | --- | --- |
| arXiv:2412.18702 | CypherBench: Towards Precise Retrieval over Full-scale Modern Knowledge Graphs in the LLM Era | 2026-11-06 | Text-to-Cypher over property graphs; the thesis generates SPARQL over Wikidata [D-003](../decisions.md#d-003) |
| DOI:10.18653/v1/2026.acl-long.1601 | CypherSmith: Transforming Text-to-Cypher Generation for LLMs with Synthetic Data | 2026-11-06 | Text-to-Cypher with synthetic training data; the thesis uses SPARQL and has no training split ([D-008](../decisions.md#d-008)) |
| arXiv:2609.19417 | Less Is More: Graph-free Multimodal RAG via Multi-signal Late Fusion | 2026-11-07 | Image + question fusion for document-style RAG without a KG; no Wikidata or SPARQL link |
| S2:c94a8af151b91e5146041871e20e0033480c71e5 | Un jeu de données pour répondre à des questions visuelles à propos d'entités nommées | 2026-11-07 | Named-entity VQA dataset (ViQuAE line); not needed beyond ViQuAE already in related work |
| arXiv:2301.04366 | Multimodal Inverse Cloze Task for Knowledge-based Visual Question Answering | 2026-11-07 | Pre-training method for named-entity VQA; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| DOI:10.18653/v1/2021.acl-short.60 | In Factuality: Efficient Integration of Relevant Facts for Visual Question Answering | 2026-11-07 | KVQA fact-selection method; not relevant to an agentic SPARQL approach |
| arXiv:1607.08221 | MS-Celeb-1M: A Dataset and Benchmark for Large-Scale Face Recognition | 2026-11-07 | Face-recognition dataset; the thesis images are not faces |
| arXiv:2204.10448 | Hypergraph Transformer: Weakly-Supervised Multi-hop Reasoning for Knowledge-based Visual Question Answering | 2026-11-07 | Trained KB-VQA model; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:1710.08092 | VGGFace2: A Dataset for Recognising Faces across Pose and Age | 2026-11-07 | Face-recognition dataset; the thesis images are not faces |
| arXiv:2512.13573 | MMhops-R1: Multimodal Multi-hop Reasoning | 2026-11-07 | Relation to the thesis not established (abstract not read); skipped on the user's call |
| arXiv:1908.02962 | CRIC: A VQA Dataset for Compositional Reasoning on Vision and Commonsense | 2026-11-07 | Commonsense knowledge (ConceptNet), not Wikidata ([D-003](../decisions.md#d-003)) |
| arXiv:2009.00145 | Cross-modal Knowledge Reasoning for Knowledge-based Visual Question Answering | 2026-11-07 | Trained KB-VQA method; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:2107.05348 | Zero-shot Visual Question Answering using Knowledge Graph | 2026-11-07 | Trained KB-VQA method on a non-Wikidata KB; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:2609.11569 | Enabling Knowledge Graph Understanding at Scale with the EXplore Your Graphs ENgine (EXYGEN) | 2026-11-08 | RAG over VoID/ShEx metadata of domain KGs; Wikidata does not offer this context, and KG-agnostic tooling is out of scope ([D-003](../decisions.md#d-003)) |
| DOI:10.18653/v1/2025.knowledgenlp-1.5 | Investigating Large Language Models for Text-to-SPARQL Generation | 2026-11-08 | General LLM text-to-SPARQL comparison (title only); skipped on the user's call |
| arXiv:2606.23881 | Ground Then Rank: Revisiting Knowledge-Based VQA with Training-Free Entity Identification | 2026-11-08 | Training-free entity identification before evidence ranking; skipped on the user's call (abstract only) |
| arXiv:2411.15041 | mR2AG: Multimodal Retrieval-Reflection-Augmented Generation for Knowledge-Based VQA | 2026-11-08 | Multimodal RAG pipeline for KB-VQA; skipped on the user's call (abstract and citing sentences only) |
| arXiv:2610.03421 | CLIMB: Confidence-Guided Complementary Evidence for Multimodal Retrieval-Augmented Generation | 2026-11-08 | Multimodal RAG method without a Wikidata or SPARQL link; skipped on the user's call |
| arXiv:2604.01280 | Look Twice: Training-Free Evidence Highlighting for Knowledge-based Visual Question Answering | 2026-11-08 | Evidence-highlighting method for KB-VQA; no Wikidata or SPARQL link |
| arXiv:2601.13942 | Glance-or-Gaze: Incentivizing LMMs to Adaptively Focus Search via Reinforcement Learning | 2026-11-08 | RL-trained search agent; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:2502.20964 | Fine-Grained Retrieval-Augmented Generation for Visual Question Answering | 2026-11-08 | Only an InfoSeek ablation of a RAG pipeline (citing sentence); no thesis link |
| arXiv:2603.05256 | Wiki-R1: Incentivizing Multimodal Reasoning for Knowledge-based VQA via Data and Sampling Curriculum | 2026-11-08 | RL training for KB-VQA; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:2311.17136 | UniIR: Training and Benchmarking Universal Multimodal Information Retrievers | 2026-11-08 | Multimodal retriever that uses OVEN as one of many tasks; embedding-model context only |
| arXiv:2507.19054 | Closing the Modality Gap for Mixed Modality Search | 2026-11-08 | Mixed-modality CLIP index study that uses OVEN; embedding-model context only |
| S2:37ea01066a563c661587b7c3f50fbf64d1bf311a | Accelerating Large-Scale Inference with Anisotropic Vector Quantization (ScaNN) | 2026-11-08 | Search library OVEN used over 6M candidates; no thesis link |
| arXiv:2306.07196 | Retrieval-Enhanced Contrastive Vision-Text Models | 2026-11-08 | Only uses OVEN's candidates in its evaluation; peripheral |
| arXiv:2412.13614 | Reverse Region-to-Entity Annotation for Pixel-Level Visual Entity Linking | 2026-11-08 | Pixel-level entity linking; peripheral to the thesis |
| S2:32cde1e55cb223bb4ecbeade98641e1d4719c1c9 | TF-IDF Example Retrieval and Execution-Guided Selection for Few-Shot Text-to-SPARQL over Wikidata with Open-Weight LLMs | 2026-11-13 | Few-shot prompting; the thesis agent is zero-shot (title only) |
| DOI:10.1145/3799682.3840181 | TempBench: A Temporal Knowledge-Graph QA Benchmark with Per-Question Gold Subgraphs and Retrieval-Quality Metrics | 2026-11-13 | Temporal KGQA with retrieval metrics; not Wikidata text-to-SPARQL |
| S2:9241f6d4e707ec0afc9e53f18634dc2354d328a6 | Efficient RAG for MediaWiki and Wikibase: Hyperparameter Tuning for Semantic Retrieval under Resource Constraints | 2026-11-13 | Wikibase document retrieval; peripheral |
| arXiv:2610.00224 | Build2SPARQL: A Large-Scale Text-to-SPARQL Benchmark Dataset for Building Knowledge Graph Querying | 2026-11-13 | Building-domain KG, not Wikidata |
| arXiv:2603.09921 | WikiCLIP: An Efficient Contrastive Baseline for Open-domain Visual Entity Recognition | 2026-11-13 | Another training-based contrastive OVEN model; KnowCoL already covers this line (abstract only) |
| arXiv:2410.15981 | Visual Representation Learning Guided By Multi-modal Prior Knowledge | 2026-11-13 | KG as training signal for visual models; peripheral (title only) |
| arXiv:2102.08747 | Learning Visual Models Using a Knowledge Graph as a Trainer | 2026-11-13 | KG-NN, KG as training signal; peripheral (title only) |
| arXiv:2604.07146 | Learning to Search: A Decision-Based Agent for Knowledge-Based Visual Question Answering | 2026-11-15 | Trained decision-based agent for KB-VQA; we do not train ([D-008](../decisions.md#d-008)) (abstract) |
| arXiv:2004.01804 | Google Landmarks Dataset v2 - A Large-Scale Benchmark for Instance-Level Recognition and Retrieval | 2026-11-15 | Skipped as a paper because we take images from Commons ([D-005](../decisions.md#d-005)); since 2026-12-14 other redistributable sources are allowed ([D-034](../decisions.md#d-034)), so the GLDv2 images themselves are usable as query images, revisit if needed |
| arXiv:2205.01883 | All You May Need for VQA are Image Captions | 2026-11-15 | Caption-based question generation; our questions are curated manually ([D-016](../decisions.md#d-016)) |
| arXiv:2505.24073 | mRAG: Elucidating the Design Space of Multi-modal Retrieval-Augmented Generation | 2026-11-15 | Text RAG pipeline ablations, far from our agent |
| arXiv:2605.15019 | From Scenes to Elements: Multi-Granularity Evidence Retrieval for Verifiable Multimodal RAG | 2026-11-15 | Landmark element-level RAG benchmark; weak link to [DS-05](../questions/DS-05-image-role.md) |
| arXiv:2103.01913 | WIT: Wikipedia-based Image Text Dataset for Multimodal Multilingual Machine Learning | 2026-11-15 | Only the source of the Wikipedia text KB; nothing for us |
| arXiv:2406.19593 | SK-VQA: Synthetic Knowledge Generation at Scale for Training Context-Augmented Multimodal LLMs | 2026-11-20 | Synthetic KB-VQA data for training MLLMs; our questions are curated manually ([D-016](../decisions.md#d-016)) |
| arXiv:2601.16400 | Clarify or Answer: Reinforcement Learning for Agentic VQA with Context Under-specification | 2026-11-20 | Trains agents to ask clarifying questions; peripheral to our question-sufficiency checks |
| arXiv:2411.16863 | Augmenting Multimodal LLMs with Self-Reflective Tokens for Knowledge-based Visual Question Answering (ReflectiVA) | 2026-11-20 | Trained KB-VQA method; we do not train models |
| https://ceur-ws.org/Vol-4284/paper1.pdf | Answer-Convention Alignment for Agentic Text-to-SPARQL: AMA-KBQA at the WikiKGQA 2026 Challenge | 2026-11-21 | Aligns answers to the single-column QALD-F1 convention, which the thesis does not use (title only) |
| https://ceur-ws.org/Vol-4284/paper3.pdf | A Prompt-Based Approach to WikiKGQA 2026: SPARQL Generation with Large Language Models | 2026-11-21 | Prompt-only, no agent (title only) |
| arXiv:2609.27669 | The Path Matters: Evaluating Small Language Models Beyond Answer Accuracy in KGQA | 2026-11-21 | Path-level evaluation of small LMs; not needed for our execution-based metrics (abstract) |
| DOI:10.18653/v1/2025.acl-long.1063 | Knowledge Image Matters: Improving Knowledge-Based Visual Reasoning with Multi-Image Large Language Models | 2026-11-21 | Multi-image LLM that is likely trained; the thesis does not train models ([D-008](../decisions.md#d-008)) (abstract and citing sentence only) |
| arXiv:2210.03809 | Retrieval Augmented Visual Question Answering with Outside Knowledge | 2026-11-21 | RA-VQA baseline for text-passage retrieval; context only, no link to the agent design |
| arXiv:2601.11632 | KG-ViP: Bridging Knowledge Grounding and Visual Perception in Multi-modal LLMs for Visual Question Answering | 2026-11-21 | Scene-graph and commonsense-graph KB-VQA; skipped on the user's call |
| arXiv:2505.07879 | OMGM: Orchestrate Multiple Granularities and Modalities for Efficient Multimodal Retrieval | 2026-11-21 | Multi-granularity retrieval comparison; no link to the agent design |
| arXiv:2303.05499 | Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection | 2026-11-21 | Only the grounder used by LLM-RA; cite as a tool if needed, no review required |
| DOI:10.1109/TCSVT.2025.3527032 | Efficient Multimodal Selection for Retrieval in Knowledge-Based Visual Question Answering | 2026-11-21 | Filters retrieved knowledge items; far from the thesis design |
| arXiv:2611.25680 | Beyond Entity Recognition: Vision-Centric Knowledge Visual Question Answering | 2026-11-21 | Weak lead (abstract only, ID unverified); skipped on the user's call |
| arXiv:2206.01718 | A-OKVQA: A Benchmark for Visual Question Answering using World Knowledge | 2026-11-28 | Mostly common-sense knowledge with multiple choice, not Wikidata; same group as OK-VQA |
| S2:90ee66f16d9f734edac0327f14b903cd2ec9141a | Multilingual Wikidata-Based Assessment of Knowledge in Large Language Models | 2026-11-28 | Probes LLM knowledge from Wikidata; no images or benchmark link (title only, not read) |
| S2:4c4108c0262bd00c6bdd02fe873e1523e83e6383 | Multilingual Wikidata-Based Assessment of Knowledge in Large Language Models (second S2 entry) | 2026-11-28 | Duplicate S2 entry of the paper above |
| DOI:10.1109/TMM.2026.3689433 | RGS: A Unified Representation-Generation-Selection Framework for Knowledge-Based Visual Question Answering | 2026-11-28 | Trained retrieval and answer-selection method; no Wikidata, SPARQL or agent link; the thesis does not train models ([D-008](../decisions.md#d-008)) |
| arXiv:2611.18637 | ReVision | 2026-11-28 | Tool-augmented reasoning VQA on general benchmarks; no Wikidata or SPARQL link (title as given by the scout) |
| arXiv:2610.17079 | Rethinking LLM-Guided VQA | 2026-11-28 | Knowledge injection into a frozen VLM, no graph queries (title as given by the scout) |
| arXiv:2610.33511 | Towards a Learnable Retriever for Textual GraphQA | 2026-11-28 | Text graph QA without Wikidata or images; trained retriever ([D-008](../decisions.md#d-008)) |
