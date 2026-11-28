## Hi, I'm Aman

Backend and AI engineer based in Noida, India. I build backend services in Python and Go, and I work on evaluating LLM systems: how to measure whether a model, a RAG pipeline or an agent is actually doing the right thing.

- Previously **AI/LLM Analyst at Innodata** (Dec 2025 – Oct 2026), working on LLM evaluation: function-calling and tool-use review, pairwise response comparison, and rubric-based quality checks
- Contributing to open-source LLM evaluation and observability tools: **DeepEval**, **Opik**, **promptfoo** and **Langfuse**
- B.Tech in Computer Science, SRM Institute of Science and Technology (2023)
- Open to backend and AI engineering roles

### Projects

**[judgemeter](https://github.com/aman-singh01/judgemeter)** · [![PyPI](https://img.shields.io/pypi/v/judgemeter)](https://pypi.org/project/judgemeter/)
Python library for checking whether an LLM judge can be trusted: agreement with human labels (Cohen's kappa with confidence intervals), position bias across answer orderings, and self-consistency across repeated runs. Reads judge results straight from promptfoo and DeepEval, and includes a CLI that can fail CI when judge agreement drops.
`Python` `Statistics` `LLM evaluation` `CLI` `GitHub Actions`

**[India Flight Status](https://github.com/aman-singh01/india-flight-status)** · [Live demo](https://india-flight-status.onrender.com)
Live status board for domestic flights over India, built on public ADS-B data. Merges several ADS-B feeds with the Delhi airport schedule, resolves routes, detects takeoffs and landings, and streams updates to a live map with historical playback.
`Python` `FastAPI` `WebSockets` `SQLite` `MapLibre` `Docker`

**[Khoj](https://github.com/aman-singh01/khoj-nepal-floods)** · [Live demo](https://khoj-nepal-floods.vercel.app)
Missing-persons finder for the 2026 Nepal floods. Typo- and transliteration-tolerant name search, record exchange with other registries over the PFIF standard, privacy-first data handling and a moderation queue.
`Next.js 15` `TypeScript` `Postgres` `Drizzle` `Vitest`

### Open source

- **DeepEval** · [#3804](https://github.com/confident-ai/deepeval/pull/3804): fixed a crash in `FaithfulnessMetric`, `ContextualRelevancyMetric` and `TurnFaithfulnessMetric` when retrieval context contains structured `RetrievedContextData` items (found and reported in [#3803](https://github.com/confident-ai/deepeval/issues/3803))
- **DeepEval** · [#3829](https://github.com/confident-ai/deepeval/pull/3829): new community `PositionConsistencyMetric` that checks whether an arena LLM judge picks the same winner when only the contestant order changes, with balanced orderings and repeat runs to separate position bias from judge noise (design reviewed in [#3806](https://github.com/confident-ai/deepeval/issues/3806))
- **Opik** · [#9841](https://github.com/comet-ml/opik/pull/9841): opt-in anonymization of dictionary keys in the Python SDK, so personal data used as a key is redacted before traces are logged
- **promptfoo** · [#12638](https://github.com/promptfoo/promptfoo/pull/12638): BLEU, GLEU, METEOR and ROUGE assertions now accept numeric reference values instead of failing
- **Langfuse** · [#2172](https://github.com/langfuse/langfuse-python/pull/2172): values passed to `get_langchain_prompt()` stay literal, so braces in them no longer turn into LangChain variables and break formatting
- **lm-evaluation-harness** · [#4675](https://github.com/EleutherAI/lm-evaluation-harness/pull/4675): `exact_match` with `ignore_punctuation` now also strips Unicode punctuation (curly quotes, CJK full stops, en dashes), so non-ASCII answers are scored correctly

### Tech

**Languages:** Python, Go, Java, TypeScript, JavaScript, SQL
**Backend:** FastAPI, Django REST Framework, Node.js, WebSockets
**Data:** PostgreSQL, PostGIS, SQLite, Redis
**AI / LLM:** RAG, LangGraph, LangChain, MCP, DeepEval, LLM evaluation, LoRA/QLoRA fine-tuning
**Frontend:** React, Next.js, Tailwind CSS
**Tooling:** Docker, GitHub Actions, Vercel, Render, Fly.io

### Publication

**CNN-based brain tumor detection**, IEEE INDIACom 2023

### Contact

Email: singhaman232001@gmail.com
