# Learning Material — AI Engineer Roadmap

My notes while working through a 12-topic AI engineering roadmap: one self-contained guide per topic, plus a playbook that ties them together.

**Read it online:** <https://hanish2022.github.io/Learning-Material/>

> The guides are HTML pages. GitHub shows HTML as raw source, so the links below open the rendered pages on GitHub Pages. The Markdown files read fine right here on GitHub.

## Start here

| | What | Open |
|---|---|---|
| 🗺️ | **AI Engineer Roadmap** — the best free material for all 12 topics, with cost badges and a suggested order | [open](https://hanish2022.github.io/Learning-Material/00-ai-engineer-roadmap.html) |
| 📘 | **AI Pipelines & Agentic Systems Playbook** — agents, Mastra, durable workflows, RAG, tools, reliability, production checklists | [Markdown](playbook/ai-pipelines-agentic-systems-playbook.md) · [web page](https://hanish2022.github.io/Learning-Material/playbook/ai-pipelines-agentic-systems-playbook.html) |

## Guides, in roadmap order

The numbers match the roadmap topics, so you can read the roadmap's sources and my notes side by side.

| # | Topic | What you will learn | Open |
|---|---|---|---|
| 01 | Context Engineering & Token Economics | Tokens, context anatomy, lost-in-the-middle placement, compaction, prompt caching math, budgets and cut rules | [open](https://hanish2022.github.io/Learning-Material/guides/01-context-engineering-and-token-economics.html) |
| 02 | Durable Agent Orchestration | Checkpoints vs replay, LangGraph + Postgres, human-in-the-loop, Temporal, idempotency, retries and limits | [open](https://hanish2022.github.io/Learning-Material/guides/02-durable-agent-orchestration.html) |
| 03 | Tool Use & MCP | Host/client/server, JSON-RPC, tools/resources/prompts, transports, security, Tasks, MCP Apps, Registry | [open](https://hanish2022.github.io/Learning-Material/guides/03-mcp-practical-guide.html) |
| 04 | LLM Routing (System-1 vs System-2) | RouteLLM, FrugalGPT, LiteLLM, calibration, a hybrid production router | [open](https://hanish2022.github.io/Learning-Material/guides/04-llm-routing.html) |
| 05 | Advanced RAG & Evaluation | Contextual Retrieval, hybrid search + reranking, GraphRAG, Self-RAG, Ragas | [open](https://hanish2022.github.io/Learning-Material/guides/05-advanced-rag-and-evaluation.html) |
| 06 | Agent Memory & Context Engineering | MemGPT, Letta, Mem0, Generative Agents, a NestJS implementation sketch | [open](https://hanish2022.github.io/Learning-Material/guides/06-agent-memory-and-context-engineering.html) |
| 07 | AI Evaluation Engineering | Golden datasets, Promptfoo regression suites, CI gates, τ-Bench, Langfuse, LLM-as-a-judge | [open](https://hanish2022.github.io/Learning-Material/guides/07-ai-evaluation-engineering.html) |
| 08 | Inter-Agent Security & Guardrails | OWASP LLM Top 10, prompt injection, the lethal trifecta, PII + Presidio, security evals | [open](https://hanish2022.github.io/Learning-Material/guides/08-agent-security-and-guardrails.html) |
| 09 | Real-Time Multimodal & Voice UX | STT/TTS, VAD and turn detection, barge-in, WebRTC vs WebSocket, LiveKit, Pipecat | [open](https://hanish2022.github.io/Learning-Material/guides/09-real-time-multimodal-voice-ux.html) |
| 10 | The DPO Data Flywheel | RLHF vs DPO, LoRA/QLoRA, TRL training, feedback → preference data, champion/challenger gates | [open](https://hanish2022.github.io/Learning-Material/guides/10-dpo-data-flywheel.html) |
| 11 | FinOps & Graceful Degradation | Token economics, budgets and kill-switches, circuit breakers, cost tracking, semantic caching | [open](https://hanish2022.github.io/Learning-Material/guides/11-finops-graceful-degradation.html) |
| 12 | Public Teardowns & System Portfolios | C4 diagrams, ADRs, honest benchmarking, writing a teardown, portfolio case studies | [open](https://hanish2022.github.io/Learning-Material/guides/12-public-teardowns-system-portfolios.html) |

## How to use this

1. Open the **roadmap** and pick a topic.
2. Read the free sources it lists for that topic.
3. Read the matching **guide** here as a condensed reference.
4. Use the **playbook** when you actually design or build something.

Suggested order if you are new: 01 → 02 → 03 → 05 → 06 → 07 → 08, then 04 and 11 (cost), then 09, 10, 12.

## Reading offline

Every HTML guide is a single self-contained file. Clone the repo and open any of them in a browser:

```bash
git clone https://github.com/Hanish2022/Learning-Material.git
```

## Notes

- These are personal learning notes, not official documentation. Check the primary references linked inside each guide before relying on a detail.
- "Wendy" / "Wendor" in the examples is a running example system. Those examples are illustrative designs, not a description of any real deployment.
- Figures quoted from papers and vendor posts are specific to their original experiments.
