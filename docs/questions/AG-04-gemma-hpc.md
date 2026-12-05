---
id: AG-04
title: Which CampusAI models and setup are used, and what do they support?
area: agent
status: researching
phase: dataset
priority: high
depends_on: []
informs: [AG-03, AG-05]
---

## Question

Which of the models on DTU's CampusAI are used for the agent, and what do they
support? Can the setup be changed for the experiments?

## Why it matters

It is the only planned model (no API credits, [D-010](../decisions.md#d-010)). Its capabilities decide which
agent configurations are possible ([AG-05](AG-05-experiment-configurations.md)). It is not used to build the dataset
([D-016](../decisions.md#d-016)), so question generation no longer depends on it.

## Notes

To check with the people running it:

- exact model and size (originally assumed Gemma 4, about 29B; see catalog below);
- image input support;
- tool or function calling;
- context length;
- API type (OpenAI-compatible?), rate limits and throughput, availability;
- whether things can be swapped for tests (e.g. vision on or off, another model).
- 2026-12-05 (user idea, not decided; prototype scope): let the agent prototype count endpoint
  errors and rate limits (Wikidata search API, WDQS, CampusAI: HTTP status, `Retry-After`,
  waiting time, retries) and run the GRASP prebuilt index in parallel on every search call,
  logging mismatches (gold ID or the agent's chosen ID present or not in each result list,
  rank, overlap of the two lists, latency). Possibly add observability (structured per-call
  logs or tracing, with run IDs) to whichever loop is used, so that rate-limit waiting,
  tool counts and search mismatches are measured on real agent queries and not only on
  labels ([AG-06](AG-06-text-search-indexes.md), [AG-03](AG-03-agent-framework.md), [EV-01](EV-01-metrics.md) cost and time). Reason: the T3 measurement showed the
  Wikidata API allows only a burst of about 20 calls and then about 0.5 to 1 call per
  second per IP, which stacks with the unknown CampusAI limits.
- 2026-11-03 (user, CampusAI catalog; weights name the checkpoint behind an alias, the
  alias stays stable when the model changes): 6 models, 7 names. OpenAI-compatible API
  with a key from the console; browser chat also available. Only reachable through the
  DTU VPN (`/opt/cisco/secureclient/bin/vpn -s connect vpn.dtu.dk`).

  | Name | Model / weights | Context | Tools |
  | --- | --- | --- | --- |
  | `auto` | picks chat, chat:think or vision per request | 96K | yes |
  | `vision` | Gemma 4 E4B, `google/gemma-4-E4B-it`, image input | 96K | yes |
  | `chat` | Qwen3.8-27B, `RedHatAI/Qwen3.8-27B-INT4`, reasoning off, lowest latency | 224K | yes |
  | `chat:think` | Qwen3.8-27B, flagship, reasoning on (weights not listed) | 224K | yes |
  | `embed` | BGE-M3, `BAAI/bge-m3`, 1024-d multilingual dense | 8K | no |
  | `rerank` | BGE reranker v2-m3, `BAAI/bge-reranker-v2-m3`, cross-encoder | 8K | no |
  | `decision` | typed decisions (choice, score, ...) with probabilities, `vllm-sr/d3-edge`; `POST /v1/systemone` | – | – |

  Consequences: [D-010](../decisions.md#d-010)'s "Gemma ~29B" does not match; Gemma 4 E4B is only the vision
  model. Qwen3.8-27B (text) has tool calling and a large context, so it is the
  obvious agent candidate (assistant suggestion, not decided). Image input appears to
  be only on `vision` (E4B); unclear whether Qwen3.8 chat takes images. `embed` and
  `rerank` may be usable for entity/property search tools ([AG-02](AG-02-tool-set.md)). Still unknown:
  rate limits, throughput, whether the model behind an alias is pinned for the
  experiments (reproducibility), whether the `decision` endpoint is relevant. See [D-019](../decisions.md#d-019).
- 2026-10-30: Planned to be tested in practice with a small agent prototype on the
  POC examples, 2026-12-07 to 2026-12-18 (about one week of effort, [D-015](../decisions.md#d-015)).
- 2026-11-04 (supervisor meeting): contact for CampusAI questions: Benjamin Jakobsen
  (bstja@dtu.dk). To ask: which models and checkpoints are served and whether they
  are pinned, throttling and rate limits, throughput, availability.
- 2026-11-05 (user): Benjamin Jakobsen has not been contacted yet.
- 2026-11-06: GRASP runs with open models: Qwen2.5 72B reaches 68.7 F1 on WWQ vs 75.3 for GPT-4.1; Qwen3 32B 61.3; performance drops sharply for models below about 14B (Qwen2.5) or 8B (Qwen3) (Tables 5 and 7). Relevant for Qwen3.8-27B on CampusAI. Source: [GRASP note](../literature/walter2025grasp.md).
- 2026-11-08: KGVoyager suggests small models suffer from long contexts: the gap to a grep-over-ontology baseline is +19.6 F1 for GPT-OSS-120B and +9.5 for Muse Glimmer 30B (§4.3), and 50 of 56 query generation/execution failures were "agent gave up" (App. F). This is the authors' hypothesis, not tested directly. Worth watching for Qwen3.8-27B as tool outputs and image-index results accumulate; mitigations are capped result lengths and a relevance cut-off ([AG-02](AG-02-tool-set.md)). Not a decision. Source: [KGVoyager note](../literature/wisam2026kgvoyager.md).
- 2026-11-21: In WikiKGQA 2026, GRASP's backbone moves validation F1 by about 9 points (GPT-5.4 86.8, GPT-5.5 86.3, Sonnet 4.6 80.7, GPT-5.4 mini 78.1; Table 1); the open-weight Kimi K2.7 is 4 points behind GPT-5.4 on both test tracks (§4). No small open model was tested as GRASP backbone, so no direct evidence for Qwen3.8-27B. Source: [GRASP/WikiKGQA note](../literature/walter2026grasp.md).
- 2026-11-22: A crop check ([AG-02](AG-02-tool-set.md)) needs image input in an extra model call per candidate crop (as in SAGE-VQA, App. A.6), so it depends on which CampusAI model can see images (Gemma 4 E4B per the catalog above). Assistant observation, not a finding from the paper. Source: [SAGE-VQA note](../literature/shen2026sage.md).

## Resolution

_Not resolved yet._
