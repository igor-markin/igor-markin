# Igor Markin

**Hands-on AI tech lead.** I take LLM products from an empty repository to paid production and keep them cheap to run.

- **Adzz:** an LLM content pipeline I designed cut the cost of one article from $40 to $0.50, across 58 projects.
- **Defacta:** from the first commit to paid plans in 7 months, as the lead engineer in a team of six.
- 11 years of experience, 3+ years in lead roles.

Israel · remote or hybrid (Haifa area, Tel Aviv) · [LinkedIn](https://www.linkedin.com/in/markin-pro/)
Russian (native) · English (professional working) · Hebrew (basic, learning)

Open to Tech Lead, Team Lead and Senior Full-Stack roles in LLM systems and AI agents, as employee or contractor.

## What I've shipped

- **Defacta, Lead Engineer (contract, Mar – Nov 2026).** An early-stage startup that checks claims and sources with LLMs. I took it from a backend pipeline to a web app and a Chrome extension in production, with accounts, credits and payments. I owned the architecture, releases, production support and the choice of models by quality, speed and cost. 347 merged pull requests of my own, 158 reviewed.
- **Adzz, Team Lead (2023 – 2026).** Led four engineers, brought in code review and CI/CD, kept writing code. Designed the LLM content pipeline from scratch and kept business rules in code, not in prompts.
- **Browser automation at scale.** Playwright jobs that work with thousands of external sites a day, including sites without an API.
- **Claustrophobia.** Key admin pages went from 2 minutes to under 2 seconds after SQL work and caching.

## Own projects

| Project | What it is |
| --- | --- |
| [Hebrew Live](https://github.com/igor-markin/hebrew-live) | Live Hebrew phone calls translated into Russian, fully on-device, no cloud and no paid APIs. Android (Kotlin) and macOS (Electron, Python/MLX): streaming Hebrew speech recognition with words on screen in 1–2 s, a compact neural translator (Bergamot) after benchmarking LLMs on 376 phrases and real calls. |
| [Tirgum](https://github.com/igor-markin/tirgum) | A Chrome extension that translates web pages and selected text from Hebrew and English to Russian entirely on the device, with Mozilla's open models and Firefox's translation engine. |
| [llama.cpp on ARM Mali](https://github.com/igor-markin/llama-cpp-opencl-mali) | An OpenCL backend patch with my own Q8_0 matrix kernel, about 6× faster than the stock one, and [a shim](https://github.com/igor-markin/mali-opencl-hybris) that lets Linux programs use the Android GPU driver (C). |
| [Hebrew frequency list 2026](https://github.com/igor-markin/hebrew-frequency-list-2026) | The top 3,000 word families of modern Hebrew, counted over 194 million words of speech, subtitles and news with DictaBERT lemmas, with stability checks. |
| Personal AI assistant (private) | An agent system I use every day: Claude Code agents with my own MCP server (Python, PostgreSQL), hybrid keyword and embedding search, scheduled runs and human approval for risky actions. |
| [Live Markdown Preview](https://github.com/igor-markin/live-markdown-preview) | A local-first Markdown editor with no backend: drafts in IndexedDB, rendering in a Web Worker, sanitized HTML, conflict detection across tabs. |

Most of my production work lives in private company repositories.

## How I work

- I use AI coding agents every day. I write the spec and the architecture, review every change and test the result myself.
- Tests, migrations, backups and monitoring are part of the product.
- I do best in small teams: from an unclear request to a working release, and I stay after launch.

## Stack

Python · FastAPI · Django · Celery · Node.js · TypeScript · GraphQL · PostgreSQL · pgvector · Supabase · Redis · React · Vite · Electron · Kotlin (Android) · Chrome extensions · Playwright · Docker · GitHub Actions · AWS · Linux · LLM APIs, AI agents, MCP, RAG, embeddings, hybrid search, model evaluation · LoRA · llama.cpp · MLX · Claude Code · Codex
