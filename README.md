<div align="center">

<h1>Aditya Shankar Dange</h1>

<p><strong>Applied AI systems built for evidence, not just demos.</strong></p>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=7AA2F7&center=true&vCenter=true&width=560&height=36&lines=Multi-Agent+Orchestration+(LangGraph+%7C+A2A+%7C+MCP);Hybrid+%26+Agentic+RAG+(pgvector+%7C+BM25+%7C+RRF);Document+Intelligence+%26+Grounded+Extraction;Full-Stack+AI+Engineer+(Next.js+%7C+FastAPI)" alt="Typing SVG" />
</p>

<p>
  <a href="https://ai.adityadange135.workers.dev/">
    <img src="https://img.shields.io/badge/Portfolio-ai.adityadange135.workers.dev-7AA2F7?style=flat-square&logo=cloudflare&logoColor=1A1B26" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/aditya-dange-adi01">
    <img src="https://img.shields.io/badge/LinkedIn-aditya--dange--adi01-1A1B26?style=flat-square&logo=linkedin&logoColor=7AA2F7" alt="LinkedIn" />
  </a>
  <a href="mailto:adityadange135@gmail.com">
    <img src="https://img.shields.io/badge/Email-adityadange135%40gmail.com-1A1B26?style=flat-square&logo=gmail&logoColor=7AA2F7" alt="Email" />
  </a>
</p>

</div>

---

## About Me

Full-Stack AI Engineer with nearly two years building **document-grounded RAG pipelines**, **multi-agent backends**, and **production interfaces**.

- **Currently:** AI & Data Intern at **United Nations — IFAD (Independent Office of Evaluation)**, Rome, Italy — owning **EvalLens** end-to-end.
- **Previously:** Full-Stack GenAI Engineer at **M0 Ventures** (agentic app-generation & MCP tooling).
- **Focus:** Hybrid retrieval (`pgvector` + BM25 + RRF), declarative LangGraph orchestration, MCP / A2A interoperability, and source-verified structured extraction.
- **Full Portfolio:** Architecture dossiers, interactive pipelines, and complete project index at **[ai.adityadange135.workers.dev](https://ai.adityadange135.workers.dev/)**.

---

## Featured Projects

### 01 · EvalLens — Institutional AI Platform `UN IFAD / IOE · Internal`
End-to-end AI platform serving **60–65 evaluation staff** across **4,000–5,000 evaluation documents**—housing Criteria Evidence Extractor, Stakeholder Mapping, and the IOE AI Assistant behind one Microsoft Entra ID–secured foundation.

- Cut turnaround for stakeholder mapping and criteria-based evidence extraction from **7–10 days to &lt;1 day**, with **95% evaluator acceptance** on source-verified evidence blocks.
- Exploration–exploitation retrieval combining multi-query **BM25 + semantic search (`pgvector`) + RRF**, switching between broad discovery and targeted page-level reading.

`Next.js` · `TypeScript` · `PostgreSQL` · `Prisma` · `pgvector` · `Azure OpenAI` · `Entra ID` · `Mastra`

---

### 02 · [Base-Agent](https://github.com/Aditya5212/Base-Agent) — Agentic Workflow Builder & Document Analytics `Open Source`
Full-stack workspace to design, run, and monitor AI automations—combining visual orchestration, an AI Builder Copilot, agentic research, and cited spreadsheet exports.

- **JSON-to-LangGraph compiler** with **10 executable node types**, conflict-safe parallel reducers, worker leases/heartbeats, and HITL approvals.
- **Scoped hybrid RAG** (`pgvector` HNSW + FTS + RRF) + LightRAG with direct tool-calling (**59 cited rows × 6 cols** vs. 15 single-pass), 3-level Visual Schema Builder, and 3-sheet `.xlsx` / CSV exports cached in Cloudflare R2.
- Backed by 15 async Alembic migrations, Fernet-encrypted custom tools, and 22 backend offline + 28 frontend Vitest tests.

`Python 3.12` · `FastAPI` · `LangGraph` · `Next.js 16` · `React Flow` · `PostgreSQL` · `pgvector` · `LightRAG` · `Taskiq` · `Cloudflare R2`

---

### 03 · [Deep Research Engine](https://github.com/Aditya5212/deep-research-engine) — 4-Plane Multi-Agent Architecture `Open Source · MIT`
Runnable multi-service reference architecture separating orchestration, remote agent execution, tool hosting, event streaming, and durable state.

- **Decoupled topology:** Streamlit UI (`:8501`) → Orchestrator (`:8000`, FastAPI + LangGraph) → **A2A 1.0** server (`:8002`, JSON-RPC/SSE + HITL) → **FastMCP 4** (`:8001`, 7 read-only plugins: `/arxiv`, `/github`, `/sec`, `/packages`, `/hn`, `/osv`, `/tavily`).
- **Kafka strictly for observability** (`research.events`, DLQ, Schema Registry v1.0) with in-memory SSE fallback; **PostgreSQL 17** for checkpoints and idempotent consumption; 28 zero-credit unit tests.

`Python 3.12` · `FastAPI` · `LangGraph` · `A2A 1.0` · `FastMCP 4` · `Apache Kafka` · `PostgreSQL 17` · `Streamlit` · `Docker Compose`

---

<p align="center">
  Explore more shipped work and interactive system diagrams on <a href="https://ai.adityadange135.workers.dev/"><strong>ai.adityadange135.workers.dev</strong></a>.
</p>

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,cpp,react,nextjs,nodejs,nestjs,fastapi,postgres,mongodb,mysql,prisma,redis,docker,aws,azure,cloudflare,kafka,git,linux&perline=7" alt="Tech Stack Icons" />
</p>

<p align="center">
  <strong>AI &amp; Agents:</strong> LangGraph &middot; LangChain &middot; Mastra &middot; Vercel AI SDK &middot; Google ADK &middot; MCP / FastMCP &middot; A2A 1.0 &middot; LightRAG &middot; Hybrid RAG (BM25 + Semantic + RRF)
</p>

---

## GitHub Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Aditya5212&theme=tokyonight" alt="GitHub Profile Details" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Aditya5212&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

<div align="center">

> *"AI is not just about models. It's about systems, orchestration, and real-world impact."*

Open to collaborations on **agentic systems, hybrid RAG, and production AI products** — reach out via [Portfolio](https://ai.adityadange135.workers.dev/), [LinkedIn](https://linkedin.com/in/aditya-dange-adi01), or email.

</div>
