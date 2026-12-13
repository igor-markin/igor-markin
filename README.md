# Igor Markin

**Senior Full-Stack Engineer · Tech Lead.** I build reliable AI systems and products.

- **Adzz:** an LLM content pipeline I built cut the cost of one article from $40 to $0.50 across 58 projects (my own measurement from API invoices and article volume).
- **Defacta:** as the lead engineer in a team of seven, took an LLM product to a web app and a Chrome extension in production in 8 months.
- 6 years in product teams, team lead since 2023, after 5 years of freelance web development.

Israel · remote or hybrid (Haifa area, Tel Aviv) · [LinkedIn](https://www.linkedin.com/in/markin-pro/)
Russian (native) · English (working proficiency) · Hebrew (basic)

Open to Senior Full-Stack and Tech Lead roles in LLM systems and AI agents, as employee or contractor.

## What I've shipped

- **Defacta, Lead Engineer (contract, Apr – Nov 2026).** An early-stage startup that checks claims and sources with LLMs. I took it from a backend pipeline to a web app and a Chrome extension in production, with accounts, credits and payments. I owned the architecture, infrastructure, releases and the choice of models by quality, speed and cost. Moved the product onto AWS and set up releases from GitHub Actions with a bridge that cut API errors during a release from about 40 s of 502s to a few seconds. I reviewed and merged every pull request before production.
- **Adzz, Senior Software Engineer, Team Lead (2023 – 2026).** Joined as a senior engineer and grew into team lead of six developers. Built the internal platform (CRM, marketplace, QA bots), brought in code review and CI/CD, kept writing code. Built the LLM content pipeline from scratch and kept business rules in code, not in prompts.
- **Browser automation at scale.** Playwright jobs that work with thousands of external sites a day, including sites without an API.
- **Claustrophobia.** Key admin pages went from 2 minutes to under 2 seconds after SQL work and caching.

## Own projects

| Project | What it is |
| --- | --- |
| [Hebrew Live](https://github.com/igor-markin/hebrew-live) | Live Hebrew phone calls translated into Russian, fully on-device, no cloud and no paid APIs. Android (Kotlin) and macOS (Electron, Python/MLX): streaming Hebrew speech recognition with the translated phrase on screen 0.7–2.1 s after the speaker stops, and a compact neural translator (Bergamot, 0.13–0.46 s per phrase on the phone) chosen after benchmarking LLMs on 376 phrases and real calls. |
| [Hebrew Live for Android](https://github.com/igor-markin/hebrew-live-mobile) | The phone-only build of Hebrew Live, with no Mac in the loop: streaming Hebrew speech recognition (sherpa-onnx) and Firefox's Bergamot translator run on the phone's CPU, for the microphone or the other side of a phone call (Kotlin). |
| [Tirgum](https://github.com/igor-markin/tirgum) | Offline Hebrew/English to Russian translators: a Chrome extension (TypeScript) and an Android app (Kotlin), with Mozilla's open models and Firefox's translation engine. A lighter model cut whole-page translation from 21–25 s to 3–4 s and memory from 1,134 MB to 348 MB. |
| [llama.cpp on ARM Mali](https://github.com/igor-markin/llama-cpp-opencl-mali) | An OpenCL backend patch with my own Q8_0 matrix kernel, about 6× faster than the stock one, and [a shim](https://github.com/igor-markin/mali-opencl-hybris) that lets Linux programs use the Android GPU driver (C). |
| [Hebrew frequency list 2026](https://github.com/igor-markin/hebrew-frequency-list-2026) | The top 3,000 word families of modern Hebrew, counted over 194 million words of speech, subtitles and news with DictaBERT lemmas, with stability checks. |
| Personal AI assistant (private) | An agent system I use every day: Claude Code agents with my own MCP server (Python, PostgreSQL), hybrid keyword and embedding search, scheduled runs and human approval for risky actions. |

Most of my production work lives in private company repositories.

## How I work

- I use AI coding agents every day. I write the spec and the architecture, review every change and test the result myself.
- Tests, migrations, backups and monitoring are part of the product.
- I do best in small teams: from an unclear request to a working release, and I stay after launch.

## Stack

Python · FastAPI · Django · Celery · Node.js · TypeScript · GraphQL · PostgreSQL · pgvector · Supabase · Redis · React · Vite · Electron · Kotlin (Android) · Chrome extensions · Playwright · Docker · GitHub Actions · AWS · Linux · LLM APIs, AI agents, MCP, RAG, embeddings, hybrid search, model evaluation · LoRA · llama.cpp · MLX · Claude Code · Codex
