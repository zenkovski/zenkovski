### Hi, I'm Lukáš 👋

I build **AI systems that run inside real businesses**: voice agents that answer the phone, RAG over company documents, and the automations that connect it all. Then I measure whether it actually works.

Based in Czechia · **open to remote work** (long-term contract or role) building custom AI systems.

---

#### 📞 Now: [NezmešCALL](https://nezmescall.cz), my own product

An AI phone receptionist for Czech small businesses. When the owner can't pick up, **Bob** answers in natural Czech, finds out what the caller needs, books a slot in the calendar and sends the owner a short summary. Live since December 2026, running for its first clients.

- Talks like a real receptionist, books appointments, passes urgent calls to the owner
- Knows who is calling before it answers, and filters out spam
- The owner controls Bob from a chat app, by text or voice message
- Each client gets their own separate setup, nothing is shared between clients

Built solo, end to end. The product is closed source. Try the demo line on [nezmescall.cz](https://nezmescall.cz).

---

#### 🧪 Public projects

I'm not an influencer. I'm pretty much a ghost on social media and I don't promote these repos anywhere, so don't look for stars or a crowd here. I started publishing some of my work so that people who open my profile can see what I can do and how varied it is.

What I care about is that you can see it and try it yourself. Almost every project has a live demo, so click around and test it. These are working projects, not mockups. I won't tell you everything is perfect: there is always something to improve, and I keep improving it.

**AI that gets measured**

| Project | What it is | Live | CI |
|---|---|---|---|
| [kontrola-faktur](https://github.com/zenkovski/kontrola-faktur) | Invoice checks where AI reads and code decides. Web, REST API, MCP. Eval: 40 / 40 decisions, 0 false approvals; 203 tests | [demo](https://kontrola-faktur.web-ukazka.pages.dev) | [![tests](https://github.com/zenkovski/kontrola-faktur/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/kontrola-faktur/actions/workflows/tests.yml) |
| [office-agent](https://github.com/zenkovski/office-agent) | An AI agent answers customer emails of a made-up shop. No refund without a checked photo or a live video, and a human approves the money. 32 exam emails incl. 8 fraud attempts: 32 / 32 (first run 31), 0 forbidden actions | [replay](https://office-agent.web-ukazka.pages.dev) | [![tests](https://github.com/zenkovski/office-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/office-agent/actions/workflows/tests.yml) |
| [rag-demo](https://github.com/zenkovski/rag-demo) | Cited-answer RAG over 4 Czech labour laws. Hybrid retrieval, FastAPI, MCP. 108 / 112 correct answers on 134 held-out questions | [lukas-rag.vercel.app](https://lukas-rag.vercel.app) | [![tests](https://github.com/zenkovski/rag-demo/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/rag-demo/actions/workflows/tests.yml) |
| [ai-red-team](https://github.com/zenkovski/ai-red-team) | I attack my own AI apps (invoice checker, RAG). 347 attacks, 23 findings, all Medium fixed | [report](https://red-team.web-ukazka.pages.dev) | [![tests](https://github.com/zenkovski/ai-red-team/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/ai-red-team/actions/workflows/tests.yml) |
| [qa-portfolio](https://github.com/zenkovski/qa-portfolio) | Playwright + TypeScript: UI, API, a11y, security, black-box tests of my RAG app. 117 cases in 4 browsers, 22 bug reports | [lukas-qa.vercel.app](https://lukas-qa.vercel.app) | [![tests](https://github.com/zenkovski/qa-portfolio/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/qa-portfolio/actions/workflows/tests.yml) |

**Built for people to use**

| Project | What it is | Live | CI |
|---|---|---|---|
| [blockout-to-film](https://github.com/zenkovski/blockout-to-film) | Plan a camera move with grey boxes in Blender, check it for free, then let an AI video model turn it into a film shot. Python tools and a step-by-step tutorial with four finished shots | [video](https://github.com/zenkovski/blockout-to-film#readme) | [![tests](https://github.com/zenkovski/blockout-to-film/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/blockout-to-film/actions/workflows/tests.yml) |
| [paper-to-menu](https://github.com/zenkovski/paper-to-menu) | Photo or voice in, printed A4 lunch menu out. Built for a local restaurant: about 30 minutes a day became 5. The model is not allowed to invent prices | [demo](https://paper-to-menu.vercel.app) | [![tests](https://github.com/zenkovski/paper-to-menu/actions/workflows/test.yml/badge.svg)](https://github.com/zenkovski/paper-to-menu/actions/workflows/test.yml) |
| [woodshop-case-study](https://github.com/zenkovski/woodshop-case-study) | Web shop and back office for a real Czech firewood business: orders, stock, delivery calendar, invoices, WhatsApp, AI phone assistant. Case study with a demo on made-up data, source is private | [demo](https://polinkarna.vercel.app) | |
| [stream-linkos](https://github.com/zenkovski/stream-linkos) | Collects links from live chat on Kick (a streaming site) into cards with previews and votes, live as people post them. Official Kick API, signed webhooks, message text is never stored. Made for Czech and Slovak streamers, so the site is in Czech | [stream-linkos.fun](https://stream-linkos.fun) | [![tests](https://github.com/zenkovski/stream-linkos/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/stream-linkos/actions/workflows/tests.yml) |
| [shader-gallery](https://github.com/zenkovski/shader-gallery) | 38 animated WebGPU backgrounds in 9 colours: pick one, see it live, copy the code. Built on the MIT `shaders` library, with my own mixes | [gallery](https://shadery.web-ukazka.pages.dev) | |
| [motion-kit](https://github.com/zenkovski/motion-kit) | Motion-design films as code: a web page draws each frame, a script composes the sound. Written so AI agents can use it, runs without a graphics card | [film](https://github.com/zenkovski/motion-kit#readme) | [![tests](https://github.com/zenkovski/motion-kit/actions/workflows/tests.yml/badge.svg)](https://github.com/zenkovski/motion-kit/actions/workflows/tests.yml) |

---

#### 🛠️ What I can build for you

- **Voice agents** that answer calls, book appointments and hand off to a human, connected to your calendar, CRM or messenger
- **RAG over your documents** with source citations and an honest "I don't know", measured on held-out questions
- **Automations and internal tools**: Python, REST APIs, webhooks, n8n / Make, Google Workspace, Cloudflare, VPS
- **Evaluation and tests** for AI features, so you know when a change makes things worse

**How I work:** I think through the approach and the running cost first. Then I build with AI coding agents (Claude Code) and measure the result. The AI writes and explores; I decide the design and own what ships. If AI is not the right tool, I say so.

**Stack:** Python · TypeScript / Node.js · FastAPI · MCP · ElevenLabs · Twilio · embeddings & BM25 · Playwright · Docker · GitHub Actions · Cloudflare · Vercel

📫 [LinkedIn](https://www.linkedin.com/in/luk%C3%A1%C5%A1-proch%C3%A1zka-635799228/) · [nezmescall.cz](https://nezmescall.cz) · ahoj@nezmescall.cz
