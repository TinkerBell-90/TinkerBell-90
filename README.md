<div align="center">

# Hey, I'm Jordan 👋

**AI engineer and full-stack developer, based in France**

<sub>NestJS · React Native · ML pipelines · autonomous agents</sub>

<p>
  <a href="https://jordan-s.org"><img src="https://img.shields.io/badge/Portfolio-jordan--s.org-f0a83a?style=flat-square" alt="Portfolio" /></a>
  <a href="mailto:contact@jordan-s.org"><img src="https://img.shields.io/badge/Email-contact%40jordan--s.org-555555?style=flat-square" alt="Email" /></a>
  <a href="https://fr.linkedin.com/in/jordan-serafini-63b9b2177"><img src="https://img.shields.io/badge/LinkedIn-Jordan%20Serafini-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

</div>

Most of my time goes into NestJS backends, React Native apps and, more and more, ML pipelines. In 2026 I finished a level 7 programme (French RNCP framework, equivalent to master's level) in AI and machine learning, the Machine Learning Engineer track at Liora (ex DataScientest), with a Mines Paris - PSL Executive Education certificate, on top of a Concepteur Développeur d'Applications title (RNCP 6).

Most of my production work (ERP integrations, internal data platform, mobile apps) lives in private repos for clients or my employer, so the public side here is mostly side projects and school work. Happy to walk through the private architecture in a call.

## AURA: a personal AI orchestrator that works while I don't

<div align="center">

[![aura-core](https://img.shields.io/badge/open_source-aura--core-2ea44f?style=for-the-badge)](https://github.com/TinkerBell-90/aura-core)
[![aura-android](https://img.shields.io/badge/open_source-aura--android-2ea44f?style=for-the-badge)](https://github.com/TinkerBell-90/aura-android)
[![case studies](https://img.shields.io/badge/read-the_case_studies-0A66C2?style=for-the-badge)](https://github.com/TinkerBell-90/aura-core/tree/main/docs)

</div>

AURA is the project I learn the most from: an orchestrator that runs on my own Linux machine, reaches me on my phone, watch and desktop, keeps my notes current, and does work overnight under a review gate. Most of it is private. Two parts are public, and the rest is documented as honest case studies with measured numbers, failures included.

```mermaid
flowchart LR
  subgraph Clients
    A[Android app]
    B[Wear OS watch]
    C[Desktop mascot]
  end
  Clients --> S[Bridge server]
  S --> O[Orchestrator]
  subgraph Brain
    O --> H["Scheduler<br/>one markdown task file"]
    O --> M["Hybrid memory<br/>BM25 + vectors"]
    O --> N["Night loop<br/>review before merge"]
    O --> P["Proactive signals"]
  end
  M --> V[Notes vault]
  N --> V
```

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔔 Proactive, and able to stop</h4>
      It speaks first, then learns from what I ignore or reject.<br/><br/>
      <sub>133 suggestions in 30 days, 40 turned into tasks, 11 dismissed without becoming one.</sub><br/>
      <a href="https://github.com/TinkerBell-90/aura-core/blob/main/docs/proactive.md">Read the case study</a>
    </td>
    <td width="50%" valign="top">
      <h4>🌙 Night loop with mandatory review</h4>
      Autonomous sessions overnight. A model-free gate (parse and dry-run merge) decides what lands.<br/><br/>
      <sub>146 missions over 29 nights, 54 % with an effect someone else verified, 1 revert.</sub><br/>
      <a href="https://github.com/TinkerBell-90/aura-core/blob/main/docs/night-loop.md">Read the case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📓 A vault Claude keeps current</h4>
      Markdown notes with generated sections that scripts and sessions rewrite instead of piling up.<br/><br/>
      <sub>5,304 notes, 0 findings in 584 checked claims.</sub><br/>
      <a href="https://github.com/TinkerBell-90/aura-core/blob/main/docs/vault.md">Read the case study</a>
    </td>
    <td width="50%" valign="top">
      <h4>📱 Phone, watch and desktop mascot</h4>
      Three clients on one server: notifications, phone actions, chat, a mascot that talks first.<br/><br/>
      <sub>About 23k lines of Kotlin, 548 unit tests across the phone and watch apps.</sub><br/>
      <a href="https://github.com/TinkerBell-90/aura-core/blob/main/docs/mobile-and-mascot.md">Read the case study</a>
    </td>
  </tr>
</table>

### Open source parts

| Repo | What it is | Verified |
|---|---|---|
| [**aura-core**](https://github.com/TinkerBell-90/aura-core) | Hybrid memory (SQLite + sqlite-vec + FTS5, RRF fusion), a retrieval benchmark (recall@3, MRR) and a markdown-driven scheduler | 147 tests pass in a fresh venv |
| [**aura-android**](https://github.com/TinkerBell-90/aura-android) | Phone app (Expo + a Kotlin native module) and Wear OS app. The backend is not included | Watch: 124 Kotlin tests pass. Phone module: 424 tests counted, the last full run (260 tests, 2026-10-05) passed |

<details>
<summary><b>What did not work (and what I am doing about it)</b></summary>

<br/>

- The error-fixing mission was the most frequent one in September (87 of 218 runs) and had no verified effect. Over the last 30 days it ran 6 times out of 146, still with none.
- The scheduler was down for about 32 hours in September, with no alert. It is now watched by something outside it.
- The review gate checks syntax and merge conflicts, not meaning.
- The overnight loop costs real money, so in October I set out to cut that cost and make each mission count. On the same measure, the median night went from 13.7 to 7.7 USD and the cost per verified effect from 4.96 to 2.25 USD (list-price equivalent, not an invoice). I have not isolated what did it. Since 11 December the context a session starts with is half as big (88k to 44k tokens), the model is picked by type of task, and a local model takes over when the usage limit cuts a session. That is too recent to show in the figures.

</details>

<sub>All figures: my private instance, measured on 2026-12-14 over the previous 30 days (code and test counts: whole repositories, same day). Sources and caveats are in the case studies, which keep the October figures and carry a dated update note.</sub>

## Work: connecting an ERP, a phone system and a ticketing tool

At SLI (an IT services company in Annecy: equipment, networks and telephony first, then custom development and EBP software; permanent contract since September 2026) most of my work is making systems talk that were never designed to. Everything below is private code for my employer, so these are diagrams and **fictional examples**, no real data. They show what each piece does and how it works.

### 1. Two-way sync with a closed ERP

EBP has no public API. The app writes to it by generating strict import files and driving the ERP's own importer, and reads back only what changed.

```mermaid
sequenceDiagram
  participant App
  participant Q as Retry queue
  participant L as Local sync service
  participant E as EBP (ERP)
  App->>Q: create intervention (async, never blocks the user)
  Q->>L: strict CSV file
  L->>E: run the ERP importer
  E-->>L: result
  L-->>App: callback, then targeted re-read
  E-->>App: later: incremental pull of what changed
```

```text
fictional example
intervention INT-0142 · create    -> file generated -> ERP import ok (3 s)
customer CLI-0087    · update    -> import refused, attempt 2/6, retry in 2 min
```

### 2. Phone system (3CX) to ticket

The call log is mirrored into the app. One call is often several segments (transfer, ring group, voicemail), merged at read time. A voicemail that picks up is a missed call, not an answered one: the stats are wrong until you model that.

```mermaid
flowchart LR
  A[Call, several segments] --> B[Merge at read time]
  B --> C[Local transcription<br/>faster-whisper, no API cost]
  C --> D[AI summary]
  D --> E[Suggested ticket]
```

```text
fictional example
14:02 · inbound · 4 min 12 · answered by a technician
Summary:    the network printer in office 2 has been offline since this morning
Suggestion: ticket "Printer offline", Technical queue
```

### 3. Ticketing tool connector (NinjaOne)

Create a ticket from a call, log time and notes with the right permissions, find similar past tickets with embeddings, and get a summary adapted to the role (technician, sales, management). One trap worth knowing: a queue is a view on tags, not a field, so a wrong tag creates a ticket that shows up nowhere, with no error. So the connector re-reads after every write.

```text
fictional example
new ticket "Printer offline" -> Technical queue
re-read: ticket is visible in the queue
3 close tickets found (similarity 0.91, 0.87, 0.84)
```

### 4. Analytics and ML on the ERP data

```mermaid
flowchart LR
  ERP[(ERP)] --> R[Raw] --> C[Clean] --> M[Metrics]
  M --> ML[Models<br/>served by a separate FastAPI service]
  M --> D[Dashboards]
  ML --> D
```

Customer health scores, billing anomaly detection (Isolation Forest), revenue forecasting (Prophet) and a budget overrun model (CatBoost, R² 0.88) with SHAP so the factors are visible.

```text
fictional example
project A · overrun risk 0.72 (high)
factors: heavy discounts, hours over plan, 2 delivery delays
anomaly: duplicate invoice detected on a quote (score 0.94)
```

### 5. Offline time clock for a retail business (in development)

Designed with a client: a kiosk (5G Windows tablet, badge reader, camera for QR codes) that keeps working without internet. A punch is never edited, every correction needs a reason, and workdays are recomputed from punches, never typed in. No photos, no biometrics.

```mermaid
flowchart LR
  A[Badge or QR] --> B[Offline kiosk<br/>clock corrected]
  B --> C[Send queue]
  C --> D[Immutable punch]
  D --> E[Recomputed workday]
  E --> F[Alerts on legal thresholds]
```

```text
fictional example
06:02 arrival badge (kiosk offline, received at 08:15, clock corrected)
correction: missed departure badge, reason required, workday recomputed: 7 h 45
alert: rest between two workdays under 11 h
```

### 6. Small AI automation agents

A mailbox agent sorts four inboxes, drafts replies and sends a report twice a day. Its guardrails matter more than its features: it sends nothing, deletes nothing, leaves in the inbox anything it is unsure about, and only learns from its owner's corrections, never from a sentence slipped into an incoming email. Same spirit for WhatsApp and SMS campaigns: the design requires provable consent before anything is sent.

```text
fictional example
message 1 · supplier invoice -> filed under "Accounting" (confidence 0.93)
message 2 · confidence 0.41  -> left in the inbox
draft: "Hello, ... [to confirm: delivery date]"
```

## Some things I've built

**[Compagnon Immo](https://github.com/TinkerBell-90/Compagnon_Immo_DataScientest)** - price per m² prediction for French real estate. 5.9M listings, 101 départements, 2019-2026. Random Forest tuned with Optuna and enriched with INSEE socio-economic data, R² 0.958 / RMSE 402€ per m², SHAP for explainability and a Streamlit demo. My DataScientest capstone. I also caught and fixed a data leakage on the way (a feature with VIF 346 that was inflating the score), which is half the lesson.

**[MLOps Météo](https://github.com/TinkerBell-90/MLOps_Meteo)** - rain prediction on Australian weather data. The model is deliberately simple, the real subject is the MLOps lifecycle: reproducible training, MLflow tracking and registry, a FastAPI serving layer, DVC for data versioning, the whole thing in Docker Compose.

**Internal data platform** *(private, employer)* - the analytics and ML layer on top of our EBP ERP: medallion ETL on PostgreSQL, NestJS, Next.js dashboards and a separate FastAPI inference service. What the models predict is in [section 4 of Work](#4-analytics-and-ml-on-the-erp-data).

**EBP App** *(private, employer)* - the ERP suite our field technicians use daily: NestJS 11 API (75 modules, about 980 endpoints), Next.js back-office, Expo mobile app with offline-first sync on WatermelonDB. The EBP and NinjaOne integrations are in [the Work section](#work-connecting-an-erp-a-phone-system-and-a-ticketing-tool).

**SportPoint** *(private)* - a sports coaching and community app. Microservices on NestJS behind an API gateway (auth, coaching, spots, chat, notifications), PostgreSQL/Prisma, and a React Native / Expo app. Where I practice splitting a monolith mindset into services.

**AURA** *(partly open source)* - my personal AI orchestrator. See [the section above](#aura-a-personal-ai-orchestrator-that-works-while-i-dont), with [aura-core](https://github.com/TinkerBell-90/aura-core) and [aura-android](https://github.com/TinkerBell-90/aura-android) public.

**[Vélib DPM](https://github.com/TinkerBell-90/Velib_DataScientest)** - a data product management case study on the Paris bike-share: personas, KPI framework, 12-month roadmap, MVP design. No ML here, it's the product side of data.

## Stack

TypeScript and Python, mostly.

NestJS, FastAPI, Next.js, React Native / Expo, PostgreSQL, MSSQL, Redis, Docker, plenty of Linux.

ML side: scikit-learn, CatBoost / XGBoost, MLflow, plus the agentic stuff (RAG, sqlite-vec and pgvector, MCP).

## Contact

The fastest way is [jordan-s.org](https://jordan-s.org) or contact@jordan-s.org - CV available in [French](https://jordan-s.org/CV-Jordan-Serafini.pdf) and [English](https://jordan-s.org/CV-Jordan-Serafini-EN.pdf). Also on [LinkedIn](https://fr.linkedin.com/in/jordan-serafini-63b9b2177).
