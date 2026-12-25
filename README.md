<!-- banner-dark.svg and banner-light.svg must be in the root of this repository -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kuldeepsingh666/kuldeepsingh666/main/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kuldeepsingh666/kuldeepsingh666/main/banner-light.svg">
  <img alt="Kuldeep Singh, Data Scientist (AI Engineer): multi-agent systems, RAG and AWS Bedrock" src="https://raw.githubusercontent.com/kuldeepsingh666/kuldeepsingh666/main/banner-dark.svg" width="100%">
</picture>

[![Email](https://img.shields.io/badge/Email-kuldeepsinghofficial%40zohomail.in-18181B?style=flat-square&logo=maildotru&logoColor=white)](mailto:kuldeepsinghofficial@zohomail.in) [![LinkedIn](https://img.shields.io/badge/LinkedIn-kuldeepsingh666-0A66C2?style=flat-square)](https://linkedin.com/in/kuldeepsingh666) [![GitHub](https://img.shields.io/badge/GitHub-kuldeepsingh666-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/kuldeepsingh666) [![Portfolio](https://img.shields.io/badge/Portfolio-github.io-222222?style=flat-square&logo=githubpages&logoColor=white)](https://kuldeepsingh666.github.io/portfolio/)

---

### About

AI Engineer and Data Scientist with ~3 years of experience building production multi-agent systems, document intelligence pipelines, and RAG architectures on AWS Bedrock and Google Cloud Run.

**Current focus**
- Multi-agent statistical analytics copilot over 100+ PostgreSQL tables on AWS Bedrock
- AI agent that flags missing signatures and tick marks in 500+ page drug manufacturing PDFs
- Migrating the vector database from Weaviate to Qdrant

### Selected Impact

| **67% → 92%** | **~50-60%** | **5-10x** | **85-90%** |
| :--- | :--- | :--- | :--- |
| OCR Accuracy<br><sub>Two-pass agentic VLM pipeline on handwritten GMP forms; false positives cut from 15-20 to 1</sub> | Lower Inference Cost<br><sub>VLM OCR moved from EC2 to AWS Bedrock (<span>$</span>40-60 vs <span>$</span>100-120 a month at 20-30K pages)</sub> | Higher Concurrency<br><sub>50+ vs 5-10 pages at once, with no added latency</sub> | Faster Claim Charts<br><sub>IP report drafting cut from 4+ hours to 20-40 minutes (React + FastAPI)</sub> |

### Experience

#### Data Scientist (AI Engineer) — Aventior
<sub>Apr 2026 – Present · AWS Bedrock · PostgreSQL · Qdrant · Langfuse · VLM OCR</sub>

- Architected a multi-agent statistical analytics copilot on AWS Bedrock that creates chart visualizations and answers statistical queries across 100+ PostgreSQL tables, with Langfuse audit trails.
- Migrated single-pass VLM OCR (67% accuracy, 15-20 false positives) to an agentic two-pass verification system for handwritten GMP forms, reaching 92% accuracy and 1 false positive.
- Building an AI agent that parses 500+ page drug manufacturing PDFs to automatically flag missing signatures and tick marks.
- Migrated GenAI and VLM workloads from self-managed EC2 to Amazon Bedrock (~50-60% lower cost and 5-10x concurrency on VLM OCR), and moving vector storage from Weaviate to Qdrant.

#### AI/ML Engineer — Wissen Research
<sub>Jan 2024 – Apr 2026 · FastAPI · Qdrant · Cloud Run · Scrapy · Celery · Langfuse</sub>

- Built a multi-agent infringement-search system used by internal IP analysts and external trial users, cutting end-to-end case turnaround from ~1 week to 3-4 days.
- Shipped a full-stack Claim Chart Generation Tool (React + FastAPI) that cut report drafting from 4+ hours to 20-40 minutes (~85-90% faster).
- Architected a RAG pipeline (Qwen3 embeddings + Qdrant + reranking on Google Cloud Run) across thousands of 3GPP, IEEE, and ITU standards documents.
- Automated PDF ingestion with Scrapy and scheduled Celery tasks into Qdrant; scaled stateless FastAPI microservices instrumented with Langfuse.

### Selected Projects

- **[rag_system](https://github.com/kuldeepsingh666/rag_system)** (Dec 2026) — Document Q&A that checks every quote against its source and says when the answer isn't there. [Live demo](https://kuldeepsingh666.github.io/rag_system/) *(Python, FastAPI, LangGraph, FAISS, SQLite)*
- **[opening-range-backtest](https://github.com/kuldeepsingh666/opening-range-backtest)** (Dec 2026) — Rebuilds a published Nasdaq futures day-trading strategy from its code: the reported backtest reproduces, but the strategy lost money in the months after. *(Python, pandas, NumPy, SciPy)*
- **Patent Invalidation Multi-Agent System** (May 2025) — Sub-agents autonomously retrieve prior-art evidence from multiple web sources and ground reasoning with an on-the-fly RAG pipeline. *(Python, Multi-Agent Systems, RAG, Vector Databases, FastAPI)*
- **JIRA VirusTotal Security Scanner** (Apr 2024) — Event-driven webhook service that scans JIRA attachments via VirusTotal and auto-deletes malicious files with zero manual intervention. *(Python, FastAPI, Webhooks, Security APIs)*

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, Go, SQL |
| **AI Agents & LLMs** | Agentic AI, Multi-Agent Systems, LangChain, LangGraph, Google ADK, Gemini SDK, RAG, Tool Calling, Function Calling, Evals |
| **Backend & APIs** | FastAPI, Flask, REST APIs, Webhooks, Celery, Scrapy |
| **Databases & Vector DBs** | PostgreSQL, Qdrant, SQLite, Redis (caching) |
| **Cloud & DevOps** | AWS (Bedrock, EC2, S3, Lambda), Google Cloud (Cloud Run), Docker, GitHub Actions, Linux, Bash |
| **Observability** | Langfuse, Tracing, Experiment Tracking, Prompt Evaluation |

### GitHub Analytics

<p align="center">
  <!-- Stats card: delete this <picture> block to hide it -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=kuldeepsingh666&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=58A6FF&text_color=E6EDF3&ring_color=58A6FF&rank_icon=github">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=kuldeepsingh666&show_icons=true&include_all_commits=true&hide_border=true&bg_color=F6F8FA&title_color=0969DA&icon_color=0969DA&text_color=1F2328&ring_color=0969DA&rank_icon=github">
    <img alt="GitHub statistics" src="https://github-readme-stats.vercel.app/api?username=kuldeepsingh666&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=58A6FF&text_color=E6EDF3&ring_color=58A6FF&rank_icon=github" width="49%">
  </picture>
  <!-- Top languages card -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=kuldeepsingh666&layout=compact&langs_count=6&hide=html%2Ccss&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=E6EDF3">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=kuldeepsingh666&layout=compact&langs_count=6&hide=html%2Ccss&hide_border=true&bg_color=F6F8FA&title_color=0969DA&text_color=1F2328">
    <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kuldeepsingh666&layout=compact&langs_count=6&hide=html%2Ccss&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=E6EDF3" width="44%">
  </picture>
</p>

<p align="center">
  <!-- Contribution streak card -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=kuldeepsingh666&hide_border=true&background=0D1117&stroke=30363D&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF&sideLabels=E6EDF3&currStreakNum=E6EDF3&sideNums=E6EDF3&dates=E6EDF3">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=kuldeepsingh666&hide_border=true&background=F6F8FA&stroke=D0D7DE&ring=0969DA&fire=0969DA&currStreakLabel=0969DA&sideLabels=1F2328&currStreakNum=1F2328&sideNums=1F2328&dates=1F2328">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=kuldeepsingh666&hide_border=true&background=0D1117&stroke=30363D&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF&sideLabels=E6EDF3&currStreakNum=E6EDF3&sideNums=E6EDF3&dates=E6EDF3" width="62%">
  </picture>
</p>

### Education

**Modern College of Arts, Science and Commerce (Autonomous), Pune** · 2021 – 2024<br>
Bachelor of Computer Applications (Science) — CGPA **8.8**

---

Reach me at **kuldeepsinghofficial@zohomail.in** or connect on [LinkedIn](https://linkedin.com/in/kuldeepsingh666).
