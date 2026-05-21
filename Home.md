# [The Condenser] — Product Requirement Document (PRD)

| Metadata | Details |
| :--- | :--- |
| **Author / PM** | Palaniappan M |
| **Status** | [Draft] |
| **Target Launch Date** | [YYYY-MM-DD] |
| **Epic/Jira Link** | [Link to tracking tool] |
| **Design Links** | [Link to Figma / Wireframes] |

---

## 1. Executive Summary & Context
***The Condenser** is an autonomous, Agentic AI career data engine engineered for senior professionals to instantly transform multi-decade professional histories into high-conversion market leverage.

Unlike basic, static template creators or shallow keyword-stuffing resume builders, The Condenser executes across three core agentic pillars:

* **The Core Knowledge Graph**: Automatically ingests, indexes, and structures massive, unformatted career histories, continuous self-learning, and non-linear achievements into a secure, semantic vector database.

* **The Critic-Generator Loop**: Deploys a multi-pass autonomous agent framework that drafts executive-level resumes, simulates enterprise ATS filtering to hit an 80%–85% pass-through floor, and iteratively optimizes the text to maintain a high-impact, human-readable leadership narrative.

* **The High-Velocity Pitch Engine**: Contextually scans premium freelance marketplaces (such as Toptal), retrieves matching proof-of-work vectors from the database, and synthesizes tailored, hyper-precise contract pitches in under 45 seconds.

When a critical skill gap blocks a target role, the engine automatically reverse-engineers the requirement to output a time-bound, hyper-practical upskilling roadmap. The Condenser effectively moves senior candidates away from manual formatting and positions them for maximum, omni-channel sourcing visibility and rapid contract acquisition.

---

## 2. The Problem Statement

Seasoned professionals with decades of deep experience face critical friction when navigating the modern enterprise and elite freelance job markets due to three fundamental bottlenecks:

* **The Data Bloat & Loss Problem:** Long career histories, diverse self-taught skills, and complex business achievements are inherently unstructured. They become lost in fragmented, legacy text documents or over-diluted in multi-page resumes, failing to cleanly capture a candidate’s true executive value.
* **The "Commoditizing" ATS Trap:** Standard AI keyword-stuffing tools strip away an executive’s personal brand and leadership narrative to satisfy Applicant Tracking System algorithms. Conversely, manually balancing a highly sophisticated leadership narrative against automated ATS semantic filters requires continuous, high-error-rate iteration for every single application.
* **The Freelance Ingestion Deficit:** Elite contract marketplaces like Toptal operate on speed and hyper-specific tactical execution. Experienced professionals cannot manually isolate, context-match, and synthesize a massive career history into a high-conversion proposal fast enough to beat competing bidders.

---

## 3. Goals & Success Metrics


### Strategic Goals
* Maximize Candidate Market Velocity: Dramatically compress the time it takes for an experienced candidate to discover an open role or contract and deploy a flawlessly tailored, high-converting application.

* De-Commoditize Executive Experience: Protect and elevate the candidate's personal brand by ensuring the AI-generated outputs highlight strategic business impact ($ value, % efficiencies, scale) rather than just technical keywords.

* Ensure Frictional Algorithmic Safety: Guarantee that resumes effortlessly clear modern enterprise Applicant Tracking Systems (ATS) without requiring manual keyword tweaking.

* Bridge Market Capability Gaps: Turn job rejections or skill mismatches into an active upskilling pipeline, keeping the user continuously aligned with shifting market demands.

### Success Metrics


| Focus Area | Key Performance Indicator (KPI) | Success Threshold (Target) |
| --- | --- | --- |
| **Executive Narrative & Impact** | **Quantified Achievement Density** | **100%** of generated professional experience bullet points must contain at least one quantifiable business outcome metric (Revenue, Cost, Scale, or Efficiency) mapped directly from the asset database. |
| **Freelance Marketplace Speed** | **Toptal Pitch Generation Velocity** | **Less than 45 seconds** to ingest a freelance job description and output a complete, context-aware, tailored proposal. |
| **Freelance Conversion** | **Proposal Hook Rate** | Achieve a **>40% response or interview invitation rate** from clients on freelance platforms using generated pitches. |
| **Algorithmic Bypassing** | **Baseline ATS Semantic Score** | Maintain an automated pass-through floor of **80% to 85%** on enterprise ATS simulators *without* triggering mechanical repetition or degrading human readability. |
| **Inbound Sourcing Optimization** | **Profile Search Appearance Index** | Achieve a **>35% increase** in recruiter search appearances for targeted high-level keywords within 30 days of deploying the AI-optimized LinkedIn profile matrix. |
| **Upskilling Plan Utility** | **Roadmap Actionability Score** | **>85% user validation score** on the accuracy, timeline feasibility, and material relevance of the generated gap-closing roadmap. |
| **System Trust (Guardrail)** | **Data Hallucination Rate** | **0% Tolerance (Strict Guardrail).** The generation engine must strictly restrict data synthesis to the ground-truth user database; it is barred from inventing metrics, clients, or dates. |

---

## 4. User Personas & User Stories

## Target Personas
👥 The Two Core Personas
1. **The Data Architect** (The Ingestion State)
* **Persona Profile**: The user acting as an archivist of their own career. They possess a massive, messy trail of professional history (100+ raw CV iterations, a dense LinkedIn profile, specific Toptal skill tags) and need to centralize it without losing hidden achievements or context.

* **Core Goal**: Build a single, clean, hyper-structured "Ground Truth" career database with zero data loss or redundancy.

* **Pain Points**: Manually cross-referencing decades of old project details; fear of forgetting small but critical project wins; dealing with repetitive info across different resume versions.

2. **The Strategic Candidate** (The Output State)
* **Persona Profile**: The user acting as an active applicant or high-velocity freelancer. When a premium job description (JD) or Toptal contract drops, they need to react instantly, transforming their massive history into a lethal, contextual, high-impact application asset.

* **Core Goal**: Generate highly optimized, impact-dense resumes and freelance pitches tailored perfectly to a target JD in under 45 seconds.

* **Pain Points**: The exhaustion of manually rewriting resumes for every application; lagging behind faster bidders on freelance platforms; triggering algorithmic rejections from modern semantic ATS filters.

## User Stories
### **Module 1: Knowledge Graph Ingestion & Consolidation (The Data Architect)**
**Epic - Multi-Source Parsing & Merging:**

**User Story:** As a Data Architect, I want to upload multiple files (100+ legacy CV versions, LinkedIn data, Toptal skill lists) so that the system can automatically parse, merge, and deduplicate my history into one unified record.

**Epic - Semantic Enrichment (Stories & Skills):**

**User Story:** As a Data Architect, I want to easily add new standalone skills or project stories over time, so that the underlying database automatically connects them to the right companies, timelines, and technical frameworks.

**Epic - Metric-First Verification:**

**User Story:** As a Data Architect, I want the system to flag and prioritize historical bullet points that contain quantified business metrics ($ or %), so that my highest-leverage achievements are never buried.

### **Module 2: Contextual Generation Engine (The Strategic Candidate)**
**Epic - JD-Targeted Executive Resume Synthesis:**

**User Story:** As a Strategic Candidate, I want to paste a target Job Description so that the AI can instantly generate a tailored, impact-driven resume that clears an 80%-85% ATS score baseline while maintaining my unique executive voice.

**Epic - Gap Analysis & Predictive Upskilling:**

**User Story:** As a Strategic Candidate, I want the engine to evaluate my database against a target JD and—if I fall short—provide an actionable, time-bound learning roadmap to acquire and prove the missing skills.

**Epic - High-Velocity Freelance Pitching:**

**User Story:** As a Strategic Candidate, I want to feed a live freelance contract description (e.g., from Toptal) into the engine so that it can instantly synthesize a hyper-personalized proposal pitch using my verified historical proof-of-work vectors in under 45 seconds.

---

## 5. Functional Requirements & Scope

###  MoSCoW Feature Scope Matrix

| Feature Area | Must Have (MVP) | Should Have / Could Have |
| :--- | :--- | :--- |
| **Data Ingestion & Graph Hub** | • PDF/Docx asynchronous text parser.<br>• Automated deduplication logic to merge overlapping CVs.<br>• Centralized, secure storage layer (Single-DB Native Graph-RAG).<br>• Manual input interface to add new standalone skills, metrics, and project stories. | • Visual interactive graph interface (click nodes to see how skills map to specific companies/projects).<br>• Automated document type auto-detection (CV vs. LinkedIn Export vs. Toptal tags). |
| **Contextual Output Engine** | • Text input field to paste target Job Descriptions (JD).<br>• 45-second high-velocity Toptal pitch synthesis engine.<br>• JD-targeted executive resume generator utilizing the **STAR / Google X-Y-Z** formatting rules.<br>• Hard guardrail: 0% hallucination baseline (strictly bounded to ground-truth user database). | • Direct URL scraping (paste a Toptal or LinkedIn job link instead of copying and pasting raw text).<br>• Multi-format exports (.docx, clean Markdown, and PDF).<br>• LinkedIn InMail quick-response generation matrix. |
| **Analysis & Guardrails** | • Built-in Critic-Generator loop to simulate and test outputs against an 80%-85% baseline ATS semantic score floor.<br>• Automated skill gap analyzer comparing the target JD against the active career graph. | • Automated, time-bound upskilling roadmap generation featuring curated learning milestones and timelines.<br>• Historical bullet-point optimizer that automatically flags non-quantified achievements and prompts the user for missing metrics ($ or %). |

## 6. Non-Functional Requirements (NFRs)
### ⚡ 1. Performance & Latency NFRs

Because this tool is built for competitive, high-velocity environments, the output generation speed is your primary performance metric.

* **Pitch Generation Speed:** The system must ingest a freelance job description, query the graph database, run the LLM synthesis engine, and output a complete proposal in **less than 45 seconds**.
* **Resume Generation Speed:** A full, tailored executive resume must compile and render in **less than 90 seconds** (accounting for the multi-pass Critic-Generator agent loop).
* **System Cold Starts:** When the serverless infrastructure (AWS Lambda) is idle, the first API call of the session must resolve in **less than 4.0 seconds**. Submitting subsequent actions during an active session must have a response latency of **less than 500 milliseconds** for database reads.

---

### 💰 2. Cost & Efficiency NFRs

This is your tightest constraint. The system must be architected to prevent "runaway" API bills during heavy resume iterations.

* **Idle Compute Cost:** The foundational infrastructure must cost **$0.00/month** when not actively being used by the user.
* **Token Optimization Ceiling:** A single, end-to-end resume generation cycle (Graph query + Generator Agent pass + Critic Agent pass) must consume **no more than $0.15** in LLM token costs.
* **Database Quota Ceiling:** The data schema must be optimized so that the entire consolidated history easily fits under the **50,000 node restriction** of the Neo4j AuraDB Free Tier.

---

### 🔒 3. Data Integrity & Reliability NFRs (The "Truth" Layer)

Even though the information is not highly confidential, you cannot afford to have the AI misrepresent your career history or output broken files.

* **Zero Hallucination Bounding:** The LLM orchestration layer must employ a strict **0% hallucination guardrail**. The system is strictly barred from inventing metrics, project dates, or company names that do not explicitly exist in your ground-truth database.
* **Idempotent Ingestion:** If you upload the exact same CV file twice, the ingestion pipeline must recognize it as a duplicate and make **0 changes** to the database, preventing duplicate nodes.
* **Local Backups:** The system must provide a one-click mechanism to export the entire Graph database state into a single, standard human-readable format (like a JSON file or a Cypher script) to allow for zero-cost local backups.

---

###  🛠️ 4. Maintainability & Usability NFRs

* **Single-Command Deployment:** Because it is a 1-user project, the entire infrastructure stack (Frontend, Backend, Database schemas) must deploy via a single command string using standard infrastructure-as-code or server less frameworks.
* **UI Scannability:** The interface must be responsive and optimized to display complex text side-by-side (Target Job Description on one side, Generated Draft on the other) on a standard desktop monitor without horizontal scrolling.

---
