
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
<img width="1024" height="1054" alt="Gemini_Generated_Image_np5md7np5md7np5m" src="https://github.com/user-attachments/assets/c0c2c39e-49b9-4c18-9629-a73bf1d17f82" />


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
#### 3.1.2 Agent 2 — Resume Agent
*Task Profile: Parse JD, retrieve graph context from Neo4j, generate tailored ATS-optimized resume (JSON + DOCX). Instruction following and prose quality dominant.*

| Criterion | Weight | Claude Sonnet 4.6 | Claude Opus 4.7 | Gemini 2.5 Pro | GPT-5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Prose / writing quality | 30% | **10/10 (Industry-Lead)** | 10/10 | 7/10 | 5/10 (Regression) |
| Instruction-following | 25% | **10/10 (98%+ JSON)** | 10/10 | 8/10 | 6/10 |
| ATS keyword mapping | 20% | 9/10 | **10/10** | 8/10 | 7/10 |
| Cost (with Cache) | 15% | **9/10 (~$0.12/res)** | 5/10 (~$0.35) | 8/10 (~$0.10) | 2/10 (~$0.45) |
| Context window | 5% | 10/10 (1M) | 10/10 (1M) | 10/10 (1M) | 10/10 (1M+) |
| Agentic reliability | 5% | **10/10** | 10/10 | 8/10 | 7/10 |
| **WEIGHTED TOTAL** | **100%** | **9.75/10** | **9.00/10** | **7.75/10** | **5.55/10** |

* **Recommendation: Claude Sonnet 4.6**
  * *Primary:* **Claude Sonnet 4.6**—best prose quality + 98%+ instruction-following precision. With prompt caching on the system prompt: ~\$0.12/resume.
  * *Fallback:* Claude Opus 4.7—triggered automatically if the ATS score drops below 85% after Sonnet generation. Adds ~\$0.23/resume on retry.
  * *Disqualified:* GPT-5.5 due to confirmed prose regression and a 4× cost penalty per resume. Monthly cost for 20 resumes with caching: ~\$2.50.

#### 3.1.3 Agent 3 — Skill Gap Agent
*Task Profile: Traverse Neo4j graph, identify missing skills against a JD, query web resources, and build a multi-week roadmap. Multi-hop reasoning and tool reliability dominant.*

| Criterion | Weight | Claude Sonnet 4.6 + Think | Claude Opus 4.7 | Gemini 2.5 Pro | GPT-5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Multi-hop reasoning depth| 30% | **9/10** | 10/10 | 8/10 | 8/10 |
| Tool use reliability | 25% | **10/10 (Prod Proven)** | 10/10 | 7/10 | 7/10 |
| Reasoning transparency | 20% | **10/10 (Visible Trace)** | 9/10 | 7/10 | 6/10 |
| Quantitative accuracy | 10% | 8/10 | 9/10 | 8/10 | **9/10** |
| Cost for 10 analyses/mo | 10% | **9/10 (~$4.50)** | 4/10 (~$15) | 7/10 (~$2.50) | 2/10 (~$18) |
| Agentic reliability | 5% | **10/10** | 10/10 | 8/10 | 8/10 |
| **WEIGHTED TOTAL** | **100%** | **9.45/10** | **9.20/10** | **7.65/10** | **7.25/10** |

* **Recommendation: Claude Sonnet 4.6 with Extended Thinking**
  * *Primary:* Use Sonnet 4.6 with extended thinking by default. Observable reasoning chains prevent dangerous career path blind spots.
  * *Escalation:* Claude Opus 4.7 for complex domain pivots or plans involving 5+ severe skill gaps. Monthly budget for 10 analyses: ~\$4.50.

#### 3.1.4 Agent 4 — Pitch Agent
*Task Profile: Generate a persuasive, 200–400 word quantified Toptal freelance pitch based on client briefs. Writing quality dominant; token cost negligible at this length.*

| Criterion | Weight | Claude Sonnet 4.6 | Claude Opus 4.7 | Gemini 2.5 Flash | GPT-5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Persuasive prose quality | 40% | **10/10** | 10/10 | 7/10 | 5/10 |
| Context faithfulness (RAG)| 25% | **10/10** | 10/10 | 7/10 | 7/10 |
| Brevity and punch | 20% | 9/10 | **10/10** | 8/10 | 6/10 |
| Cost per pitch | 10% | 9/10 (~$0.12) | 5/10 (~$0.35) | **10/10 (~$0.03)** | 2/10 (~$0.43) |
| Vendor consistency | 5% | **10/10 (Same API)** | 10/10 | 8/10 | 7/10 |
| **WEIGHTED TOTAL** | **100%** | **9.65/10** | **9.50/10** | **7.45/10** | **5.40/10** |

* **Recommendation: Claude Sonnet 4.6**
  * *Primary:* Claude Sonnet 4.6—writing nuance directly correlates with freelance win rates. Gemini 2.5 Flash remains viable for cost A/B testing, but Sonnet owns the production deployment. Monthly cost for 15 pitches: ~\$1.80.

---

### 3.1.5 Agent Stack Summary

| Agent | Primary LLM | Fallback / Escalation | Est. Monthly Cost |
| :--- | :--- | :--- | :--- |
| **Ingestion Agent** | Gemini 2.5 Flash | Gemini Flash-Lite (deduplication subtasks) | ~\$0.04 |
| **Resume Agent** | Claude Sonnet 4.6 | Claude Opus 4.7 (if ATS score < 85%) | ~\$2.50 |
| **Skill Gap Agent** | Claude Sonnet 4.6 + Thinking | Claude Opus 4.7 (5+ structural gaps) | ~\$4.50 |
| **Pitch Agent** | Claude Sonnet 4.6 | Gemini 2.5 Flash (Cost A/B only) | ~\$1.80 |
| **Orchestrator Router** | Claude Haiku 4.5 | — | ~\$0.05 |
| **TOTAL STEADY STATE**| — | — | **~\$8.89 / month** |

---

### 3.2 Graph Database Selection

| Criterion | Weight | Neo4j 5.x | Amazon Neptune | ArangoDB | FalkorDB |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Native Graph Traversal | 25% | **10/10 (Cypher)** | 8/10 (Gremlin) | 8/10 (AQL) | 9/10 (Cypher) |
| Native Vector Index | 25% | **10/10 (v5.11+ HNSW)** | 3/10 (No native) | 4/10 | 9/10 |
| Dev Tooling & Ecosystem | 15% | **10/10 (Mature)** | 6/10 (AWS Only) | 7/10 | 5/10 |
| LangGraph Integration | 15% | **10/10 (Official)** | 5/10 | 5/10 | 6/10 |
| Self-Host Cost (Personal) | 10% | 9/10 (Docker Free) | 3/10 | 9/10 | **10/10 (Redis-based)**|
| Cloud Managed Option | 10% | **9/10 (AuraDB)** | 8/10 | 6/10 | 4/10 |
| **WEIGHTED TOTAL** | **100%** | **9.75/10** | **5.70/10** | **6.80/10** | **7.60/10** |

* **Recommendation: Neo4j 5.x**
  * *Primary:* Neo4j 5.x—eliminates dual-store sync by allowing a single Cypher query to execute native graph traversals and vector similarity searches (`db.index.vector`) simultaneously.
  * *Infrastructure:* Local Dev runs `neo4j:5-community` via Docker Compose ($0 overhead). Production utilizes Neo4j AuraDB Free tier (up to 200k nodes), with a path to AuraDB Professional if required.

---

### 3.3 Orchestration Tool Selection

| Criterion | Weight | LangGraph | CrewAI | AutoGen | Prefect / Airflow |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Stateful Multi-Agent Support | 25% | **10/10 (StateGraph)** | 8/10 | 7/10 | 4/10 |
| Conditional Branching | 20% | **10/10** | 6/10 | 7/10 | 8/10 |
| LangSmith Native Trace | 20% | **10/10 (First-party)** | 3/10 | 3/10 | 3/10 |
| Anthropic API Native Fit | 15% | **10/10** | 7/10 | 6/10 | 5/10 |
| Solo Developer DX | 10% | 9/10 | **10/10** | 7/10 | 6/10 |
| Community & Documentation | 10% | **9/10** | 8/10 | 7/10 | 9/10 |
| **WEIGHTED TOTAL** | **100%** | **9.70/10** | **7.10/10** | **6.30/10** | **5.15/10** |

* **Recommendation: LangGraph**
  * *Rationale:* Its deterministic StateGraph engine handles complex conditional evaluation branching perfectly (e.g., routing to the Skill Gap agent if the ATS validation score drops below a specific floor). Paired directly with LangSmith for out-of-the-box telemetry tracing.

---

### 3.4 API and Compute Layer Selection

| Criterion | Weight | FastAPI (Python) | Express.js (Node) | Nest.js (Node) | Django REST |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Async / Streaming SSE | 25% | **10/10 (Native)** | 9/10 | 8/10 | 6/10 |
| Python AI Ecosystem Fit | 25% | **10/10** | 3/10 | 3/10 | 9/10 |
| Concurrency Efficiency | 15% | 9/10 | **10/10** | 9/10 | 7/10 |
| Pydantic Schema Validation | 15% | **10/10** | 5/10 | 6/10 | 7/10 |
| OpenAPI Auto-Generation | 10% | **10/10** | 6/10 | 8/10 | 7/10 |
| Solo Developer Velocity | 10% | **10/10** | 8/10 | 7/10 | 7/10 |
| **WEIGHTED TOTAL** | **100%** | **9.75/10** | **6.80/10** | **6.55/10** | **7.60/10** |

* **Recommendation: FastAPI (Python)**
  * *Rationale:* Matches the programming language of LangGraph. Native async capabilities allow real-time Server-Sent Events (SSE) streaming directly to the UI without separate polling systems.
  * *Deployment:* AWS Lambda + API Gateway acting as the primary execution environment for the FastAPI backend (wrapped via Mangum or equivalent adapter)
                * All endpoints invoked via API Gateway HTTPS; cold start target <4.0 seconds for Python 3.12 runtime with minimal imports.
---
## 4. Logging, Monitoring & Observability

### 4.1 Observability Philosophy
Multi-step, multi-model workflows are brittle without targeted telemetry. CareerVault AI uses a three-pillar observability structure: agent tracing (LangSmith), infrastructure metric exposure (Prometheus/Grafana), and structured app runtime logs (JSON format).

### 4.2 Agent Tracing — LangSmith
By setting `LANGCHAIN_TRACING_V2=true` in our backend environment, LangSmith captures every agent execution node:

| Target Component | Captured Telemetry Data |
| :--- | :--- |
| **Project Separation** | Runs isolated dynamically by workspace environment (`careervault-ai-prod` vs `dev`). |
| **Trace Call Depth** | Complete chain profiling from initial prompt entry to node tool calls and final markdown block output. |
| **Token Tracking** | Absolute prompt token consumption tracking aggregated per agent, run, and underlying model. |
| **Latency Tracking** | Millisecond-level checkpoint tracking to quickly identify slow custom tool definitions or LLM endpoints. |
| **Error Handling** | State snapshot captures at the exact point of execution exceptions to allow visual diagnostic replays. |

### 4.3 Structured Application Logging
FastAPI events are piped directly to standard output as machine-readable JSON:

### 📋 Application Logging & Retention Policy Matrix

| Log Level | Events Captured | Destination | Retention |
| :--- | :--- | :--- | :--- |
| **INFO** | Agent start/end, model selected, tokens used, output saved | `stdout` → CloudWatch / Papertrail | 30 days |
| **WARN** | ATS score < 85% (escalation trigger), slow agent run (>30s), model fallback activated | `stdout` + Notification Alert | 90 days |
| **ERROR** | Agent failure, Neo4j connection error, LLM API error, JSON parse failure | `stdout` + PagerDuty / Email alert | 180 days |
| **DEBUG** | Neo4j Cypher queries, full prompt payloads, retrieval results | Local file only (Never cloud) | 7 days |
| **AUDIT** | Every user action: resume generated, pitch created, repository entry added | PostgreSQL `audit_log` table | Forever (Immutable) |
### 4.4 Infrastructure Metrics — Prometheus + Grafana

| Inspected Metric | Source Component | Configured Alert Floor | Target Mitigation Action |
| :--- | :--- | :--- | :--- |
| API Response Time | FastAPI Middleware | p95 > 5.0 seconds | Investigate thread pool blocking tasks |
| Agent Run Duration | LangGraph State Hooks | Duration > 45 seconds | Optimize retrieval vector count limits |
| Graph Query Latency | Neo4j Metrics Portal | Latency > 500ms | Check runtime execution query plan tuning |
| API Error Rate | Model Clients | Errors > 2% (5 min window) | Flag downstream proxy routing fallbacks |
| Projected Cost Index | LangSmith Aggregator | Cost > $20.00 / month | Trigger stricter prompt token caching rules |

---
## 5. Security & Data Governance

### 5.1  Secret Identity Matrix

* All runtime secrets, including API authentication keys (ANTHROPIC_API_KEY, GEMINI_API_KEY) and infrastructure passwords, are stored in AWS Secrets Manager (or Render Environment variables) in production.

* Local development configurations rely on a local, strictly git-ignored .env file template. Keys are updated quarterly.

### 5.2  Data Governance & Privacy Bounding

* Zero Model Training Use: Data transfers route through enterprise developer tier API endpoints. Both Anthropic and Google Gemini rule vectors strictly prohibit training base models on commercial API payload data.

* Storage Encryption Layering: Neo4j AuraDB instances run on encrypted storage architectures. Local storage vectors rely on hardware-level disk file system access permissions.

* Sourcing Operations: Information extraction relies strictly on user file exports (LinkedIn zip structures, text files). No live profile browser automation scraping is deployed to prevent terms of service compliance warnings.

---

## 6. Performance Targets & SLAs

### 6.1 Response Latency Profile


| System Transaction Task | Target Limit (p95) | Max Floor Target (p99) | Mitigation Strategy if Breached |
| -- | -- | -- | -- |
| Resume Engine Generation | $< 25\text{ seconds}$ | $< 45\text{ seconds}$ | Use partial line token streaming over SSE channels |
| Skill Gap Profile Analysis | $< 40\text{ seconds}$ | $< 60\text{ seconds}$ | Defer to background job tasks; prompt UI notification |
| Toptal Pitch Generation | $< 12\text{ seconds}$ | $< 20\text{ seconds}$ | Stream pipeline outputs immediately to UI panels |
| Hybrid Traversal Database Reads | $< 300\text{ms}$ | $< 800\text{ms}$ | Tune Cypher path depths; optimize index cache allocations |

### 6.2 Data Volume Targets (MVP)


| Entity | MVP Volume | 2-Year Projection | Neo4j Impact |
| -- | -- | -- | -- |
| Projects | ~60 (23 years, avg 2.6/year) | ~80 | Negligible |
| Skills | ~200 (technical + soft) | ~280 | Negligible |
| Achievements | ~150 (small + big) | ~300 | Negligible |
| CV versions ingested | 100 (one-time batch) | 120 | Negligible |
| Generated resumes | ~20/month | ~500 total | PostgreSQL, not graph |
| Total Neo4j nodes | ~600 nodes | ~1,000 nodes | Well within AuraDB Free (200K limit) |
| Total Neo4j relationships | ~2,000 edges | ~4,000 edges | Well within all tiers |

---
## 7.Guardrail & Truth‑Bounding Implementation
This section operationalizes the PRD’s 0% hallucination requirement by detailing how prompts, retrieval, and validation enforce strict grounding to the career graph.

### 7.1 Grounded Retrieval Pattern
All generative agents (Resume, Skill Gap, Pitch) follow a strict Graph‑First RAG pattern:

1. The orchestrator issues a hybrid query to Neo4j combining:

   * Cypher‑based structural traversal (companies → roles → projects → achievements).

   * Native vector similarity via db.index.vector on skill and achievement embeddings.

2. The retrieved context is converted into a normalized, machine‑readable schema (e.g., JSON array of {company, role, dates, metrics, skills, proof_of_work_ids}) passed into the LLM.

3. The LLM is explicitly forbidden from using any facts not present in this context; missing information must be treated as unknown rather than inferred.

### 7.2 System Prompt Guardrails
Every agent’s system prompt includes non‑negotiable constraints aligned with the PRD:

1. “You are strictly grounded to the user’s career graph. You must not invent company names, dates, job titles, or numerical metrics that are not present in the provided context.”

2. “If the graph does not contain a required metric (e.g., revenue, percentage efficiencies), you must either:
   * Use a placeholder token like [METRIC_MISSING], or
   * Ask the user a clarifying follow‑up question before finalizing the output.”

3. “Every experience bullet must contain at least one quantifiable outcome (e.g., revenue, cost, scale, or efficiency) drawn directly from the context when available, to maximize Quantified Achievement Density.”

These constraints are implemented as shared, version‑controlled prompt templates to ensure consistency across agents.

### 7.3 Post‑Generation Validation Layer
After the LLM generates an output, a lightweight validator runs before the response is persisted or shown to the user:

* **Entity validation:** Parse the generated text and extract all company names, role titles, and date ranges; verify each against the Neo4j graph. Any entity not present in the graph marks the run as invalid.

* **Metric validation:** Verify that numerical metrics (e.g., “increased revenue by 30%”, “saved 00k”) correspond to stored metrics linked to the same project or company node.

* **Guardrail behavior:**

   * If any entity or metric fails validation, the generation is discarded and the agent re‑runs with stricter instructions, or the system asks the user  for missing data.

  * The validator emits an audit record into PostgreSQL (or the ops DB) capturing which rule failed for observability.

  * This validator enforces the PRD’s 0% hallucination KPI at the orchestration layer rather than relying solely on prompt discipline.

### 7.4 ATS Critic‑Generator Loop
The ATS floor requirement is implemented as a dedicated ATS Scorer sub‑agent wired into the LangGraph StateGraph:

1.Resume Agent generates a first‑pass ATS‑optimized resume using Claude Sonnet 4.6.

2.ATS Scorer Agent (LLM‑based critic) receives:

 * The same JD.

 * The generated resume.

 * A structured list of required skills/keywords extracted from the JD.

3.The ATS Scorer outputs a JSON object: {ats_score: 0–100, missing_keywords: [...], keyword_density: {...}}.

4.If ats_score >= 85, the graph transitions to “Done”. If ats_score < 85, the orchestrator:

 * Either triggers a second pass with explicit guidance to Sonnet (or escalates to Opus), including missing_keywords.

 * Or invokes the Skill Gap Agent to generate an upskilling roadmap, depending on configuration.

All ATS scores and decisions are traced via LangSmith for offline evaluation and tuning.

### 7.5 Idempotent Ingestion 
This section closes the PRD gaps around idempotent ingestion and local backups.

7.5.1 Idempotent Ingestion
The ingestion pipeline guarantees that uploading the same CV or LinkedIn export twice makes zero net changes to the graph.

**File‑level de‑duplication:**

   *Compute a stable hash (e.g., SHA‑256) of each uploaded file’s raw bytes and store it as a File node property in Neo4j and/or the ops DB.

  *If the hash already exists, the ingestion pipeline short‑circuits and marks the upload as a no‑op.

**Content‑level de‑duplication:**

   *Normalized entities (projects, roles, achievements) have deterministic IDs composed from (company, role, start_date, end_date, normalized_title) to prevent duplicate nodes when content is structurally identical across CV versions.

   *The ingestion agent uses Gemini Flash‑Lite for low‑cost deduplication and tagging to merge overlapping bullets instead of creating new nodes.


---
## 8. Complete Technology Stack Summary

| Layer | Technology | Version / Tier | Rationale |
| -- | -- | -- | -- |
| Graph DB | Neo4j | 5.x Community (dev) / AuraDB Professional (prod) | Single source of truth; native vector index; Cypher |
| Ops DB | PostgreSQL | 16 (Docker dev / RDS t3.micro prod) | Transactional ops, audit log, generated outputs |
| Orchestration | LangGraph | Latest stable (Python) | Stateful multi-agent; native LangSmith integration |
| LLM — Ingestion | Gemini 2.5 Flash | google-generativeai SDK | 1M context; $0.30/MTok; bulk CV parsing |
| LLM — Resume | Claude Sonnet 4.6 | anthropic SDK + prompt caching | Best prose + instruction-following; 98%+ JSON clean |
| LLM — Skill Gap | Claude Sonnet 4.6 + Thinking | anthropic SDK + extended thinking | Observable reasoning chain; tool use reliability |
| LLM — Pitch | Claude Sonnet 4.6 | anthropic SDK | Best persuasive writing quality |
| LLM — Router | Claude Haiku 4.5 | anthropic SDK | Fast intent classification at $1/MTok |
| API Framework | FastAPI | Latest stable (Python 3.12) | Async native; Pydantic schemas; SSE streaming |
| Frontend | Next.js | 15.x (App Router) | Vercel deployment; SSE consumer; React Server Components |
| Observability | LangSmith | Developer (dev) / Plus (prod) | Agent trace, token cost, quality evals |
| Metrics | Prometheus + Grafana | Docker (dev) / Grafana Cloud Free (prod) | Infrastructure and latency monitoring |
| File Storage | AWS S3 | Standard tier | Generated resume DOCX files |
| Secret Management | AWS Secrets Manager | Per-secret pricing | All API keys and DB credentials |
| CI/CD | GitHub Actions | Free tier (solo) | Lint, test, build, deploy pipeline |
| Containerisation | Docker + Docker Compose | Latest stable | Identical local dev and prod environments |
| Dev Tooling | Claude Code | Pro | Primary development agent; LangGraph scaffolding |
