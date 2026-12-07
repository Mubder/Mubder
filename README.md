<div align="center">

# Mubder Alfaris

**Founder of [KazmaAI](https://kazma.ai) · I build AI products that treat English and Arabic as equals, and agents that ask before they act.**

<a href="https://kazma.ai"><img src="https://img.shields.io/badge/Website-kazma.ai-06B6D4?style=flat-square" alt="Website: kazma.ai"></a>
<a href="https://x.com/KazmaAI"><img src="https://img.shields.io/badge/X-@KazmaAI-000000?style=flat-square&logo=x&logoColor=white" alt="@KazmaAI on X"></a>
<a href="https://x.com/b_alfaris"><img src="https://img.shields.io/badge/X-@b__alfaris%20(personal)-000000?style=flat-square&logo=x&logoColor=white" alt="@b_alfaris on X (personal)"></a>
<a href="mailto:admin@kazma.ai"><img src="https://img.shields.io/badge/Email-admin@kazma.ai-6366F1?style=flat-square" alt="Email: admin@kazma.ai"></a>

</div>

---

## What I work on

I build AI products for people and businesses in the Gulf and beyond, bilingual by design: English and Arabic as equal first-class citizens, with Gulf and Kuwaiti dialect handling, right-to-left interfaces, Arabic OCR and Arabic voice.

I care most about the parts that decide whether AI can be trusted in daily use: approval before anything risky runs, memory you can inspect and correct, evidence over claims, and systems that verify outcomes instead of reporting activity.

Kazma publishes prompt-injection results on a public benchmark, including results that don't flatter it, and keeps a dated list of known weaknesses. My work spans open-source and private products across agents, commerce, fitness, company operations, personal security, and local search.

## Projects

---

### [Kazma](https://github.com/Mubder/kazma) — the flagship self-hosted AI agent platform

*Open source (MIT) · v0.22.0 · 38,831 tests · English + Arabic as equals*

Kazma is a self-hosted agent that remembers you, reads voice notes, images and documents, researches, writes, codes, runs workflows, and asks before risky actions. One agent serves web, terminal, CLI, editor, WhatsApp, Telegram, Discord, Slack, and related messaging surfaces. It can use any model, including local models through Ollama or LM Studio; your chats, memory, and infrastructure stay under your control.

**Around the agent:**

- **Web IDE** for working in repositories;
- **X Studio** for composing, scheduling, and managing X posts through the official API;
- **Knowledge Base** grounded in your documents and sources;
- **Deep Research**, a multi-source pipeline that produces full research papers, not quick search answers;
- **Mail, calendar, and reminders** across Gmail, Outlook, and IMAP, returned to the chat you asked from;
- **Long-term memory** you can inspect, correct, export, and forget;
- **Human approval** before writing files, running commands, sending messages, posting, or other risky effects;
- **Measured security**: public prompt-injection results, known weaknesses, OpenSSF Best Practices, signed releases, and a live install.

**Recently in Kazma:** long tasks no longer look dead while tools or models run; heartbeats are bounded by call deadlines; multi-part requests no longer stop after one research phase; multi-step research-then-document flows run in order; single deep-research requests start in background; sensitive output masking and model details keep improving.

<a href="https://github.com/Mubder/kazma"><img src="https://raw.githubusercontent.com/Mubder/kazma/main/docs/screenshots/chat-en.png" alt="Kazma's chat: an answer with the memory it used and the steps it took" width="100%"></a>

**Get started:** [Install](https://github.com/Mubder/kazma#quick-start) · [Documentation](https://kazma.ai/docs/) · [Security results](https://kazma.ai/docs/security/prompt-injection/)

**Tech:** `Python` · `LangGraph` · `FastAPI` · `PostgreSQL` · `SQLite` · `Textual` · `Alpine.js` · `MCP` · `pgvector` · `sqlite-vec`

---

### ShipX — one AI layer for a merchant's whole business

*Private · Kuwaiti commerce intelligence · active development*

ShipX is a unified commerce intelligence platform for merchants: one AI layer over WhatsApp, Instagram, web, and email, with one omnichannel inbox, one synced catalog, and business operations in text or Arabic voice notes.

**What it covers:**

- Catalog browsing, product QA, recommendations, ordering, cart, checkout, payments, inventory, tracking, returns and refunds, loyalty, promotions, subscriptions, order recovery, analytics, live operations, and merchant settings;
- Orders, payments, returns, customer conversations, catalog sync, and customer service across channels;
- **Arabic Khaleeji**, English, Arabic voice, image handling, and bilingual customer service;
- **Self-confirming delivery:** courier accepted/picked up; re-offer to next available courier when a driver refuses or is busy;
- **Real-time fraud screening:** velocity spikes, unusual-hour bursts, abusive ordering, cost spikes, and other risky orders are sent to human review instead of dispatch;
- Courier dispatch, ETA, notifications, merchant analytics, tenant isolation, RBAC, webhook verification, money integrity, and security hardening.

**Recently in ShipX:** dashboard and courier analytics localization, customer counts by ID, courier names, 30-item bilingual catalog, grounded responses, scope guard, confidence gate, local/free AI options, and security/tenant remediation.

**Kuwait-first, GCC-ready, global-ready.** Active development; real courier integration and remaining multi-tenancy work continue.

**Tech:** `FastAPI` · `SQLAlchemy` · `PostgreSQL 16` · `pgvector` · `Redis` · `NVIDIA NIM` · `NeMo RAG` · `RAPIDS` · `Morpheus` · `WhatsApp Business API` · `Instagram` · `SendGrid` · `Stripe` · `Docker`

---

### HypertFit — AI-coached fitness platform for Gulf athletes and coaches

*Private · v1.1.0 · Arabic + English · Kuwait-focused*

HypertFit is an AI-coached fitness platform for trainees, coaches, store owners, gym operators, and founders. Athletes train and eat to a plan their coach sets; coaches run rosters; approved stores and diet/restaurant partners sell into the marketplace. It is serious scope, not a full consumer Hevy + MyFitnessPal + Whoop clone.

**Core experience:**

- Coach-assigned dated programs, today's workout, rest days, exercise history, progress, and form-review clips;
- Nutrition plans, food diary, meal check-ins, barcode scanning, macros, hydration, and reminders;
- AI Coach with role-filtered tools, confirmation gates, injury safeguards, quotas, chat, acting, swapping exercises, logging support, and recommendations;
- Founder, Coach, Trainee, Store Owner roles; multi-gym tenancy; roster acceptance; marketplace stores/products/categories; checkout handoff to shop WhatsApp; no payment taken in the marketplace;
- Marketplace categories include supplements, training tools, diet restaurants, and stores; currency is KWD in the current Kuwait-focused repo;
- Web app, Expo iOS + Android app, web check-ins, phone check-ins, showcase flows, EN/AR content, RTL, digits, themes, and profiles.

**Recently in HypertFit:** EN/AR showcase across tabs/profiles/themes, check-in rule fixes, Western digit rendering, phone layout fixes, media playback fixes, localization corrections, and security/runtime hardening.

**Tech:** `Vite` · `React 19` · `Expo SDK 57` · `React Native` · `Fastify 5` · `MongoDB` · `Node` · `TypeScript` · `Tailwind` · `Capacitor` (internal only)

---

### KCA — Knowledge Capital Atlas

*Private · before Beta · ATLAS company workspace · bilingual Arabic + English*

KCA is an AI operating system for companies, not just a task tracker. Knowledge Capital Atlas, branded **ATLAS**, turns daily work into verified institutional progress. The principle is **evidence outranks opinion**: activity is not achievement; completion requires submitted, reviewed, approved deliverables.

**Core systems:**

1. **Genesis** — multi-agent feasibility analysis, risk, finance, legal, planning, scoring, roadmap, verdict;
2. **OS** — employee workspaces, sub-agents, tasks, work items, reminders, meetings, calendar, mailbox, documents, institutional memory, follow-up;
3. **Guardian** — scheduled and on-demand risk monitoring, bilingual alerts, exception escalation, compliance, recommendations;
4. **Network** — company knowledge graph, relationships, partnerships, investors, suppliers, competitors, org analysis;
5. **Evolution** — multi-year growth, scenarios, strategy, recommendations;
6. **ATLAS executive intelligence** — evidence retrieval, context building, decision memory, audit, verified progress, warning ladder, human-in-the-loop approval, kill switches.

Employees get a workspace and sub-agent that turns conversations into tasks, tracks progress, nudges, guides, and verifies done by evidence. Admins get operational management; founders see verified completions, escalated exceptions, risks, bottlenecks, stalled work, overdue items, and noise reduced to what matters. Founder / admin / employee roles, scoped permissions, compartments, information barrier, audit logs, suspension, and server-side RBAC are built in.

**Recently in KCA:** remaining Arabic UI translated across company, graph, decisions, meetings; Arabic names on tasks; bilingual titles in briefs; Arabic + English top bar; phone menu; typography and layout; solid app shell.

**Tech:** `FastAPI` · `Python 3.12` · `Next.js 15` · `React 19` · `SQLite` · `PostgreSQL` · `pgvector` · `Neo4j` · `Qdrant` · `APScheduler`

---

### [IndexArc](https://github.com/Mubder/IndexArc) — portable local vault + AI assistant

*Open source (GPL-3.0-only) · v2.1.0 · local-first · zero telemetry*

IndexArc is a portable, ultra-secure personal vault and AI intelligence suite for developers, engineers, operators, and power users. It stores, organizes, queries, and refines API keys, tokens, secrets, environment variables, shell commands, notes, applications, and private knowledge.

**Security and portability:**

- **Local vault data**; no telemetry, analytics, or crash upload; cloud AI only when the user configures and consents to a provider;
- **AES-256-GCM**, **Argon2id**, master-password protection, encrypted storage, failed-unlock throttling, automatic backups, emergency snapshots, secret expiry, rotation reminders, recovery key, integrity checks, and redacted diagnostics;
- Portable app folder; `data/` + `config/`; USB-friendly; no admin required; optional `INDEXARC_ROOT`;
- **Applications**, each with keys, notes, commands, and per-environment secrets: Production, Staging, Development, or custom; `.env` paste/copy; masked values; encrypted export; safe unrelated secrets;
- **Scratchpad**: rich/source editing, copy blocks/all, spell checking, custom dictionary, AI rephrase/proofread, ghost-text predictions, application-aware notes, commands, history/compare; Arabic + English;
- **Ask**: bilingual hybrid search, BM25 keyword matching, vector similarity, AI-summarized answers, vault references;
- **Ingestion**: `.env`, `.txt`, `.json`, `.docx`, `.pdf`, `.xlsx`, source code, folder scan, live watched folders; multi-extract; review; duplicate finder;
- **Imports/exports**: `.env`, Bitwarden JSON, 1Password, generic CSV, KeePass XML, IndexArc exports, encrypted `.iaexport`, plain `.env` with warning;
- **CLI**: `indexarc get`, `indexarc env`, `indexarc run -- cmd`, `--app`, `--env`; read-only secret tokens;
- **AI**: Ollama local/offline, Ollama embeddings, cloud providers, heuristic no-AI mode; cloud providers receive processed content only when configured;
- **Desktop + web**: Electron, TypeScript, React, Vite, Express, SQLite, Rust `vault-core`; Windows, macOS, Linux; Windows portable + installer; CLI standalone.

**Current checkout includes unreleased work** in `CHANGELOG.md`, including encrypted SQLite per-row storage, applications/environments, standalone CLI, copy controls, expiry/rotation, backups, and hardening. Package version in `package.json` is `2.1.0`.

---

### Wenah (askwenah) — Kuwait shop and service discovery

*Private · work in progress · repo `KazmaAI/askwenah` · TypeScript monorepo*

**Wenah / وينه**, repo **askwenah**, is a chat agent that tells people where to find a product or service. It returns the **three best nearby shops**, with contact details, directions, shop cards, maps, contact links, prices/availability when known, and location-aware ranking. User feedback keeps listings fresh. The agent never invents shops, numbers, hours, phones, links, addresses, or results; shop cards and maps are built by code from verified `ShopSearch` results.

**Product scope:**

- Kuwait shop discovery; product or service; area/location; open-now, delivery, wholesale, retail; category; price/distance/trust/freshness/relevance ranking;
- Arabic + English; RTL; Arabizi handling; mixed-language text; additional fixed-text languages; Arabic + English dashboard; Arabizi is answered in Arabic script;
- **Channels:** web chat, Telegram, WhatsApp, Instagram, Messenger, X; webhooks; simulator; human takeover; rate limiting; abuse protection;
- **Listings:** shops, branches, products, categories, synonyms, hours, map pins, verification, provenance, reports, trust, duplicate detection, corrections, unanswered searches, fix-missing-data, catalogue CSV, owner onboarding, shop claiming;
- **Owner dashboard:** shop profile, branches, catalogue, reports, analytics, team, roles, offers; admin dashboard: listings, verification, categories, imports, reports, conversations, audit log, feature flags, billing/flags, system controls;
- **Search:** vector + keyword + fuzzy + category + name matching; reciprocal rank fusion; normalization; Kuwait areas; embeddings; reindexing; evaluation; sponsored slot scaffolding;
- **Architecture:** modular monorepo; Hono API; BullMQ worker; Next.js dashboard; PostgreSQL + PostGIS + pgvector + pg_trgm; Redis; Drizzle; Better Auth; event outbox; feature flags; audit; i18n; `@app/*` packages; `pnpm` + Turborepo.

**Recently in askwenah:** admin audit log; feature flags; monetisation scaffolding; owner analytics/reports; shop-page maps; embeddable widget; public website; search lexicon; importer; conversation tools; brand assets; idle-connection fix. Monetisation uses a mock payment provider and `billing.enforce` is off; real payment provider, production setup, public-launch data verification, and remaining checks are not complete.

**Current status:** core agent, real search, listings, verification, Telegram, web, owner/admin dashboards, reports, and search tools work locally; other channels need provider accounts; docs track verified vs unverified; not public-launch ready.

## Toolbox

| Area | Tools |
|---|---|
| Languages | Python · TypeScript · JavaScript · SQL · PowerShell · Bash · Rust |
| AI and agents | LangGraph · MCP · OpenAI · Anthropic · Gemini · DeepSeek · Ollama · LM Studio · NVIDIA NIM · provider-agnostic LLMs |
| Data and memory | PostgreSQL · PostGIS · SQLite (WAL, FTS5, per-row encryption) · sqlite-vec · pgvector · pg_trgm · Neo4j · Qdrant · Redis · MongoDB |
| Backend and ops | FastAPI · Fastify · Hono · asyncio · Docker · restic · Cloudflare · Alembic · BullMQ · scheduled jobs |
| Interfaces | Alpine.js · Textual · Next.js · React · Expo · Electron · Web IDE · Telegram / Discord / Slack · WhatsApp · Instagram · X |
| Release | GitHub Actions · signed releases · portable builds · CLI · tests · security scanning |

## Contact

Pilots, partnerships and collaboration: [admin@kazma.ai](mailto:admin@kazma.ai).

On X: [@KazmaAI](https://x.com/KazmaAI) for Kazma, [@b_alfaris](https://x.com/b_alfaris) personally.

Security reports for Kazma: [private advisory](https://github.com/Mubder/kazma/security/advisories/new).
