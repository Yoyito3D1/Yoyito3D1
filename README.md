<img src="https://github.com/Yoyito3D1/Yoyito3D1/blob/main/Background_Renewed.png?raw=true" alt="Jon Jordi Salvadó" width="100%">

# Jon Jordi Salvadó

Software engineer in Tarragona, Spain. I build automations, AI agents and data pipelines, mostly in TypeScript/JavaScript and Python, and I like them measured, tested and cheap to run.

My job title at Parrot Partners says *growth*, but most of what I ship there is code: integrations between the tools our clients run on, server-side conversion tracking, WhatsApp bots and scheduled AI agents that write reports.

**Open to** AI engineer, automation or full-stack / backend roles. Remote from Spain, or hybrid around Tarragona, Reus or Barcelona.

[LinkedIn](https://www.linkedin.com/in/jon-jordi-salvadó-pérez-0a6419303/) · [jonjordi.salvadoperez@gmail.com](mailto:jonjordi.salvadoperez@gmail.com) · [Ask my portfolio a question ↗](https://yoyito3d1.github.io/rag-portfolio/)

---

## Side projects

<table>
<tr>
<td width="50%" valign="top">

### [Ask about Jon: a RAG from scratch](https://github.com/Yoyito3D1/rag-portfolio)

Ask a question about my experience and the page shows every step it takes to answer: the embedding, the passages it retrieved on a 2-D map, the exact prompt and the cited answer.

Chunking, cosine search and prompt building are written by hand, with no LangChain and no vector database. An eval in English, Catalan and Spanish gates every deploy: right passage cited, unanswerable questions refused, prompt injection rejected. It runs on free tiers for €0.

`Python` `NumPy` `TypeScript` `Cloudflare Workers AI` `GitHub Actions`

**[Live demo](https://yoyito3d1.github.io/rag-portfolio/)**

</td>
<td width="50%" valign="top">

### [Self-driving car](https://github.com/Yoyito3D1/self-driving-car)

A car that teaches itself to drive through traffic: a small neural network evolved by a genetic algorithm, in vanilla JavaScript with zero dependencies.

The tutorial gets a car moving. Most of my work went into making the learning reliable and measurable: seeded tracks, elitism enforced by tests, a headless trainer and a benchmark of 50 tracks training never sees. The demo brain clears 50/50 of them on straight roads and 49/50 on curves. Every design choice is backed by a table of runs in the README.

`JavaScript` `Canvas` `Node test runner` `GitHub Actions`

**[Live demo](https://yoyito3d1.github.io/self-driving-car/)**

</td>
</tr>
<tr>
<td align="center"><a href="https://yoyito3d1.github.io/rag-portfolio/"><img src="https://raw.githubusercontent.com/Yoyito3D1/rag-portfolio/main/docs/demo.png" height="340" alt="RAG demo answering a question with citations and a 2-D map of retrieved passages"></a></td>
<td align="center"><a href="https://yoyito3d1.github.io/self-driving-car/"><img src="https://raw.githubusercontent.com/Yoyito3D1/self-driving-car/main/docs/media/training.gif" height="340" alt="Cars training through traffic while the network panel shows the leading car's brain"></a></td>
</tr>
</table>

### Now building: App Signos

A free app for learning Spanish Sign Language (LSE) vocabulary, installable on any phone, for people who study LSE or have a Deaf person in their life. It's my biggest side project; the repo stays private until the beta.

- **Over 560 signs** in short lessons, using openly licensed videos from ARASAAC that Deaf signers recorded, plus a searchable dictionary whose pages are generated ahead of time.
- **Spaced repetition (FSRS)**, streaks and achievements that motivate without punishing. A mirror mode uses the front camera so you can practise signing yourself.
- **Learning together with no server:** share a word list, your progress or a one-minute challenge as a link, or play a pass-the-phone guessing game with your family. No accounts, and progress stays in the browser.
- **On-device hand tracking** (MediaPipe in a web worker, 21 points per hand). It's the base for fingerspelling practice after the beta.
- Accessible from the start: works without sound, and has a low-vision mode with full-screen videos and higher contrast. Catalan and Spanish interface.
- Shipped like a product: a public test version, an Android build with Capacitor, every change tracked as a GitHub issue, and Playwright end-to-end tests on Chromium and WebKit that must pass before every deploy.

`SvelteKit` `Svelte 5` `TypeScript` `IndexedDB` `MediaPipe` `Cloudflare` `Playwright`

Also built:

- **[PDF Watermark Remover](https://github.com/Yoyito3D1/PDF-Watermark-Remover)**: turns each page into an image, whitens the pale watermark pixels and rebuilds a clean PDF. It grew out of my final-year project on AI watermark removal. `Python` `NumPy` `Pillow`

---

## Experience

**Parrot Partners** · Junior Growth Specialist · Aug 2025 – present · Tarragona (hybrid)
A growth agency working with SaaS, travel and health brands in several countries.

- **Clinic data → CRM → ad platforms.** For a chain of dental clinics, a Cloudflare Worker syncs patients and visits from their practice software every night, matches them to CRM leads and sends each conversion to Meta and Google once per person. New logic ships behind a switch and runs in shadow mode for a night before going live. The same data feeds the client's dashboard and monthly KPIs.
- **WhatsApp and Instagram bots** for the same chain: out-of-hours lead intake and 48 h / 24 h visit confirmations, live in the CRM. I also wrote the architecture for the next step, an LLM conversational bot.
- **Gym booking-system integrations** for a group of three gyms: automatic direct-debit (SEPA) assignment, a daily sync of new memberships into Google Sheets and the email tool with Slack alerts when something is missed, and lead routing so each centre's WhatsApp gets its own first message.
- **Weekly reports written by AI agents.** Two scheduled Claude runs pull Google Ads, LinkedIn and the client's tracker and draft a health insurer's executive summary. The runbook has one rule above the rest: never invent a number. I review and send.
- **Server-side tracking** for a beauty salon: bookings and payments from their POS sent to the Meta Conversions API through n8n.
- Day to day, campaign work on Google, Bing, Meta and LinkedIn for international clients, including Black Friday for a vacation-rental SaaS across several countries.

**Tennis Park Tarragona** · Tennis and padel camp instructor · 2018 – 2020

---

## University projects

Computer Science at Universitat Rovira i Virgili. The ones worth a look:

- [Distributed weather processing](https://github.com/Yoyito3D1/SD-P1-Distributed-Weather-Data-Processing-System) and a [sharded key-value store](https://github.com/Yoyito3D1/SD-P2-Distributed-Sharded-Database-System) with replication and fault tolerance · `Python` `gRPC` `RabbitMQ` `Redis`
- [Patinfly](https://github.com/Yoyito3D1/ASM34-Patinfly), an Android rental app built with Clean Architecture · `Kotlin` `Jetpack Compose` `Room` `Retrofit`
- [Neural network classifier](https://github.com/Yoyito3D1/AI-P3-Neural-Networks) on clinical data, improved step by step · `Python` `Jupyter`
- [GARLIC OS](https://github.com/Yoyito3D1/ESO_GarlicOS), a small multitasking OS for the Nintendo DS · `C` `ARM`
- [Actor system with decorators and proxies](https://github.com/Yoyito3D1/TAP-Actor-System-with-Decorators-and-Proxies) · `Java`

---

## Stack

**Daily:** TypeScript · JavaScript · Node.js · Python · SQL · Cloudflare Workers (D1, Pages) · GitHub Actions · Playwright
**AI:** LLM APIs and agents (Claude, Workers AI) · RAG · embeddings · evals
**Web:** React · SvelteKit · REST APIs
**Data:** PostgreSQL · MySQL · SQLite · Redis · pandas · NumPy
**Automation:** n8n · Make · webhooks · Meta CAPI · CRM and booking-system APIs
**Also:** Docker · Linux · Java · Kotlin · C

---

## Elsewhere

- Cisco CyberOps Associate · Cambridge B2 First
- Hackathons: AI (URV × T-Systems, 2026), cybersecurity (Stronghold PI, 2025), entrepreneurship (FURV–URV Emprèn, 2025)
- Class representative for five years and a mentor to first-year students at Code URV
- Catalan and Spanish (native), English (professional), some German
