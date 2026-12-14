# Decision log

Append-only log of thesis decisions. Never delete or rewrite an entry. If a decision
changes, add a new entry and mark the old one `superseded by D-0xx`.

Entry format: ID, date, title; **Status** (`decided` | `tentative` |
`superseded by D-0xx`); **Decision**; **Rationale**; **Related** (question IDs or
files).

## <a id="d-001"></a>D-001 (2026-10-29): Topic and framing

- **Status:** decided
- **Decision:** The thesis is about converting multimodal questions (image + text)
  into SPARQL over Wikidata with an agentic, ReAct-style approach. The framing is
  "agentic text-to-SPARQL extended to images".
- **Rationale:** The user's topic. Inspired by SPINACH, GRASP and KGVoyager.
- **Related:** [FR-01](questions/FR-01-research-questions.md)

## <a id="d-002"></a>D-002 (2026-10-29): Dataset first, then the agent

- **Status:** decided
- **Decision:** First build an evaluation dataset of (image, question, gold SPARQL)
  items, then build and evaluate the agent on it.
- **Rationale:** No suitable evaluation data with images seems to exist (to verify in
  [LIT-01](questions/LIT-01-existing-image-sparql-benchmarks.md)). The dataset has a fixed (personal) deadline, [D-013](#d-013).
- **Related:** [LIT-01](questions/LIT-01-existing-image-sparql-benchmarks.md), [D-013](#d-013)

## <a id="d-003"></a>D-003 (2026-10-29): Wikidata only

- **Status:** decided
- **Decision:** Wikidata is the only knowledge graph, and the agent's tools may be
  Wikidata-specific. Tools that work across knowledge graphs (as in GRASP or
  KGVoyager) are out of scope; generalisation is future work. Whether to build on
  GRASP stays open.
- **Rationale:** Keeps the scope from exploding. Supporting other graphs would need
  class/property indexes and handling of different modelling conventions, plus a
  second benchmark, without adding to the core (multimodal) contribution. The image
  tool maps an image to entity IDs and is therefore not tied to Wikidata anyway.
- **Related:** [AG-01](questions/AG-01-own-agent-vs-grasp.md)

## <a id="d-004"></a>D-004 (2026-10-29): The depicted entity is never named

- **Status:** decided
- **Decision:** The question text never names the entity shown in the image; it is
  only reachable through the image.
- **Rationale:** Otherwise the image is not needed and the task becomes plain
  text-to-SPARQL.
- **Related:** [DS-01](questions/DS-01-question-types.md), [DS-09](questions/DS-09-generation-pipeline.md), [DS-12](questions/DS-12-query-images-and-leakage.md)

## <a id="d-005"></a>D-005 (2026-10-29): Query images come from Wikimedia Commons

- **Status:** superseded in part by [D-034](#d-034) (the Commons-only rule; the "different photo" and licence/attribution rules stay)
- **Decision:** Query images are Commons photos of the same entity, different from
  the image stored in the index. Commons licensing is followed; attributions are
  generated and published with the dataset.
- **Rationale:** Freely licensed images that can be linked to Wikidata items. Using a
  different photo avoids trivial exact-match retrieval (as in the POC).
- **Related:** [DS-12](questions/DS-12-query-images-and-leakage.md), [RP-01](questions/RP-01-image-storage.md), [RP-06](questions/RP-06-dataset-versioning.md)

## <a id="d-006"></a>D-006 (2026-10-29): One shared image index with distractors

- **Status:** decided
- **Decision:** Build an own vector index of entity images (Wikidata has none). There
  is one index shared by the whole dataset, containing the images of the gold
  entities plus distractor images.
- **Rationale:** More realistic than one small index per question (as in the POC);
  the gold entities of other questions act as distractors too.
- **Related:** [IX-01](questions/IX-01-distractor-strategy.md), [IX-02](questions/IX-02-distractor-count.md), [IX-04](questions/IX-04-index-payload.md)

## <a id="d-007"></a>D-007 (2026-10-29): Execution-based evaluation

- **Status:** decided
- **Decision:** Predictions are evaluated by running the predicted and the gold query
  and comparing their results, not by comparing query text.
- **Rationale:** Many syntactically different queries are equivalent; SPINACH, GRASP
  and KGVoyager all evaluate this way. Details (columns, snapshot, verification) are
  open.
- **Related:** [DS-08](questions/DS-08-gold-answers.md), [LIT-03](questions/LIT-03-kgqa-metrics.md), [EV-01](questions/EV-01-metrics.md)

## <a id="d-008"></a>D-008 (2026-10-29): Dev and test splits, no train split

- **Status:** decided
- **Decision:** The dataset has a dev split (for tuning prompts and tools) and a test
  split; there is no train split.
- **Rationale:** No training or fine-tuning is planned. Without a dev split, tuning
  would happen on the test set.
- **Related:** [DS-11](questions/DS-11-split-proportions.md)

## <a id="d-009"></a>D-009 (2026-10-29): Multi-image questions are a stretch goal

- **Status:** superseded by [D-021](#d-021)
- **Decision:** Questions with several images are only attempted if time allows.
- **Rationale:** Pessimistic planning; the single-image dataset comes first.
- **Related:** [DS-06](questions/DS-06-multi-image-questions.md)

## <a id="d-010"></a>D-010 (2026-10-29): Gemma on the DTU HPC, no paid APIs

- **Status:** superseded by [D-019](#d-019)
- **Decision:** Use the Gemma model running on the university HPC cluster (believed to
  be Gemma 4, about 29B). No API credits are planned.
- **Rationale:** Available to the user without cost. Exact version and capabilities
  are unverified.
- **Related:** [AG-04](questions/AG-04-gemma-hpc.md), [AG-05](questions/AG-05-experiment-configurations.md)

## <a id="d-011"></a>D-011 (2026-10-29): Release as a public repository

- **Status:** superseded by [D-029](#d-029) (the "no Hugging Face release" part)
- **Decision:** The dataset and code are released in public repositories; a Hugging
  Face release is not planned.
- **Rationale:** User preference.
- **Related:** [RP-01](questions/RP-01-image-storage.md), [RP-06](questions/RP-06-dataset-versioning.md)

## <a id="d-012"></a>D-012 (2026-10-29): New dataset repository based on the POC

- **Status:** decided
- **Decision:** The real dataset pipeline goes into a new repository based on the
  proof of concept,
  [andrezz-b/thesis-dataset-poc](https://github.com/andrezz-b/thesis-dataset-poc)
  (local checkout: `../dataset-poc`).
- **Rationale:** The POC validated the approach (Commons images, CLIP + Qdrant index,
  gold SPARQL) but is structured around hand-made examples.
- **Related:** [RP-01](questions/RP-01-image-storage.md) to [RP-06](questions/RP-06-dataset-versioning.md)

## <a id="d-013"></a>D-013 (2026-10-29): Timeline

- **Status:** superseded by [D-015](#d-015)
- **Decision:** Start 2026-11-02, hand-in 2027-04-02 (both fixed). Dataset finished
  by mid-January 2027 (personal deadline, so that the agent work fits before the
  hand-in).
- **Rationale:** Dates given by the user; the dataset deadline is self-imposed.
- **Related:** [DS-10](questions/DS-10-dataset-size.md)

## <a id="d-014"></a>D-014 (2026-10-29): How the thesis description is organised

- **Status:** decided
- **Decision:** The thesis description lives in `docs/`:
  - `THESIS.md` (overview);
  - `decisions.md` (this log);
  - `related-work.md`;
  - one file per open question in `docs/questions/`, whose index is generated by
    `scripts/questions.py` (`mise run questions`).
  Updates go through the local `thesis-description` skill.
- **Rationale:** Gives agents one source of truth. Per-question files can grow into
  research notes, and their front matter makes dependencies and the next steps
  visible.
- **Related:** `.opencode/skills/thesis-description/SKILL.md`

## <a id="d-015"></a>D-015 (2026-10-30): Timeline v1 (project plan)

- **Status:** tentative
- **Decision:** The timeline of the first project plan (`plan/gantt.tex`):
  - milestones: project plan hand-in 2026-12-02; dataset frozen 2027-01-22;
    results frozen 2027-03-16; full draft to the supervisor 2027-03-22; hand-in
    2027-04-02 (fixed);
  - a small agent prototype on the POC examples (about one week of effort,
    2026-12-07 to 2026-12-18) to test the model setup on the HPC early; the main
    agent work starts after the dataset freeze;
  - a pilot generation and review round 2026-12-14 to 2026-12-22, full generation
    and review 2027-01-04 to 2027-01-22;
  - tuning on the dev split ends 2027-02-26; the test split is only used after that.
- **Rationale:** Moves the dataset freeze from mid-January ([D-013](#d-013)) to 2027-01-22
  for one more week of buffer. The user works a part-time job 3 days per week (can be
  reduced to 2), works at a reduced pace between Christmas and New Year
  (2026-12-23 to 2027-01-01), and the final buffer includes the Easter holidays
  (2027-03-25 to 2027-03-29). If the schedule slips, the stretch goal (multi-image
  questions, [D-009](#d-009)) is dropped first. The prototype and the dev/test rule came up in
  planning and review of the project plan.
- **Related:** [D-013](#d-013), [D-008](#d-008), [D-009](#d-009), [AG-04](questions/AG-04-gemma-hpc.md), [DS-09](questions/DS-09-generation-pipeline.md), [DS-11](questions/DS-11-split-proportions.md), `plan/gantt.tex`

## <a id="d-016"></a>D-016 (2026-10-30): LLM-assisted, manually curated questions

- **Status:** decided
- **Decision:** The dataset is not generated automatically by an LLM, and the Gemma
  model on the HPC is not used for it.
  - Any available LLM (also through a chat interface) is asked for question ideas.
    The prompt states the scope: question types, difficulty and similar details.
  - The student refines the ideas into items (question, gold SPARQL, answer, image)
    only if they meet the acceptance criteria (working list in [DS-09](questions/DS-09-generation-pipeline.md)).
  - The prompts and models used are logged for reproducibility.
  - The "generation" phases in [D-015](#d-015) now mean curation; the dates stay the same.
- **Rationale:** The user's intended method: LLMs as a source of ideas, with
  quality controlled by manual curation against explicit criteria.
- **Related:** [DS-09](questions/DS-09-generation-pipeline.md), [DS-10](questions/DS-10-dataset-size.md), [AG-04](questions/AG-04-gemma-hpc.md), [D-015](#d-015)

## <a id="d-017"></a>D-017 (2026-10-30): The dataset is a contribution, not a research question

- **Status:** decided (confirmed by the user 2026-11-28, with [D-020](#d-020))
- **Decision:** The evaluation dataset is presented as a contribution of the thesis.
  The research questions are only about the agent (RQ1 agent, RQ2 grounding, RQ3
  difficulty; see [FR-01](questions/FR-01-research-questions.md)). The dataset construction has no hypothesis.
- **Rationale:** With manual curation ([D-016](#d-016)), building the dataset is a method and
  not something that is measured. Tentative until the supervisor answers the
  question about this in the project plan.
- **Related:** [FR-01](questions/FR-01-research-questions.md), [D-016](#d-016)

## <a id="d-018"></a>D-018 (2026-11-03): Thesis title

- **Status:** decided
- **Decision:** The title is
  - English: "Multimodal Knowledge Graph Question Answering using an Agentic/ReAct Framework";
  - Danish: "Besvarelse af spørgsmål over multimodale vidensgrafer ved hjælp af en agentbaseret/ReAct-tilgang".
- **Rationale:** Given by the user (2026-11-03). Confirmed by the user for use in the
  thesis and project plan.
- **Related:** [FR-02](questions/FR-02-thesis-title.md)

## <a id="d-019"></a>D-019 (2026-11-03): Use DTU CampusAI instead of "Gemma on the HPC"

- **Status:** tentative
- **Decision:** The LLM deployment at DTU is called CampusAI
  (https://campusai.compute.dtu.dk/models/, only reachable through the DTU VPN). Models
  are used through its OpenAI-compatible API with a key from the CampusAI console. No
  paid APIs (as in [D-010](#d-010)). Which model runs the agent is not decided yet ([AG-04](questions/AG-04-gemma-hpc.md)).
- **Rationale:** The catalog shown by the user (2026-11-03) lists Qwen3.8-27B as the
  flagship chat model and Gemma 4 E4B only as the image-input model, so "Gemma, about
  29B" from [D-010](#d-010) does not match. Tentative until the model choice is made.
- **Related:** [D-010](#d-010), [AG-04](questions/AG-04-gemma-hpc.md), [AG-05](questions/AG-05-experiment-configurations.md)

## <a id="d-020"></a>D-020 (2026-11-28): The benchmark gap exists and the dataset is a valid contribution

- **Status:** decided
- **Decision:** No existing benchmark provides image + question + executable gold SPARQL
  over Wikidata together with a shared image index with distractors and agentic
  evaluation. The dataset is therefore a valid contribution of the thesis.
- **Rationale:** Evidence from the reviewed benchmarks (M³-VQA, ReasonVQA, WikiVQABench,
  KVQA, InfoSeek, Encyclopedic-VQA, OVEN, RETINA and others, see [LIT-01](questions/LIT-01-existing-image-sparql-benchmarks.md)) and a
  discussion with the supervisor (reported by the user, 2026-11-28). This confirms the
  "contribution" part of [D-017](#d-017); whether the dataset also gets research questions or
  hypotheses stays as in [D-017](#d-017) (tentative, see [FR-01](questions/FR-01-research-questions.md)).
- **Related:** [LIT-01](questions/LIT-01-existing-image-sparql-benchmarks.md), [D-002](#d-002), [D-017](#d-017), [FR-01](questions/FR-01-research-questions.md)

## <a id="d-021"></a>D-021 (2026-11-28): Multi-image questions are no longer a stretch goal

- **Status:** decided
- **Decision:** Questions with several images are removed from the scope, including
  as a stretch goal. They remain only as a low-priority note on question types
  ([DS-01](questions/DS-01-question-types.md)): a possible extension for comparison questions, not planned. All questions
  have a single image. The "dropped first if the schedule slips" rule of [D-015](#d-015) no
  longer applies; the buffer (including Easter) is the only fallback.
- **Rationale:** The user judges it not viable in the time available, and no
  literature read so far uses multi-image questions. Supersedes [D-009](#d-009).
- **Related:** [D-009](#d-009), [D-015](#d-015), [DS-01](questions/DS-01-question-types.md), [DS-06](questions/DS-06-multi-image-questions.md)

## <a id="d-022"></a>D-022 (2026-12-04): All dataset images are 960 px Commons thumbnails

- **Status:** decided
- **Decision:** Every image of the dataset (query, index and distractor images) is the
  Commons thumbnail with width 960 px, or the original if it is narrower, kept
  unchanged (no local re-encoding). The same rule applies to all roles. Width, height,
  bytes, sha256 and licence are recorded per file. Minimum size and aspect-ratio limits
  are set in the curation protocol (tentative there).
- **Rationale:** The supervisor asked for a size standard because Commons originals can
  be very large (reported by the user, 2026-12-04). 960 is one of the fixed thumbnail
  widths Wikimedia serves (MediaWiki "Common thumbnail sizes": 20, 40, 60, 120, 250,
  330, 500, 960, 1280, 1920, 3840 px; other widths may be refused, so the earlier 1024
  px request was replaced), and it is larger than the input resolution of common
  embedding and vision models. One rule for all roles avoids a retrieval shortcut where
  the gold index image differs in size or quality from the distractors (assistant
  reasoning, agreed by the user).
- **Related:** [D-005](#d-005), [D-006](#d-006), [DS-12](questions/DS-12-query-images-and-leakage.md), [IX-02](questions/IX-02-distractor-count.md)

## <a id="d-023"></a>D-023 (2026-12-04): Image storage layout and Hugging Face as private working store

- **Status:** decided
- **Decision:**
  - Query and index images stay in the item folder in git, next to `item.yaml` and
    the log, so an item can be inspected in one place.
  - Distractor images are stored once per Commons file in a shared store
    (`data/images/`, gitignored; key = MD5 of the normalized file name), mirrored to a
    private Hugging Face dataset repo (`andrezz-b/thesis-mmkgqa`) for backup and
    sharing between machines. A manifest in git (`index/images.jsonl`) records size,
    hash, author and licence of every stored file.
  - Hugging Face is only the working store. Where the final dataset is released stays
    open ([RP-06](questions/RP-06-dataset-versioning.md)); [D-011](#d-011) (public repository) is unchanged.
- **Rationale:** Distractors are part of the shared index ([D-006](#d-006)), not of one item, and
  the same entity can be a distractor for many items; storing them once avoids copies.
  Query and index images are about 2 x 250 KB per item, small enough for git. Free
  Hugging Face accounts include 100 GB of private storage (storage limits page,
  checked 2026-12-04), far above the estimated 1 to 5 GB; the user has no
  requirement on where the dataset is stored. End-to-end test on 2026-12-04: 50
  distractor images pushed, local store deleted, pulled and verified by sha256.
- **Related:** [RP-01](questions/RP-01-image-storage.md), [RP-06](questions/RP-06-dataset-versioning.md), [D-005](#d-005), [D-006](#d-006), [D-011](#d-011), [IX-02](questions/IX-02-distractor-count.md)

## <a id="d-024"></a>D-024 (2026-12-04): Image metadata is removed at download; distractor images are fetched in bulk later

- **Status:** decided
- **Decision:**
  - EXIF, XMP, IPTC and comment data are removed from every dataset image at download,
    without recompressing (pixels unchanged). This refines [D-022](#d-022): "kept unchanged" means not
    resized or re-encoded; the stored file and its sha256 are the stripped version.
  - Thresholds for flagging images, short side at least 300 px and aspect ratio at most
    3:1, are tentative; the user decides flagged cases.
  - Distractor images are not downloaded per item. `distractors.json` is the per-item
    result; the images are fetched in bulk, in long running tasks, when the dataset is
    close to complete.
- **Rationale:** 20 of 50 Commons thumbnails kept descriptive metadata, some naming the
  entity (e.g. ImageDescription "Burg Lichtenfels"), a leak for the agent and for a
  retriever that reads metadata ([DS-12](questions/DS-12-query-images-and-leakage.md)); stripping is lossless and removes it for every
  consumer. Commons rate limiting made 50 images take about 11 minutes (measured), so
  bulk fetching belongs to a separate task (user decision 2026-12-04).
- **Related:** [D-022](#d-022), [D-023](#d-023), [DS-12](questions/DS-12-query-images-and-leakage.md), [IX-02](questions/IX-02-distractor-count.md)

## <a id="d-025"></a>D-025 (2026-12-04): Multi-column answers are allowed

- **Status:** decided
- **Decision:** A gold query may project several answer columns. Single-column answers are not required.
- **Rationale:** The metric (SPINACH's row-major F1) is built for multi-column results, and extra predicted columns are not penalised (checked by running it on the pilot item, [LIT-03](questions/LIT-03-kgqa-metrics.md)). The current protocol already allows several columns via `answer_vars`. Whether label columns and ASK queries are allowed is not part of this decision ([DS-15](questions/DS-15-gold-query-style.md), [DS-08](questions/DS-08-gold-answers.md)).
- **Related:** [DS-08](questions/DS-08-gold-answers.md), [DS-15](questions/DS-15-gold-query-style.md), [LIT-03](questions/LIT-03-kgqa-metrics.md), [D-007](#d-007)

## <a id="d-026"></a>D-026 (2026-12-04): Gold queries use a minimal style

- **Status:** decided
- **Decision:**
  - The depicted entity is written directly in a triple (`wd:Q... wdt:P... ?x`); no `BIND(... AS ?entity)`.
  - No label columns: no `SERVICE wikibase:label` and no `rdfs:label` joins in gold queries. Labels are only looked up for display (the reviewer looks them up on Wikidata).
  - Only answer columns are projected, entity IDs or literals; every projected variable is an answer column (no helper columns).
  - No ASK gold queries. A yes/no question is rewritten as a SELECT.
  - `DISTINCT` only when the query would otherwise return duplicate rows. No `PREFIX` lines, and no `ORDER BY`, `LIMIT` or `#defaultView` unless the question needs them.
- **Rationale:** Gold queries of existing datasets are minimal (QAWiki: direct entity in 99% of queries, no labels, 91% single column; SPINACH: direct entity in 89%; WDQL: `BIND` in 2%, label service removed by its pipeline; sample of 14 queries and counts in [DS-15](questions/DS-15-gold-query-style.md), 2026-12-04). The gold query is not shown to the agent, so `BIND` only affects readability. With ID columns only, SPINACH's and GRASP's scorers agree on extra columns, column order, labels and ASK ([LIT-03](questions/LIT-03-kgqa-metrics.md)); a gold label column is ignored by one and counted by the other. ASK gold queries let a non-empty SELECT prediction score under GRASP's scorer. The minimal rewrite of the pilot item returns the same `village` value on WDQS.
- **Related:** [DS-15](questions/DS-15-gold-query-style.md), [DS-08](questions/DS-08-gold-answers.md), [LIT-03](questions/LIT-03-kgqa-metrics.md), [RP-03](questions/RP-03-dataset-format.md), [EV-01](questions/EV-01-metrics.md), [D-007](#d-007), [D-025](#d-025)

## <a id="d-027"></a>D-027 (2026-12-05): Python for the dataset pipeline and the agent

- **Status:** decided
- **Decision:** The dataset pipeline and tooling are written in Python (uv). The agent is Python as well.
- **Rationale:** User decision. The pilot tooling in `paper/dataset/tools/` is already Python with uv; the agent side (OpenAI-compatible CampusAI API, GRASP, most KGQA code) is Python. The JavaScript POC is reference only ([D-012](#d-012)).
- **Related:** [RP-02](questions/RP-02-languages.md), [RP-04](questions/RP-04-repo-structure.md), [AG-01](questions/AG-01-own-agent-vs-grasp.md)

## <a id="d-028"></a>D-028 (2026-12-05): The dataset repository structure evolves; no fixed layout upfront

- **Status:** decided
- **Decision:** No repository structure is committed to now. The layout of the dataset repository grows with the work (the pilot in `paper/dataset/` is the working ground) and is only frozen once the pipeline is final.
- **Rationale:** User preference; the question types, distractor strategy and generation pipeline ([DS-09](questions/DS-09-generation-pipeline.md)) are not settled yet, so a fixed layout would likely be restructured.
- **Related:** [RP-04](questions/RP-04-repo-structure.md), [DS-09](questions/DS-09-generation-pipeline.md), [D-012](#d-012)

## <a id="d-029"></a>D-029 (2026-12-05): The full dataset is released on Hugging Face, built by a pipeline

- **Status:** decided (visibility and licence still open, see [RP-06](questions/RP-06-dataset-versioning.md))
- **Decision:**
  - The full dataset is hosted on Hugging Face (free limits are generous). For now the Hugging Face repo only stores the distractor images ([D-023](#d-023)).
  - After the pilot, a pipeline is finalised that builds the whole dataset from the curated sources: questions, gold queries, query images, index images and their attributions.
  - This supersedes the "no Hugging Face release is planned" part of [D-011](#d-011); the code stays in a public repository.
- **Rationale:** User decision; Hugging Face limits fit the dataset size and avoid committing images to git.
- **Related:** [RP-06](questions/RP-06-dataset-versioning.md), [RP-01](questions/RP-01-image-storage.md), [D-011](#d-011), [D-022](#d-022), [D-023](#d-023)

## <a id="d-030"></a>D-030 (2026-12-05): Dataset versions use Hugging Face features

- **Status:** decided
- **Decision:** Dataset versions are tracked with the Hugging Face Hub's own features (git-based revisions, tags and commit hashes of the dataset repo); thesis results cite a tagged revision. No separate Zenodo DOI is planned for now.
- **Rationale:** User decision; follows from hosting the full dataset on Hugging Face ([D-029](#d-029)). Whether to add a Zenodo DOI was not discussed beyond this; it is not planned.
- **Related:** [RP-06](questions/RP-06-dataset-versioning.md), [D-029](#d-029)

## <a id="d-031"></a>D-031 (2026-12-05): The pilot uses live WDQS with frozen gold results

- **Status:** tentative
- **Decision:** For the pilot, gold queries run on the live Wikidata Query Service; each gold result is frozen with a timestamp and the endpoint. The final endpoint or snapshot for the released dataset stays open.
- **Rationale:** User confirmation (2026-12-05) of what the pilot already does (gold results frozen 2026-12-02, protocol 0.5.1).
- **Related:** [DS-04](questions/DS-04-endpoint-snapshot.md), [DS-08](questions/DS-08-gold-answers.md)

## <a id="d-032"></a>D-032 (2026-12-05): The index stores QID and English label; the tool config decides what is returned

- **Status:** decided (the "P18 file" part is amended by [D-036](#d-036), tentative)
- **Decision:**
  - The image index stores the QID and the English label per entity. The tool configuration decides whether the label is returned to the agent (QID only vs QID + label); this is a possible ablation. With the label stored, returning it needs no extra SPARQL query.
  - Descriptions are never stored or returned (they can contain the answer, e.g. Hever Castle: "in Hever, Kent, England").
  - One image per entity (the P18 file). Several images per entity is a limitation and discussion point.
- **Rationale:** User decision. The pilot `distractors.json` already carries the label per distractor. Checked on Q1132683 on live WDQS, 2026-12-05. (Wording corrected in place with the user's permission.)
- **Related:** [IX-04](questions/IX-04-index-payload.md), [AG-02](questions/AG-02-tool-set.md), [EV-03](questions/EV-03-ablations.md)

## <a id="d-033"></a>D-033 (2026-12-14): The dataset need not be public; questions and gold queries under CC BY

- **Status:** decided (user confirmation 2026-12-14)
- **Decision:**
  - The released dataset does not have to be public, but should preferably be redistributable.
  - The Hugging Face dataset stays private for now.
  - Licence for the questions and gold queries: CC BY 4.0 (Creative Commons Attribution: anyone may reuse and adapt the data, including commercially, if they credit the authors). Images keep their existing per-file licences, recorded in the attribution files.
- **Rationale:** Supervisor meeting 2026-12-09 (as reported by the user): public release is not required, the licence does not matter much and most papers use CC BY. The user confirmed CC BY for questions and queries on 2026-12-14.
- **Related:** [RP-06](questions/RP-06-dataset-versioning.md), [D-029](#d-029), [D-034](#d-034)

## <a id="d-034"></a>D-034 (2026-12-14): Query images may come from other sources with a redistributable licence

- **Status:** decided
- **Decision:**
  - Option 1 first: a query image may come from any source (not only Commons) if its licence is recorded and redistributable (CC BY, CC BY-SA, CC0, public domain), together with author and source URL. Commons stays the default.
  - Option 2 (any source for evaluation, publish only redistributable images and ship the rest as references) is used only if too few items remain under option 1.
  - The query image still differs from the index image, and attribution is still recorded.
- **Rationale:** Supervisor meeting 2026-12-09 (as reported by the user). Commons-only blocked Encyclopedic-VQA, InfoSeek, OVEN (iNaturalist, Cars, Food), M3-VQA and WikiVQABench rows (see [DS-12](questions/DS-12-query-images-and-leakage.md)). Supersedes the Commons-only part of [D-005](#d-005).
- **Related:** [DS-12](questions/DS-12-query-images-and-leakage.md), [RP-06](questions/RP-06-dataset-versioning.md), [D-005](#d-005)

## <a id="d-035"></a>D-035 (2026-12-14): Text search: API with permanent cache or GRASP's prebuilt index; no local QLever

- **Status:** tentative
- **Decision:**
  - No local QLever (the full Wikidata index, about 500 GB, is too large for the user's machine).
  - The agent prototype tries the Wikidata search API behind a permanent cache (supervisor suggestion). If that does not work out, it uses GRASP's prebuilt index (2026-03-30) and the dataset construction adds checks that the gold entity and the answer-path entities and properties are findable in the index.
  - The snapshot mismatch between the index and live WDQS is listed as a limitation in the thesis. The cache warm-up (the scored run needs a filled cache, the agent is not deterministic so cache misses remain) is listed as a further limitation (user, 2026-12-14).
  - Findable means the gold entity and the answer-path entities and properties are found in the top 10 results of the index used (user, 2026-12-14). A failing item is flagged, not rejected (user, 2026-12-14).
  - The prototype logs cache hits and misses, rate-limit events and index mismatches, and these are kept as run diagnostics, summarised per experiment, not as reported metrics (user, 2026-12-14).
- **Rationale:** Supervisor meeting 2026-12-09 (as reported by the user): the cache and the findability checks are fine. Tentative because the choice between the two options depends on the prototype.
- **Related:** [AG-06](questions/AG-06-text-search-indexes.md), [DS-04](questions/DS-04-endpoint-snapshot.md), [DS-09](questions/DS-09-generation-pipeline.md), [D-031](#d-031)

## <a id="d-036"></a>D-036 (2026-12-14): An alternative Commons image may be the index image when the P18 does not fit; tracked in item fields

- **Status:** tentative
- **Decision:**
  - When the entity's P18 shows a different view than the query image, the item may use another Commons image as the index image for now. It stays one index image per entity.
  - Each such item records why the P18 was not used and a link to the alternative image, in two fields (working names, user left naming to the assistant: `p18_override_reason` and `index_image_alt`; to be finalised in the item schema).
  - The user alone decides whether the P18 is different enough (manual acceptance criterion, no similarity threshold).
  - Candidate alternative images are searched with the Commons Query Service (supervisor suggestion; needs an account, programmatic access is unofficial) rather than the Wikidata Commons-category route, which can return unrelated images.
- **Rationale:** Supervisor meeting 2026-12-09 and the user's plan. Amends the "P18 file" part of [D-032](#d-032). Tentative: field names, the Commons Query Service access and the review rule for "same view" are not settled.
- **Related:** [DS-12](questions/DS-12-query-images-and-leakage.md), [IX-04](questions/IX-04-index-payload.md), [D-032](#d-032)

## <a id="d-037"></a>D-037 (2026-12-14): Embedding model: several if time allows, otherwise CLIP ViT-L/14

- **Status:** tentative
- **Decision:** The agent prototype tries several image embedding models if time allows; otherwise it uses CLIP ViT-L/14, the default in the literature (OVEN, M3-VQA). CLIP ViT-B/32 is no longer the fallback.
- **Rationale:** Supervisor meeting 2026-12-09 (as reported by the user); the experiment duration is unknown.
- **Related:** [IX-03](questions/IX-03-embedding-models.md), [DS-16](questions/DS-16-pilot-round.md)

## <a id="d-038"></a>D-038 (2026-12-14): Gold queries are re-run and frozen for the whole test set before the agent runs

- **Status:** decided (user confirmation 2026-12-14)
- **Decision:** Before the agent is evaluated, all gold queries of the test set are re-run on the live WDQS in one pass and the results are frozen (timestamp and endpoint recorded). The agent is then run on the test set and scored against these frozen results.
- **Rationale:** User plan 2026-12-14; this is what "live WDQS with dated, frozen gold results" ([D-031](#d-031)) means in practice. Not yet discussed with the supervisor.
- **Related:** [DS-04](questions/DS-04-endpoint-snapshot.md), [DS-08](questions/DS-08-gold-answers.md), [D-031](#d-031)

## <a id="d-039"></a>D-039 (2026-12-14): Images from the iNaturalist 2021 competition dataset are excluded

- **Status:** decided
- **Decision:** Query images that come from the iNaturalist 2021 competition dataset (e.g. the species rows of Encyclopedic-VQA) are not used while the terms forbid redistributing the dataset images; they would only be usable under option 2 of [D-034](#d-034) (publish references only), if too few items remain.
- **Rationale:** User decision 2026-12-14. The dataset terms (visipedia/inat_comp 2021 README, read 2026-12-14): follow the iNaturalist terms of service, use only for non-commercial research and educational purposes, and "You will NOT distribute the dataset images". Per-photo licences on iNaturalist itself are separate (default CC BY-NC; CC0 and CC BY are possible); photos fetched directly under such a licence are not covered by this decision and are an open question.
- **Related:** [D-034](#d-034), [DS-12](questions/DS-12-query-images-and-leakage.md), [RP-06](questions/RP-06-dataset-versioning.md)
