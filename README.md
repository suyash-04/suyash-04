<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Suyash Adhikari — AI Systems & Agentic Security Engineer" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/suyash-adhikari-b8aaa5268/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://discord.com/users/suyash2828">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <a href="https://hiring-agent-lovat.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-Hiring_AI_Platform-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="Hiring AI Platform Live Demo" />
  </a>
</p>

---

### About

I engineer **protocol-layer security for AI agents**, **production-grade agentic systems**, and **physics-informed scientific ML models**. My work focuses on taking AI beyond fragile prototypes—combining deterministic guardrails, low-latency local inference, cryptographic auditability, and rigorous empirical evaluation.

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>🛡️ Agentic Security &amp; Protocols</strong><br/>
      <sub>Zero-trust MCP reverse proxies, runtime session taint FSMs, local INT8 ONNX prompt-injection detection, outbound DLP, and Ed25519 hash-chained audit ledgers.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>⚙️ Production Agentic Systems</strong><br/>
      <sub>Bounded LangGraph workflows, <code>pgvector</code> hybrid retrieval, XML-sandboxed guardrails, HITL approval gates, OpenTelemetry / Langfuse tracing, and golden-dataset evals.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>🔬 Scientific ML &amp; Deep Learning</strong><br/>
      <sub>Domain-decomposed conservative PINNs (cPINNs) for PDE-constrained geophysical modeling, Monte Carlo uncertainty quantification, and from-scratch PyTorch Transformers.</sub>
    </td>
  </tr>
</table>

---

### Featured Projects

#### 1. [`mcp-gate`](https://github.com/suyash-04/mcp-gate) — Zero-Trust Protocol-Layer Security Proxy & `stdio` Sidecar for MCP
> Intercepts Model Context Protocol (MCP) Streamable HTTP and local `stdio` JSON-RPC 2.0 traffic between LLM agents (Claude Code/Desktop, Cursor, LangGraph, Gemini/OpenAI) and upstream tool servers—stopping agentic exploits without modifying client code or prompts.

- **Threat Coverage:** Defends against post-approval tool rug pulls (SHA-256 schema pinning in PostgreSQL + TOCTOU enforcement), direct & split-instruction tool poisoning (`<2ms` multilingual heuristics + INT8 ONNX DeBERTa classifier), cross-tool data exfiltration (Redis session taint FSM + WebSocket HITL Step-Up Approval UI), and secret leaks (outbound DLP + SHA-256/Ed25519 tamper-evident audit ledger).
- **Verified Benchmarks:** `0.0% ASR` & `0.0% FPR` across a 60-scenario standard suite · **`1.04ms p95`** steady-state proxy overhead · **`17.29ms p95`** full CPU ONNX inspection · **`100%`** fail-closed reliability under Redis/Postgres faults.
- **Stack:** `Python` · `FastAPI` · `Asyncio` · `ONNX Runtime (INT8)` · `PostgreSQL 16` · `Redis 7` · `React + Tailwind` · `OpenTelemetry / Jaeger` · `Prometheus` · `Docker`

<br/>

#### 2. [`Hiring_Agent`](https://github.com/suyash-04/Hiring_Agent) — Production Agentic AI Hiring Platform (v2.0) &nbsp;·&nbsp; [Live App](https://hiring-agent-lovat.vercel.app) &nbsp;·&nbsp; [API Docs](https://hiring-agent-2832.onrender.com/docs)
> Full-stack AI recruiting & evaluation platform pairing bounded LangGraph workflows and `pgvector` semantic search with deterministic Python math, security guardrails, and human-in-the-loop outreach.

- **Architecture:** Bounded LangGraph JD & Rubric Architect, `pgvector` hybrid resume screening & blind-review PII masking, XML-sandboxed prompt-injection hard-blocks, AI Interview Copilot, HITL email approval outbox (Gmail REST API / Resend), private 1:1 `.ics` scheduling, and Langfuse OTLP trace waterfalls.
- **Verified Benchmarks (`gemini-3.5-flash-lite`):** **`100%`** ranking monotonicity (`strong > partial > weak`) · **`100%`** prompt-injection block rate · **`100%`** deterministic weighted-score math · **`$0.031 / 100 resumes`**.
- **Stack:** `Python 3.12` · `FastAPI` · `LangGraph` · `PostgreSQL + pgvector` · `Redis + ARQ` · `MinIO` · `React 19 + TypeScript` · `TanStack Query` · `Langfuse OTLP` · `Docker Compose`

<br/>

#### 3. [`PINN`](https://github.com/suyash-04/PINN) — Domain-Decomposed cPINN for Rainfall-Induced Landslide Prediction *(Research)*
> Physics-Informed Neural Network solving Richards' unsaturated flow equation through a two-material hillslope and evaluating infinite-slope stability for the **2014 Jure Landslide (Sindhupalchok, Nepal)**—reproducible research codebase in publication preparation.

- **Methodology:** Two-subdomain conservative PINN (cPINN) coupled via pressure-head and Darcy-flux continuity across a 5-order-of-magnitude permeability (`Ks`) jump, anchored against HYDRUS-1D observations, with post-processed (non-circular) Factor-of-Safety, Method of Manufactured Solutions (MMS) code verification, and an automated `make` → LaTeX figure/table pipeline.
- **Key Finding:** Across Monte Carlo parameter-range sweeps, modelled rainfall infiltration accounts for only **`1–4%`** of failure probability—demonstrating that slope geometry and shear-strength uncertainty dominate instability.
- **Stack:** `PyTorch` · `SciPy / NumPy` · `HYDRUS-1D` · `cPINN` · `Monte Carlo UQ` · `Matplotlib` · `LaTeX` · `Make`

---

### Additional Projects & Foundations

| Project | Description | Core Stack |
| :--- | :--- | :--- |
| [**`transformers`**](https://github.com/suyash-04/transformers) | From-scratch PyTorch implementation of *"Attention Is All You Need"* (6 layers, 8 heads, `d_model=512`) for Nepali–English Neural Machine Translation, with custom tokenizers, TensorBoard training, and attention visualization. | `PyTorch` · `Hugging Face Tokenizers` · `TensorBoard` |
| **Agentic & LangGraph Labs**<br/><sub>[`chatbot_in_Langgraph`](https://github.com/suyash-04/chatbot_in_Langgraph) · [`Langraph`](https://github.com/suyash-04/Langraph) · [`Langsmith`](https://github.com/suyash-04/Langsmith)</sub> | Hands-on engineering labs exploring stateful LangGraph agent workflows, memory architectures, corrective/self-RAG patterns, and LangSmith observability. | `LangGraph` · `LangChain` · `LangSmith` |
| [**`Kidney-Disease-Classification`**](https://github.com/suyash-04/Kidney-Disease-Classification) | Earlier foundational end-to-end MLOps project: CNN transfer-learning medical image classifier with reproducible pipelines, experiment tracking, web UI, and containerized deployment. | `TensorFlow` · `Flask` · `DVC` · `MLflow` · `Docker` |

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **AI / ML & Agentic** | ![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=3776AB) ![PyTorch](https://img.shields.io/badge/PyTorch-1E293B?style=flat-square&logo=pytorch&logoColor=EE4C2C) ![LangGraph](https://img.shields.io/badge/LangGraph-1E293B?style=flat-square&logo=langchain&logoColor=34D399) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-1E293B?style=flat-square&logo=onnx&logoColor=38BDF8) ![TensorFlow](https://img.shields.io/badge/TensorFlow-1E293B?style=flat-square&logo=tensorflow&logoColor=FF6F00) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-1E293B?style=flat-square&logo=huggingface&logoColor=FFD21E) |
| **Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-1E293B?style=flat-square&logo=fastapi&logoColor=009688) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_pgvector-1E293B?style=flat-square&logo=postgresql&logoColor=60A5FA) ![Redis](https://img.shields.io/badge/Redis-1E293B?style=flat-square&logo=redis&logoColor=EF4444) ![Docker](https://img.shields.io/badge/Docker-1E293B?style=flat-square&logo=docker&logoColor=2496ED) ![Flask](https://img.shields.io/badge/Flask-1E293B?style=flat-square&logo=flask&logoColor=E2E8F0) ![C++](https://img.shields.io/badge/C_/_C++-1E293B?style=flat-square&logo=cplusplus&logoColor=60A5FA) |
| **Frontend & Tooling** | ![React](https://img.shields.io/badge/React-1E293B?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-1E293B?style=flat-square&logo=typescript&logoColor=3178C6) ![Vite](https://img.shields.io/badge/Vite-1E293B?style=flat-square&logo=vite&logoColor=A78BFA) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1E293B?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![Linux](https://img.shields.io/badge/Linux-1E293B?style=flat-square&logo=linux&logoColor=FACC15) ![Git](https://img.shields.io/badge/Git-1E293B?style=flat-square&logo=git&logoColor=F05032) |
| **Observability & MLOps** | ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-1E293B?style=flat-square&logo=opentelemetry&logoColor=F5A800) ![Prometheus](https://img.shields.io/badge/Prometheus-1E293B?style=flat-square&logo=prometheus&logoColor=E6522C) ![Langfuse](https://img.shields.io/badge/Langfuse-1E293B?style=flat-square&logo=opentelemetry&logoColor=818CF8) ![MLflow](https://img.shields.io/badge/MLflow-1E293B?style=flat-square&logo=mlflow&logoColor=38BDF8) ![DVC](https://img.shields.io/badge/DVC-1E293B?style=flat-square&logo=dvc&logoColor=945DD6) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1E293B?style=flat-square&logo=githubactions&logoColor=2088FF) |

---

### GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=suyash-04&show_icons=true&hide_border=true&bg_color=00000000&title_color=38BDF8&icon_color=818CF8&text_color=CBD5E1" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=suyash-04&show_icons=true&hide_border=true&bg_color=00000000&title_color=0284C7&icon_color=4F46E5&text_color=334155" />
    <img height="165" alt="Suyash Adhikari's GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=suyash-04&show_icons=true&hide_border=true&bg_color=00000000&title_color=38BDF8&icon_color=818CF8&text_color=CBD5E1" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=suyash-04&layout=compact&hide_border=true&bg_color=00000000&title_color=38BDF8&text_color=CBD5E1" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=suyash-04&layout=compact&hide_border=true&bg_color=00000000&title_color=0284C7&text_color=334155" />
    <img height="165" alt="Suyash Adhikari's Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=suyash-04&layout=compact&hide_border=true&bg_color=00000000&title_color=38BDF8&text_color=CBD5E1" />
  </picture>
</div>
