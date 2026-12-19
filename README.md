<div align="center">

<img src="./docs/images/01-landing.jpg" alt="DRISHTI Landing Page — Control Room Entry with Role-Based Access" width="100%" />

# DRISHTI

**Turn fragmented case records into connected, actionable intelligence.**

An end-to-end, AI-powered platform for crime analytics, spatial profiling, syndicate network discovery, surveillance monitoring, and structured investigation workflows — built with three dedicated role-based workspaces.

<p>
  <img src="https://img.shields.io/badge/Next.js-App%20Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=0B1220" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-JS-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/D3.js-Graphs-F9A03C?style=for-the-badge&logo=d3dotjs&logoColor=0B1220" alt="D3.js" />
  <img src="https://img.shields.io/badge/Serverless-Cloud_Ready-14B8A6?style=for-the-badge&logo=serverless&logoColor=white" alt="Serverless" />
  <a href="https://slate-source-shqeshnc.onslate.in"><img src="https://img.shields.io/badge/Live_Demo-Open_App-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo" /></a>
</p>

<p>
  <a href="https://slate-source-shqeshnc.onslate.in"><strong>🚀 Live Demo</strong></a> •
  <a href="#-the-problem--solution">Problem &amp; Solution</a> •
  <a href="#-live-application-screenshots">Screenshots</a> •
  <a href="#-end-to-end-pipeline">Pipeline</a> •
  <a href="#-role-based-workspaces">Workspaces</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-api-reference">API</a> •
  <a href="#-getting-started">Setup</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

## 🎯 Overview

**DRISHTI** is a full-stack intelligence and investigation platform designed to unify how **field officers**, **crime analysts**, and **command supervisors** work with case data.

Instead of treating incident reports as static digital paperwork trapped inside separate station silos, DRISHTI links cases, vehicles, associates, locations, and legal workflows inside one responsive web application — complete with conversational AI, voice interaction, 2D/3D spatial maps, interactive investigation walls, suspect rosters, surveillance feeds, and structured legal dossier generation.

---

## ⚡ The Problem & Solution

Traditional record-keeping systems are built to **store** reports, not **reason** over them.

| Challenge | Traditional Case Systems | DRISHTI |
| :--- | :--- | :--- |
| **Cross-Station Visibility** | Reports stay locked inside individual stations; repeat patterns across districts are missed. | Automatically correlates cases, entities, and patterns across jurisdictions. |
| **Search & Discovery** | Keyword-only search fails when similar crimes are worded differently. | Semantic & vector-based *modus operandi* (MO) matching links cases by method, tools, timing, and target. |
| **Network Investigation** | Manual phone calls and spreadsheets to connect suspects, vehicles, and handlers. | Interactive investigation wall, syndicate cards, nexus matrix, and D3 network graphs expose multi-hop links in one view. |
| **Spatial Targeting** | Static pin maps with no prioritization or geographic anchor modeling. | Dynamic 2D/3D hotspot heatmaps, 24×7 temporal matrices, and Rossmo geographic profiling. |
| **Surveillance Continuity** | Dead video tiles and disconnected vehicle sightings. | Multi-stream camera command wall with fallback resilience plus ANPR geo-trail reconstruction. |
| **Approvals & Evidence** | Slow paper approvals and inconsistent legal citations. | Digital sanctions/warrant clearance queues and structured, printable court dossier generation. |
| **Field Usability** | Desktop-heavy forms slow down officers on duty. | Browser-based, mobile-friendly interface with voice co-pilot and multilingual support. |

---

## 🖥️ Live Application Screenshots

All screenshots below are captured directly from the working DRISHTI web application.

### 1. Command Console Overview (`/dashboard`)
Real-time operational overview featuring urgent corridor alerts, active warrants, ANPR node status, monthly resolution KPIs, recent incident archive, and the floating voice orb.

<img src="./docs/images/02-overview.jpg" alt="DRISHTI Field Operations Overview Dashboard" width="100%" />

---

### 2. Spatial Intelligence & Live Surveillance

| 2D / 3D Live Crime Map (`/dashboard/map`) | CCTV & ANPR Surveillance Command (`/dashboard/surveillance`) |
| :---: | :---: |
| <img src="./docs/images/03-crime-map.jpg" alt="Live 2D and 3D Crime Hotspot Map" width="100%" /> | <img src="./docs/images/07-surveillance.jpg" alt="CCTV and ANPR Surveillance Command Wall" width="100%" /> |
| Interactive hotspot map with `3D` / `2D` toggle, corridor tracking, and live risk cluster indicators. | Multi-stream camera grid with filters for **All Feeds**, **Online Only**, **ANPR Readers**, and **Face AI Sensors**. |

---

### 3. Syndicate Investigation Wall & Evidence Board (`/dashboard/network`)

| Syndicate Nexus & Wall View | Full Evidence & Lead Pin-Board |
| :---: | :---: |
| <img src="./docs/images/04-investigation-wall.jpg" alt="Criminal Syndicate and Gang Nexus Investigation Wall" width="100%" /> | <img src="./docs/images/05-evidence-board.jpg" alt="Interactive Evidence and Field Lead Pin-Board" width="100%" /> |
| Switch between **Investigation Wall**, **Syndicate Cards**, **Nexus Matrix**, and **Predictive Routes**. | Consolidates suspect cards, facial matches, toll hits, seized evidence logs, and officer-pinned field leads. |

---

### 4. Suspect Roster & Live Intelligence Feed

| Suspects & Persons of Interest (`/dashboard/suspect`) | Live Crime Intelligence Feed (`/dashboard/news`) |
| :---: | :---: |
| <img src="./docs/images/06-suspect-roster.jpg" alt="Suspects and Persons of Interest Roster" width="100%" /> | <img src="./docs/images/08-live-news.jpg" alt="Live Crime Intelligence News Feed" width="100%" /> |
| Filterable watchlist with recidivism scores, tracking coverage gauge, and live ANPR intercept alerts. | Real-time aggregated law enforcement news stream with regional filtering and instant refresh. |

---

## 🔄 End-to-End Pipeline

```mermaid
flowchart LR
    subgraph S1["1. INGEST"]
        A1["Case Reports & FIRs"]
        A2["ANPR & Camera Alerts"]
        A3["CDR & Toll Telemetry"]
        A4["Voice & OCR Intake"]
    end

    subgraph S2["2. UNDERSTAND"]
        B1["NLP & Entity Extraction"]
        B2["MO Vector Encoding"]
        B3["Deduplication & Schema Check"]
    end

    subgraph S3["3. CONNECT"]
        C1["Syndicate Network & Wall"]
        C2["3D Density & Rossmo Profiler"]
        C3["Series Matching & Alerts"]
    end

    subgraph S4["4. ACT"]
        D1["Digital Sanctions Queue"]
        D2["Patrol & Fleet Dispatch"]
        D3["Court-Ready Dossier"]
    end

    S1 --> S2 --> S3 --> S4
```

---

## 👥 Role-Based Workspaces

One login, **three tailored operational interfaces** designed around real investigative responsibilities.

```mermaid
flowchart TD
    Landing["Landing Page (/)"] --> Switcher["Quick Role Switcher"]
    Switcher --> FO["Field Officer / Inspector (/dashboard)"]
    Switcher --> CA["Crime Analyst (/analyst)"]
    Switcher --> CS["Command Supervisor (/supervisor)"]

    FO --> FO1["Case Registry & Intake"]
    FO --> FO2["Maps, Network & Surveillance"]
    FO --> FO3["ANPR Geo-Trails & Voice Chat"]

    CA --> CA1["Intelligence Overview"]
    CA --> CA2["6-Engine Forensic Workbench"]
    CA --> CA3["Heatmaps, Syndicates & Watchlist"]

    CS --> CS1["Operations Command & Dispatch"]
    CS --> CS2["Sanctions & Warrants Queue"]
    CS --> CS3["Performance, Escalations & Audit"]
```

### Detailed Workspace & Route Matrix

| Role | Entry Route | Available Modules |
| :--- | :--- | :--- |
| **Field Officer / Inspector** | `/dashboard` | `/dashboard/fir` (Registry) · `/dashboard/fir/new` (New Intake) · `/dashboard/fir/panchanama` (Scene Report Drafting) · `/dashboard/fir/[...id]` (Case Detail) · `/dashboard/map` (2D/3D Map) · `/dashboard/network` (Syndicate Wall & Graph) · `/dashboard/surveillance` (Camera Wall) · `/dashboard/trail` (ANPR Geo-Trail) · `/dashboard/suspect` & `/dashboard/suspect/[slug]` (Profiles) · `/dashboard/analytics` · `/dashboard/statutes` · `/dashboard/hierarchy` · `/dashboard/logs` · `/dashboard/news` · `/dashboard/chat` |
| **Crime Analyst** | `/analyst` | `/analyst` (Intelligence Overview) · `/analyst/workbench` (6-Engine Forensic Suite) · `/analyst/heatmap` (Density Heatmap) · `/analyst/network` (Cross-Jurisdiction Syndicates) · `/analyst/patterns` (Pattern & MO Intel) · `/analyst/watchlist` (Recidivism Watchlist) · `/analyst/reports` · `/analyst/chat` |
| **Command Supervisor** | `/supervisor` | `/supervisor` (Operations Command) · `/supervisor/performance` (Officer & Station Metrics) · `/supervisor/assignment` (Case Assignment) · `/supervisor/approvals` (Sanctions & Warrants Queue) · `/supervisor/dispatch` (Patrol Fleet Map) · `/supervisor/network` (Cross-Station Network) · `/supervisor/escalations` · `/supervisor/audit` (Audit & Compliance Logs) · `/supervisor/chat` |

### Inside the 6-Engine Forensic Workbench (`/analyst/workbench`)

| # | Engine Tab | What It Does | Operational Value |
| :---: | :--- | :--- | :--- |
| **1** | **MO Linkage & Matcher** | Compares entry method, tools, target profile, time bracket, and getaway transit across historical cases. | Connects isolated cases into organized multi-location series and lets analysts link/unlink FIRs interactively. |
| **2** | **24×7 Chrono Matrix** | Renders day-of-week × hour-of-day incident intensity grids by crime category. | Highlights peak strike windows for targeted patrol allocation. |
| **3** | **Rossmo Geographic Profiler** | Applies distance-decay and buffer-zone controls over clustered incident points to estimate an anchor centroid. | Narrows wide search areas down to focused operational zones. |
| **4** | **Telemetry Multi-Sensor Fusion** | Merges ANPR sightings, crime-scene timestamps, toll logs, and cell-tower dumps into one chronological timeline. | Corroborates movement corridors and flags co-traveler aliases. |
| **5** | **ACH Hypothesis Matrix** | Evaluates competing investigative theories against diagnostic evidence using *Analysis of Competing Hypotheses*. | Reduces confirmation bias before charging or resource commitment. |
| **6** | **Court Dossier Generator** | Compiles case summaries, linked evidence, statutory sections (e.g., BNS 2023), and digital evidence certification blocks (e.g., BSA Section 63). | Produces print-ready briefs formatted for prosecutors and courts. |

---

## 🤖 Conversational Co-Pilot & Dynamic Visualization

Instead of forcing users to hunt through menus or manually pick chart types, the co-pilot routes each response through `VisualizationRouter.js`, automatically choosing the clearest visual card for the question.

```mermaid
sequenceDiagram
    actor User
    participant UI as "DrishtiOrb / DrishtiChat"
    participant API as "/api/chat & /api/drishtiVoice"
    participant Engine as "Intelligence Engine & Fallbacks"
    participant Viz as "VisualizationRouter"

    User->>UI: Speak or type investigative query
    UI->>API: Send transcript + language context
    API->>Engine: Analyze intent, entities & query records
    Engine-->>API: Structured answer + typed chart payload
    API-->>UI: Return response & follow-up prompts
    UI->>Viz: Route payload to matching card
    Viz-->>User: Render Map / Graph / Trail / Heatmap / Timeline / Chart
```

**Supported dynamic visualization components** (`nextjs/src/components/visualization/`):
`MapPinsCard` · `HeatmapCard` · `GeoTrailCard` · `NetworkGraphCard` · `TimelineCard` · `BarChartCard` · `LineChartCard`

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["Presentation Layer (Next.js App Router + React)"]
        Pages["Role Workspaces (/dashboard, /analyst, /supervisor)"]
        Components["Voice Orb, Co-Pilot, 2D/3D Maps, D3 Graphs"]
        Context["LanguageContext, Telemetry Contexts, ThemeProvider"]
    end

    subgraph Edge["API & Orchestration Layer (Next.js API Routes)"]
        AIRoutes["AI, Voice & OCR Routes"]
        CaseRoutes["Case, Search & Export Routes"]
        GeoRoutes["Spatial, Network & ANPR Routes"]
        CmdRoutes["Supervisor Command Routes"]
        Guard["fetch-with-fallback.js (Timeouts, Cache, Fallback)"]
    end

    subgraph Cloud["Cloud & Data Services (Zoho Catalyst + Local Fallbacks)"]
        Fn["Serverless Functions"]
        DB["DataStore (Records & Profiles)"]
        ML["QuickML & Zia AI / OCR"]
        FS["Stratus File Store (Attachments)"]
        Auth["Authentication & RBAC"]
        Local["Deterministic Rule Engine & Demo Datasets"]
    end

    Pages --> Components
    Context --> Pages
    Components --> Edge
    Edge --> Guard
    Guard --> Fn
    Guard --> DB
    Guard --> ML
    Guard --> FS
    Guard --> Auth
    Guard -. "On timeout / offline" .-> Local
```

---

## 🛡️ Reliability & Guardrails

Investigative tools cannot silently drop requests, duplicate records, or fabricate legal outputs. DRISHTI enforces three safeguards:

| Safeguard | Mechanism | Result |
| :--- | :--- | :--- |
| **Entity & Record Deduplication** | Normalizes case records, vehicles, and suspect links under consistent identifiers and checks for existing entries on upload (`upload-fir`). | Prevents fragmented or duplicate case cards across stations. |
| **Structured Output Grounding** | Routes AI responses and legal briefs through strict structured payloads and codified statutory reference sets. | Reduces unconstrained text generation and missing fields. |
| **Multi-Layer Fallback Resilience** | `fetch-with-fallback.js` adds request timeouts, in-memory response caching, and automatic fallback to deterministic local engines/datasets. | Screens stay usable even during upstream API or network interruptions. |

---

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Framework** | Next.js (App Router), React, TypeScript & JavaScript |
| **Styling & UI** | Tailwind CSS, Lucide Icons, Light/Dark Theme Provider |
| **Data Visualization** | D3.js (force-directed network graphs), custom chart/heatmap/timeline cards |
| **Mapping & Spatial** | Interactive 2D & 3D spatial map views (`MapView`, `MapView3D`, `TrailMapView`, `SupervisorFleetMapView`) |
| **Voice & Visual AI UX** | WebGL shader-powered orb (`react-shader-toy.jsx`, `voice-powered-orb.jsx`), Speech-to-Text & TTS utilities |
| **Backend & Serverless** | Next.js API Routes + Zoho Catalyst (Serverless Functions, DataStore, QuickML, Zia OCR/AI, Stratus File Store, Auth & RBAC) |
| **Resilience & State** | React Context providers (`LanguageContext`, telemetry contexts), cached fallback fetch wrapper |

---

## 📁 Project Structure

```text
nextjs/
├── public/                              # Static media & visual assets
└── src/
    ├── app/
    │   ├── page.tsx                     # Landing page
    │   ├── layout.js / globals.css      # Root layout & global styles
    │   ├── dashboard/                   # Field Officer / Inspector workspace
    │   ├── analyst/                     # Crime Analyst workspace & 6-engine workbench
    │   ├── supervisor/                  # Command Supervisor workspace
    │   └── api/                         # REST & serverless proxy endpoints
    ├── components/
    │   ├── DrishtiChat.jsx              # Conversational AI interface
    │   ├── DrishtiOrb.jsx               # WebGL interactive voice orb
    │   ├── DrishtiVoice.jsx             # Voice capture & playback
    │   ├── QuickRoleSwitcher.jsx        # Role switching control
    │   ├── ChronoCriminalGraph.tsx      # Temporal relationship visualizer
    │   ├── InvestigatorWall.tsx         # Investigation board view
    │   ├── landing/                     # Landing page preview mockups
    │   ├── ui/                          # Shared buttons, cards, badges, skeletons
    │   └── visualization/               # Dynamic chart, map, trail & graph cards
    ├── context/                         # Language & role-scoped telemetry contexts
    ├── lib/                             # Intelligence engine, adapters, fallback fetcher & stores
    └── utils/                           # Speech & formatting helpers
```

---

## 🔌 API Reference

<details>
<summary><strong>Click to expand all endpoint groups under <code>nextjs/src/app/api/</code></strong></summary>

<br />

| Category | Endpoints |
| :--- | :--- |
| **AI, Voice & OCR** | `/api/chat` · `/api/askDrishtiAI` · `/api/ai` · `/api/ai/panchanama` · `/api/drishtiVoice` · `/api/conversations` · `/api/zia-ocr` · `/api/zia-automl-predict` · `/api/ml-risk-score` |
| **Cases & Documents** | `/api/firs` · `/api/upload-fir` · `/api/search-firs` · `/api/on-fir-insert` · `/api/analytics/firs` · `/api/export-pdf` · `/api/stratus-upload` |
| **Spatial, Network & Surveillance** | `/api/hotspots` · `/api/cache-hotspots` · `/api/cameras-nearby` · `/api/trail` · `/api/anpr-check` · `/api/anpr-check/alerts` · `/api/network-graph-data` · `/api/investigation-circuit` · `/api/trends` · `/api/repeat-offenders` · `/api/underreporting` · `/api/victim-vulnerability` |
| **Supervisor & Command** | `/api/supervisor/overview` · `/api/supervisor/approvals` · `/api/supervisor/assignments` · `/api/supervisor/escalations` · `/api/supervisor/performance` · `/api/supervisor/network` · `/api/supervisor/map` · `/api/supervisor/audit` |
| **Auth, Alerts & Utilities** | `/api/auth/login` · `/api/auth-verify` · `/api/on-alert-broadcast` · `/api/send-alert-mail` · `/api/push-notify` · `/api/cron-night-recalc` · `/api/news` |

</details>

---

## 🚀 Getting Started

### 🌐 Live Application

Access the deployed platform directly at: **[https://slate-source-shqeshnc.onslate.in](https://slate-source-shqeshnc.onslate.in)**

### Prerequisites

- **Node.js** `18+` and **npm**
- **Git**

### Run Locally

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-folder>/nextjs

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

For the live deployed instance, visit **[https://slate-source-shqeshnc.onslate.in](https://slate-source-shqeshnc.onslate.in)**.

### Production Build

```bash
npm run build
npm start
```

### Environment Variables

Create `nextjs/.env.local` when integrating live cloud, LLM, OCR, or voice backends. **Never commit credentials or API keys.**

| Group | Purpose |
| :--- | :--- |
| **Cloud / Serverless Proxy** | Connects API routes to your hosted serverless functions and datastore. |
| **AI, OCR & Voice Keys** | Enables live conversational reasoning, document OCR, and speech synthesis. |
| **Notification Credentials** | Enables email / push alert broadcasts. |

> **Zero-config exploration:** When external service keys are omitted, DRISHTI automatically uses its built-in fallback engine and local demo data so every workspace remains explorable right after `npm run dev`.

---

## 🗺️ Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Body-Worn Camera Sync"] --> P2["Phase 2: Tamper-Proof Evidence Vault"]
    P2 --> P3["Phase 3: Highway Toll-Gate Intercept"]
    P3 --> P4["Phase 4: AI Voice Helpline & SLA Tracker"]
```

| Milestone | Focus | Problem Solved |
| :--- | :--- | :--- |
| **Body-Worn Camera Sync** | Stream patrol officers' body cameras directly into the command dashboard. | Gives control rooms live street visibility and enhances officer safety. |
| **Tamper-Proof Evidence Vault** | Cryptographically stamp CCTV clips, CDR records, and geo-trails (BSA Section 63 ready). | Preserves digital chain of custody so evidence holds up in court. |
| **FASTag Highway Intercept** | Connect watchlisted vehicle alerts with electronic highway toll gates. | Holds barriers and alerts nearby highway patrol units when flagged vehicles cross checkpoints. |
| **AI Voice Helpline & SLA Tracker** | Voice bot records citizen complaints, auto-drafts reports for both citizen and assigned officer, and exposes live tracking to supervisors. | Eliminates intake delays and ensures time-bound accountability. |

---

## 👨‍💻 Team

Built by **Team poweredbycaffine**:

| Member | Role |
| :--- | :--- |
| **Vedesh Khatri** | Team Lead |
| **Swapnil Ghosh** | Developer & Presenter |
| **Aman Jain** | Developer & Presenter |
| **Vritika Rajani** | Developer |
| **Aryan Bhojgaria** | Developer |

---

## 📄 License

Provided for educational, demonstration, and evaluation purposes. Add a formal license file (such as MIT or Apache 2.0) prior to public production distribution.

---

<div align="center">
  <sub><strong>DRISHTI</strong> — Intelligence that connects the dots.</sub>
</div>
