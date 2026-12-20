# Ankit Kumar

I'm a Data Science and Engineering undergraduate at IISER Bhopal, a research intern at IIT Indore, and someone who doesn't close the laptop until the thing I started actually works.

I build applied AI systems end to end — from multimodal models and speech pipelines to async backends, real-time interfaces, and production deployment. My main interests are speech and emotion AI, multimodal learning, NLP, and the engineering required to make ML systems reliable outside a notebook.

[Email](mailto:ankitk24@iiserb.ac.in) · [LinkedIn](https://www.linkedin.com/in/ankit-kumar-476b35378/) · [GitHub](https://github.com/AnkitKumarIISERB)

---

## Currently

- Research Intern at **IIT Indore**, working on NLP and multimodal AI.
- Building systems around audio, language, emotion, retrieval, and real-time inference.
- Looking for **remote contract work in ML engineering or applied AI**.

---

## Things I've shipped

**[Voice Journal AI](https://voicejournal-app.vercel.app)** — full-stack voice journaling with multimodal emotion analysis. It combines WavLM acoustic emotion features with Whisper transcription and Llama-3.1 semantic analysis, then presents a continuous valence score on a live dashboard. The backend uses FastAPI, Redis, Celery, WebSockets, encrypted storage, JWT authentication, Prometheus metrics, pytest, GitHub Actions, and Docker Compose.

`WavLM` `Whisper` `Llama-3.1` `FastAPI` `Celery` `Redis` `WebSocket` `React` `Docker`

**[Aria](https://aria-multimodal-analyzer.vercel.app/)** — real-time multimodal conflict detection between facial and vocal emotion. MediaPipe FaceMesh 468-landmark geometry and WavLM embeddings are processed over dual WebSocket streams and fused every 500 ms, with graceful degradation when either modality becomes stale or unavailable.

`WavLM` `MediaPipe` `scikit-learn` `FastAPI` `WebSockets` `React` `Framer Motion`

**[PaperMind](https://papermind-lemon.vercel.app)** — semantic search and RAG Q&A over 200+ research papers. It uses sentence-transformers and pgvector for retrieval, grounded Llama-3.1 answers through Groq, and a paper-similarity knowledge graph generated with a single in-database cosine-similarity query.

`sentence-transformers` `pgvector` `Groq` `Llama-3.1` `FastAPI` `SQLAlchemy` `Neon`

---

## Open source

### [aeon](https://github.com/aeon-toolkit/aeon)

Contributor to **aeon**, a JMLR-published Python library for time-series machine learning. I have **11 merged pull requests** covering bug fixes, tests, documentation, and maintenance, all reviewed and accepted by maintainers:

- **[PR #4126](https://github.com/aeon-toolkit/aeon/pull/4126)**: fixed robust STL by preserving trend and seasonal buffers between outer iterations instead of resetting them to zero. This aligns robust trend and seasonal outputs with statsmodels to about 1e-13 and adds a regression test for fixed values.
- **[PR #4046](https://github.com/aeon-toolkit/aeon/pull/4046)**: fixed `z_normalization` returning -1 for constant series such as `np.full(10, 1 / 3)` because of floating-point rounding in the standard deviation; added exact constant-series detection and regression tests across float dtypes.
- **[PR #4040](https://github.com/aeon-toolkit/aeon/pull/4040)**: restored the missing low-pass LOESS step in `STLSeriesTransformer` and extrapolated cycle-subseries, bringing default trend and seasonal outputs in line with statsmodels.
- **[PR #3998](https://github.com/aeon-toolkit/aeon/pull/3998)**: fixed `STLSeriesTransformer` returning all-NaN output with `robust=True` and large outliers. Traced the cause to `fastmath=True` letting the compiler drop an `np.isnan` fallback in the Numba kernels, and moved the fallback into `_est_point_nb`. Benchmarked it against the alternative `fastmath={"contract"}` fix, which was about 20% slower.
- **[PR #3986](https://github.com/aeon-toolkit/aeon/pull/3986)**: fixed STL leaving values unset after the last knot when `trend_jump` or `seasonal_jump` was 3 or more. Replaced two duplicated interpolation loops with one helper and added regression tests that fail on the old code.
- **[PR #3958](https://github.com/aeon-toolkit/aeon/pull/3958)**: made `HydraTransformer` raise a clear error for series shorter than 6 timepoints instead of failing obscurely.
- **[PR #3950](https://github.com/aeon-toolkit/aeon/pull/3950)**: fixed `sklearn_estimator_identifier` so it no longer unwraps sklearn transformers that have an `estimator` attribute.
- **[PR #3949](https://github.com/aeon-toolkit/aeon/pull/3949)**: added tests for `get_unchanged_and_required_params_as_str` and fixed its handling of variadic parameters such as `*args` and `**kwargs`.
- **[PR #3813](https://github.com/aeon-toolkit/aeon/pull/3813)**: reran the SAST and forecasting notebooks in a current Python 3.12 environment and removed stale `NameError` outputs from the rendered documentation.
- **[PR #3748](https://github.com/aeon-toolkit/aeon/pull/3748)**: cleared stale `ImportError` output from the `data_unequal` documentation notebook after identifying that it came from an incompatible previous sklearn environment.
- **[PR #3736](https://github.com/aeon-toolkit/aeon/pull/3736)**: standardized NumPy terminology by replacing remaining "indexes" references with "indices" in docstrings and comments across 13 files.


---

## How I work

I figure things out alone when I have to, and talk it through when that's faster. I work on problems until they're done — not “done for tonight.”

I'm equally comfortable reading a paper and implementing it from scratch, designing an async service around a model, or debugging why a Celery worker is blocking the event loop at 1am.

---

## Stack

```text
ML/AI       PyTorch · TensorFlow · HuggingFace · WavLM · RoBERTa · sentence-transformers · scikit-learn · XGBoost
Domains     Multimodal Fusion · NLP · Speech Processing · Affective Computing · RAG · Semantic Search
Backend     FastAPI · REST APIs · Celery · Redis · WebSockets · PostgreSQL · pgvector · SQLAlchemy · asyncpg · JWT
Frontend    React · TypeScript · JavaScript · Vite · Recharts · Framer Motion · Web Audio API · MediaRecorder API
Engineering Docker · Docker Compose · pytest · Git · GitHub Actions · Prometheus · Render · Vercel
Languages   Python · C++ · C · SQL · JavaScript · TypeScript · HTML/CSS · LaTeX
```

---

## What I'm looking for

Remote contract work in **ML engineering, applied AI, backend systems, or full-stack products with an ML core**. If you're building something in audio AI, multimodal systems, NLP, RAG, or real-time inference and need someone who ships, let's talk.

[ankitk24@iiserb.ac.in](mailto:ankitk24@iiserb.ac.in) · [LinkedIn](https://www.linkedin.com/in/ankit-kumar-476b35378/)
