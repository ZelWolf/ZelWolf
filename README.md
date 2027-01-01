# Ananay Chaudhry (`@ZelWolf`)

**AI/ML & Backend Engineer — LLM security, RAG systems, and production-grade Python services.**

[![Website](https://img.shields.io/badge/zelwolf.com-111827?style=flat-square&logo=vercel&logoColor=white)](https://zelwolf.com)
[![X](https://img.shields.io/badge/@ZelWolfBravo-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/ZelWolfBravo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ananaychaudhry)
[![GitHub](https://img.shields.io/badge/GitHub-@ZelWolf-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ZelWolf)

I build measurable AI systems, backend infrastructure, and local-first software—prioritizing clear system boundaries, reproducible benchmarks, and production hygiene over thin wrappers.

---

## Featured Engineering

### 🛡️ [Sentinel AI Trust Gateway](https://github.com/ZelWolf/ai-trust-gateway)
*OpenAI-compatible LLM security reverse proxy that inspects, redacts, and blocks risky prompts and outputs before they cross system boundaries.*

- **Dual-Layer Inspection:** Deterministic Layer 1 (Microsoft Presidio PII + regex secret scanning on inbound prompts and outbound responses at **~18 ms** latency) paired with semantic Layer 2 (ChromaDB policy retrieval + LangGraph LLM-as-a-Judge workflow).
- **Drop-In Proxy & Runtime Controls:** Exposes `/v1/chat/completions` with SSE streaming, `fast` mode, TTL/LRU caching, and live `/admin/policies/reload`.
- **Production Hygiene & Observability:** Redacting JSON logs, `/health`, `/ready`, and `/metrics` endpoints, non-root Docker builds, Streamlit SOC dashboard, and **67 passing unit tests** in CI.
- **Evaluated Performance:** **97.4% threat block rate** and **96.7% decision accuracy** across a 150-case adversarial benchmark.

`Python` · `FastAPI` · `LangGraph` · `ChromaDB` · `Presidio` · `spaCy` · `Pydantic` · `Docker` · `Streamlit`

---

### 🐺 [ZelWolf Lab](https://zelwolf.com)
*A solo-built suite of privacy-first, client-side web tools — zero accounts, zero ads, and zero file uploads.*

- **ShapeShifter:** 100% in-browser file utility for merging, splitting, and watermarking PDFs, image conversion/compression, Word-to-PDF export, and CSV ↔ JSON transforms.
- **Developer Tools:** `Ctrl+K` browser toolkit featuring a precision-preserving JSON Formatter/Diff, JWT Decoder, Cron Explainer, Regex Tester, Base64, UUID Generator, and Scratchpad.
- **ZelTrail:** Local-first task journal, Pomodoro focus timer, habit tracker, and full JSON backup/restore.
- **Packbound:** Interactive browser forest adventure mini-game built with Phaser.

`TypeScript` · `React` · `Next.js` · `Client-Side Processing` · `Phaser`

---

### 🧠 [SentimentScope](https://github.com/ZelWolf/movie_sentiment_analysis)
*A 4-layer Transformer built from first principles in PyTorch for end-to-end sentiment classification.*

- Implemented scaled dot-product attention, multi-head attention, feed-forward blocks, and a mean-pooling classification head from scratch—no high-level model wrappers.
- Trained and evaluated on **50,000 IMDB reviews**, achieving **75.9% test accuracy**.

`Python` · `PyTorch` · `Hugging Face Transformers` · `Pandas`

---

## Core Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, SQL (PostgreSQL), Bash |
| **AI / LLM & RAG** | PyTorch, Hugging Face, LangChain, LangGraph, ChromaDB, FAISS, FastEmbed, scikit-learn, XGBoost |
| **AI Security & NLP** | Microsoft Presidio, spaCy, Adversarial Evaluation, Guardrail Proxies |
| **Backend & Frontend** | FastAPI, Pydantic, REST APIs, SQLAlchemy, Streamlit, React, Next.js |
| **Infrastructure & Cloud** | Docker, GitHub Actions, Linux (Ubuntu), Apache Airflow, Microsoft Azure, AWS |

---

## Connect

- **Web & Tools:** [zelwolf.com](https://zelwolf.com)
- **X:** [@ZelWolfBravo](https://x.com/ZelWolfBravo)
- **LinkedIn:** [linkedin.com/in/ananaychaudhry](https://www.linkedin.com/in/ananaychaudhry)
- **GitHub:** [@ZelWolf](https://github.com/ZelWolf)
