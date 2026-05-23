
## 1 Architecture Philosophy & Principle
The Condenser follows a multi-agent, event-driven architecture with a graph database as the single source of truth for career knowledge. The design separates concerns cleanly across four layers: data ingestion, knowledge storage, orchestration and AI generation

### Core Architectural Principles
1. **Graph as Brain:** Neo4j owns all career entities and their relationships. No career data lives outside the graph.
2. **Right Model per Task:** Different LLMs are selected per agent based on task characteristics, not vendor preference.
3. **Agent Autonomy:** LangGraph orchestrates independent agents; each can be upgraded or replaced without touching others.
4. **Operational Separation:** PostgreSQL handles transactional app data (outputs, sessions, logs) only; not career knowledge.
5. **Observable by Default:** Every agent run is traced end-to-end via LangSmith from day one.
6. **Cost-Aware Design:** Prompt caching, batch API, and model tiering are first-class architectural decisions.

## 2 System Architecture 
<img width="1440" height="1408" alt="image" src="https://github.com/user-attachments/assets/9ec323cf-c613-4d3c-9567-ab429df687dd" />

### 2.2 System Layers

| Layer | Components | Responsibility |
| :--- | :--- | :--- |
| **L1 — Data Sources** | 100× CVs (PDF/DOCX), LinkedIn export, Toptal skills page, Manual UI input | Raw career data entry points |
| **L2 — Ingestion Pipeline** | LangGraph ingestion agent cluster, Gemini 2.5 Flash parser, Embedding service | Parse, extract, deduplicate, embed, write to graph |
| **L3 — Knowledge Store** | Neo4j (graph + vectors), PostgreSQL (ops/transactional) | Persist all career entities, relationships, vector embeddings, and operational data |
| **L4 — Orchestration** | LangGraph state machine, Central orchestrator, Tool registry | Route intent, manage agent lifecycle, handle retries, enforce audit trail |
| **L5 — Agent Layer** | Resume Agent, Skill Gap Agent, Pitch Agent (each with dedicated LLMs) | Generate ATS resumes, skill gap plans, Toptal pitches on demand |
| **L6 — API / Compute** | FastAPI backend, Claude API, Gemini API, Web search tool | Serve requests, invoke LLMs, stream outputs |
| **L7 — Presentation** | Next.js frontend (Vercel), REST + SSE streaming | User interface for repository management and output generation |
| **L8 — Observability** | LangSmith tracing, Structured JSON logs, Grafana + Prometheus | End-to-end agent tracing, performance monitoring, cost tracking |

### 2.3 Data Flow — Resume Generation (Primary Path)
The following sequence describes the critical path from a job description (JD) input to an ATS-scored resume output:
1. User submits JD URL or paste text via UI.
2. API (FastAPI) receives request; orchestrator classifies intent as resume generation.
3. **Resume Agent** activated: JD Parser sub-agent extracts required skills, keywords, and role context.
4. Hybrid retrieval query issued to Graph-vector DB (Neo4j—Cypher) graph traversal + vector similarity on skill embeddings.
5. Retrieved context (matching projects, skills, achievements, certs) assembled into structured prompt.
6. LLM(Claude Sonnet) generates tailored resume; prompt caching applied to career repository system prompt.
7. **ATS Scorer sub-agent** evaluates output; if score < 90%, the **Skill Gap Agent** is triggered automatically.
8. Resume returned to UI as streaming Server-Sent Events (SSE); simultaneously saved to Transaction DB(PostgreSQL) as generated output.
9. LangSmith captures full agent trace including tokens used, latency, and model calls.

## 3. Technology Selection

Each technology decision below includes a scored evaluation matrix against alternatives on a 1–10 scale across six weighted dimensions. The recommended choice appears in **bold**.

### Live API Reference Pricing (May 2026)
* **Claude Haiku 4.5:** \$1.00 input / \$5.00 output | *Batch: -50% \| Prompt cache: -90%*
* **Claude Sonnet 4.6:** \$3.00 input / \$15.00 output | *Batch: -50% \| Prompt cache: -90% \| 1M context*
* **Claude Opus 4.7:** \$5.00 input / \$25.00 output | *1M context*
* **Gemini 2.5 Flash:** \$0.30 input / \$2.50 output | *Batch: -50% \| 1M context*
* **Gemini 2.5 Flash-Lite:** \$0.10 input / \$0.40 output | *Batch: -50% \| 1M context*
* **Gemini 2.5 Pro:** \$1.25 input / \$10.00 output | *1M context*
* **GPT-5.5 (OpenAI):** \$5.00 input / \$30.00 output | *Batch: -50% \| 1M context*
* **GPT-5.2 (OpenAI):** \$0.88 input / \$7.00 output | *400K context \| Prose regression confirmed*

---

### 3.1 LLM Selection Per Agent

#### 3.1.1 Agent 1 — Ingestion Agent
*Task Profile: Bulk parse 100 CVs, LinkedIn export, Toptal profile. Extract structured entities, deduplicate, and embed. Cost and context window dominant.*

| Criterion | Weight | Gemini 2.5 Flash | Claude Haiku 4.5 | Claude Sonnet 4.6 | GPT-5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Extraction accuracy | 20% | 8/10 | 8/10 | 9/10 | 8/10 |
| Context window | 25% | **10/10 (1M)** | 5/10 (200K) | 9/10 (1M) | 9/10 (1M+) |
| JSON schema adherence | 20% | 8/10 | 9/10 | **10/10 (98%+)** | 6/10 |
| Batch / cost efficiency | 25% | **10/10 ($0.30)** | 7/10 ($1.20) | 4/10 ($3.60) | 1/10 ($8.00) |
| Speed / throughput | 5% | 9/10 | **10/10** | 7/10 | 7/10 |
| Vendor ecosystem fit | 5% | 8/10 | 9/10 | 9/10 | 7/10 |
| **WEIGHTED TOTAL** | **100%** | **9.05/10** | **7.45/10** | **8.05/10** | **5.90/10** |

* **Recommendation: Gemini 2.5 Flash**
  * *Primary:* **Gemini 2.5 Flash**—1M context window enables batch-ingesting multiple CVs per call; cheapest at \$0.30/MTok input.
  * *Sub-tasks:* Gemini 2.5 Flash-Lite for deduplication and tagging classification (\$0.10/MTok).
  * *Projected Cost:* One-time 100-CV batch cost: ~\$0.30 total. Ongoing new-entry enrichment: ~\$0.04/month.
  * *Alternative:* Claude Haiku 4.5 (viable if strict JSON schema adherence is required from day one; notes a 3× cost penalty).