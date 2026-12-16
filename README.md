### Hi, I'm Lukáš 👋

I build **AI systems that run inside real businesses**: voice agents that answer the phone, RAG over company documents, and the automations that connect it all. Then I measure whether it actually works.

Based in Czechia · **open to remote work** (long-term contract or role) building custom AI systems.

---

#### 📞 Now: [NezmešCALL](https://nezmescall.cz), my own product

An AI phone receptionist for Czech small businesses. When the owner can't pick up, **Bob** answers in natural Czech, finds out what the caller needs, books a slot in the calendar and sends a summary to Telegram. Live since December 2026, running for its first clients.

```mermaid
flowchart LR
    A[Caller] -->|missed call is forwarded| B[Twilio number]
    B --> C[Voice agent<br/>ElevenLabs]
    C -->|before Bob speaks| D[Who is calling?<br/>past calls + public records]
    C -->|tools| E[Calendar · notes · transfer]
    C -->|after the call| F[Summary + transcript<br/>Telegram]
    F --> G[Owner confirms<br/>with one tap]
```

- **One isolated stack per client**: own number, agent, data store, Telegram bot and server process. Nothing is shared between clients.
- Owner controls Bob by chat or voice message: opening hours, greeting, voice, calendar.
- Knows who is calling before it answers (earlier calls, public business records) and warns about numbers banks say they never call from.
- Stack: ElevenLabs Agents · Twilio · Cloudflare Pages Functions · Node.js on a VPS · Telegram Bot API · Google Calendar · Gemini

The product code is private. The public projects below show how I build and test.

---

#### 🧪 Public projects

| Project | What it is | Live | CI |
|---|---|---|---|
| [kontrola-faktur](https://github.com/zenkovski/kontrola-faktur) | Invoice checks where AI reads and code decides. Web, REST API, MCP. Eval: 40 / 40 decisions, 0 false approvals; 123 tests | [demo](https://kontrola-faktur.web-ukazka.pages.dev) | [![tests](https://github.com/zenkovski/kontrola-faktur/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/kontrola-faktur/actions/workflows/tests.yml) |
| [rag-demo](https://github.com/zenkovski/rag-demo) | Cited-answer RAG over 4 Czech labour laws. Hybrid retrieval, FastAPI, MCP. 108 / 112 correct answers on 134 held-out questions | [lukas-rag.vercel.app](https://lukas-rag.vercel.app) | [![tests](https://github.com/zenkovski/rag-demo/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/rag-demo/actions/workflows/tests.yml) |
| [ai-red-team](https://github.com/zenkovski/ai-red-team) | I attack my own AI apps (invoice checker, RAG). 347 attacks, 23 findings, all Medium fixed | [report](https://red-team.web-ukazka.pages.dev) | |
| [qa-portfolio](https://github.com/zenkovski/qa-portfolio) | Playwright + TypeScript: UI, API, a11y, security, black-box tests of my RAG app. 117 cases in 4 browsers, 22 bug reports | [lukas-qa.vercel.app](https://lukas-qa.vercel.app) | [![tests](https://github.com/zenkovski/qa-portfolio/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/qa-portfolio/actions/workflows/tests.yml) |
| [motion-kit](https://github.com/zenkovski/motion-kit) | Motion design as code: renderer, sound toolkit, fonts and QA, written so AI agents can use it | | |

---

#### 🛠️ What I can build for you

- **Voice agents** that answer calls, book appointments and hand off to a human, connected to your calendar, CRM or messenger
- **RAG over your documents** with source citations and an honest "I don't know", measured on held-out questions
- **Automations and internal tools**: Python, REST APIs, webhooks, n8n / Make, Google Workspace, Cloudflare, VPS
- **Evaluation and tests** for AI features, so you know when a change makes things worse

**How I work:** I think through the approach and the running cost first. Then I build with AI coding agents (Claude Code) and measure the result. The AI writes and explores; I decide the design and own what ships. If AI is not the right tool, I say so.

**Stack:** Python · TypeScript / Node.js · FastAPI · MCP · ElevenLabs · Twilio · embeddings & BM25 · Playwright · Docker · GitHub Actions · Cloudflare · Vercel

📫 [LinkedIn](https://www.linkedin.com/in/luk%C3%A1%C5%A1-proch%C3%A1zka-635799228/) · [nezmescall.cz](https://nezmescall.cz) · ahoj@nezmescall.cz
