# 1. High level Architecture
## 1.1 Architecture Philosophy & Priciple
The Condenser follows a multi-agent, event-driven architecture with a graph database as the single source of truth for career knowledge. The design separates concerns cleanly across four layers: data ingestion, knowledge storage, orchestration and AI generation

### Core Architectural Principles
1. **Graph as Brain:** Neo4j owns all career entities and their relationships. No career data lives outside the graph.
2. **Right Model per Task:** Different LLMs are selected per agent based on task characteristics, not vendor preference.
3. **Agent Autonomy:** LangGraph orchestrates independent agents; each can be upgraded or replaced without touching others.
4. **Operational Separation:** PostgreSQL handles transactional app data (outputs, sessions, logs) only; not career knowledge.
5. **Observable by Default:** Every agent run is traced end-to-end via LangSmith from day one.
6. **Cost-Aware Design:** Prompt caching, batch API, and model tiering are first-class architectural decisions.

## 1.2 System Architecture 
<img width="1440" height="1408" alt="image" src="https://github.com/user-attachments/assets/9ec323cf-c613-4d3c-9567-ab429df687dd" />
