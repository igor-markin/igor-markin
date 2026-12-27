# Igor Markin

**Senior AI Engineer · LLM products, AI agents, Python.**
Six years in product teams, Python and TypeScript. Looking for a hands-on role in an AI product.

- **Adzz:** cut the cost of one article from $40 to $0.50 with an LLM content pipeline for 58 ad campaigns. Measured from API invoices and article volume.
- **Defacta:** took an AI fact-checking product from separate scripts to production. Cut one fact-check from $1–2 to under $0.40 and from 7 minutes to 1–3.
- **Tirgum:** a free on-device Hebrew-to-Russian translator for live calls. The translation is on screen 0.7–2.1 s after the speaker stops. 300+ people are on its beta waitlist.

Israel · hybrid or remote · [LinkedIn](https://www.linkedin.com/in/markin-pro/)
Russian (native) · English (working language at Adzz) · Hebrew (basic)

**Demo (1:10):** a real call to a clinic's phone menu, translated on an Android phone at real speed. The video is in English; the app translates Hebrew into Russian. Music made with Google Gemini.

https://github.com/user-attachments/assets/5eca9301-5a1f-4a70-8ba3-2117b323af90

## Flagship project: Tirgum

A translator for live phone calls and meetings that runs fully on my own devices (Mac and Android): no cloud, no paid APIs. I built it after a phone call in Hebrew got me the wrong doctor.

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

- **Defacta, Lead Engineer (Apr – Nov 2026).** AI fact-checking startup, team of seven, contract. Owned architecture, infrastructure, releases and the AI budget. Built the RAG pipeline and the first backend in about a month (FastAPI, Postgres), an LLM eval system and a gold dataset of 64 cases in English, Hebrew and Russian. Automated code review and merging with AI agents that escalate to a human. Set up monitoring and rollback for every production release on AWS.
- **Adzz, Team Lead, previously Senior Software Engineer (Mar 2023 – Apr 2026).** Performance marketing company with a network of content websites. Promoted to Team Lead in five months; led six developers and kept writing code. Responsible for 12 internal projects, five of them built from scratch (Node.js, TypeScript, React). Code review, tests and CI/CD: rollbacks stopped, releases became weekly. Also built the team's MCP monorepo of AI tools.
- **Earlier:** Software Engineer at Claustrophobia, an international escape room network (booking system, admin panel, online store; key admin pages from 2 minutes to under 2 seconds). Python Developer at Legsy (Telegram bots). Before that, freelance web development.

## Other projects

| Project | What it is |
| --- | --- |
| Family AI assistant (private) | In daily use: Claude agents run the tasks and documents of my family. My own agent harness with an MCP server, hooks that block unapproved actions, and CI tests; agentic RAG with hybrid search, so each agent loads only what its task needs. |
| [llama.cpp on ARM Mali](https://github.com/igor-markin/llama-cpp-opencl-mali) | An OpenCL backend patch with my own Q8_0 matrix kernel, about 6× faster than the stock one, and [a shim](https://github.com/igor-markin/mali-opencl-hybris) that lets Linux programs use the Android GPU driver (C). |
| [Hebrew frequency list 2026](https://github.com/igor-markin/hebrew-frequency-list-2026) | The top 3,000 word families of modern Hebrew, counted over 194 million words with DictaBERT lemmas. |

Most of my production work lives in private company repositories.

## Skills

- **AI:** LLM APIs (OpenAI, Anthropic, Google, Mistral, Cerebras; OpenRouter), AI agents, RAG, LLM evals, harness, context and prompt engineering, embeddings, vector DB, MCP, Claude Code, Codex
- **On-device AI:** streaming ASR (Zipformer), machine translation, llama.cpp, MLX
- **Backend:** Python, FastAPI, Django, Celery, Node.js, GraphQL, PostgreSQL, pgvector, Supabase, Redis
- **Also:** TypeScript, React, Electron, Kotlin (Android), Chrome extensions, Playwright, Docker, GitHub Actions, AWS, Linux
