# Igor Markin

**Senior AI Engineer · LLM systems, model evaluation, on-device AI (Python).**
I take AI products from prototype to production and make them cheap enough to run.

- **Adzz:** cut the cost of one article from $40 to $0.50 (80× cheaper) with an LLM content pipeline for 58 active client ad campaigns. Measured from API invoices and article volume.
- **Defacta:** cut the cost of one fact-check from $1–2 to under $0.02, and its time from about 7 minutes to 1–3, by choosing a model for each pipeline step after comparing quality, speed and cost.
- **Tirgum:** a free on-device Hebrew-to-Russian translator for live calls. The translated phrase is on screen 0.7–2.1 s after the speaker stops.

**Six years in product teams**, Python backend first. Lead engineer at Defacta, an AI fact-checking startup (2026); before that, team lead of six developers at Adzz (2023–2026).

Israel · remote or hybrid (Haifa area, Tel Aviv) · [LinkedIn](https://www.linkedin.com/in/markin-pro/)
Russian (native) · English (working proficiency) · Hebrew (basic)

<!-- DEMO: put the 60–90 s Tirgum video here when it is recorded, e.g. [![Tirgum live call demo](thumbnail.png)](VIDEO_URL) -->

## Flagship project: Tirgum

A translator for live phone calls and meetings that runs fully on my own devices (Mac and Android): no cloud, no paid APIs. I built it for my own calls in Hebrew.

| Repository | What it is |
| --- | --- |
| [Tirgum Live](https://github.com/igor-markin/tirgum-live) | The Mac core: streaming Hebrew speech recognition (Zipformer) and translation, served to the phone and the browser over Tailscale; plus a macOS desktop app (alpha). Python, MLX, Electron. |
| [Tirgum Live for Android](https://github.com/igor-markin/tirgum-live-mobile) | The phone app (Kotlin): captures the other side of a call or the microphone and shows the Hebrew and the Russian. |
| [Tirgum for Chrome](https://github.com/igor-markin/tirgum) | The browser extension (TypeScript): translates web pages offline with Mozilla's Bergamot. |

What I measured, and how:

- **Model choice.** Evaluated 10+ open translation models. A 1.8B model (Tencent Hy-MT3) with a shared glossary of names and terms got the meaning right in 87 of 100 Common Voice phrases (LLM-judged), close to the 4B model it replaced (88), and 1.5× faster.
- **Speed versus quality on the phone.** Mozilla's compact Bergamot: 65 of 100 on the same phrases, at 0.13–0.46 s per phrase on an Android phone.
- **Chrome.** Whole-page translation went from 21–25 s to 3–4 s after switching to Bergamot and running fewer WebAssembly workers, each of which had loaded its own copy of the model.
- **Error analysis.** 41 real call logs: 50 errors classified by type, 13 fixed in the first iteration.

## Experience

- **Defacta, Lead Engineer (Apr – Nov 2026).** AI fact-checking startup: an LLM pipeline that checks claims and sources, delivered as a web app and a Chrome extension. Lead engineer in a seven-person team; owned architecture, infrastructure, releases and the budget for cloud, AI APIs and tools. Built the first working backend in about a month (FastAPI, Postgres), evidence retrieval across three web search APIs, accounts, credits and Stripe billing. Ran it on AWS for under $200 a month; reviewed every pull request before production.
- **Adzz, Senior Software Engineer, Team Lead (Mar 2023 – Apr 2026).** International performance marketing company. Besides the content pipeline: replaced two people's manual work with Playwright automation across 10,000–20,000 external sites a week; built the team's MCP monorepo of AI tools; built or led 12 internal projects (Node.js, TypeScript, React). Led an on-site team of six developers: code review and CI/CD with automated tests, rollbacks stopped, weekly releases.
- **Earlier:** backend at Claustrophobia (admin pages from 2 min to under 2 s), Python at Legsy, five years of freelance web development.

## Other projects

| Project | What it is |
| --- | --- |
| Family AI assistant (private) | Claude agents, a Telegram bot and my own MCP server with hybrid search (keywords plus embeddings in Postgres with pgvector). Since Nov 2026 it handles our family's tasks, bills and documents (760+ tasks, 290+ documents). |
| [llama.cpp on ARM Mali](https://github.com/igor-markin/llama-cpp-opencl-mali) | An OpenCL backend patch with my own Q8_0 matrix kernel, about 6× faster than the stock one, and [a shim](https://github.com/igor-markin/mali-opencl-hybris) that lets Linux programs use the Android GPU driver (C). |
| [Hebrew frequency list 2026](https://github.com/igor-markin/hebrew-frequency-list-2026) | The top 3,000 word families of modern Hebrew, counted over 194 million words with DictaBERT lemmas. |

Most of my production work lives in private company repositories.

## Skills

- **AI:** LLM APIs (OpenAI, Anthropic, Google, Mistral, Cerebras; OpenRouter), AI agents, MCP, model evaluation and selection, LLM cost optimization, error analysis, RAG, embeddings, hybrid search
- **On-device AI:** streaming ASR (Zipformer), machine translation, llama.cpp, MLX
- **Backend:** Python, FastAPI, Django, Celery, Node.js, GraphQL, PostgreSQL, pgvector, Supabase, Redis
- **Also:** TypeScript, React, Electron, Kotlin (Android), Chrome extensions, Playwright, Docker, GitHub Actions, AWS, Linux
