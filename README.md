# DRISHTI

**An AI-Powered Crime Intelligence, Spatial Analytics & Investigation Platform**

DRISHTI is a full-stack web platform designed to help law enforcement agencies, crime analysts, and supervisory officers turn fragmented case records into connected, actionable intelligence. Instead of manually searching through isolated incident reports across stations, teams can explore patterns, visualize suspect networks, inspect geospatial hotspots, track vehicle movement trails, and generate structured, court-ready investigation dossiers from a single interface.

---

## Table of Contents

- [Why DRISHTI?](#why-drishti)
- [Core Capabilities](#core-capabilities)
- [Three Role-Based Workspaces](#three-role-based-workspaces)
- [Architecture & Project Structure](#architecture--project-structure)
- [API Overview](#api-overview)
- [Reliability & Guardrails](#reliability--guardrails)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Roadmap](#roadmap)
- [Team](#team)
- [License](#license)

---

## Why DRISHTI?

Traditional case management systems are built to **store** records, not **connect** them. When incident reports sit inside separate station silos:

- Repeat offenders operating across districts go unnoticed.
- Keyword-only searches miss matching *modus operandi* (MO) described in different wording.
- Investigating officers spend hours manually cross-referencing vehicle plates, phone records, and camera sightings.
- Legal approvals and evidence compilation create bottlenecks between field units, analysts, and senior supervisors.

**DRISHTI acts as an intelligence layer on top of existing case repositories**, linking records automatically and presenting role-appropriate dashboards for field officers, forensic analysts, and command supervisors.

---

## Core Capabilities

- **Conversational & Voice Co-Pilot** — Ask natural-language questions (text or voice) via an interactive WebGL voice orb and receive answers paired with dynamically chosen visualizations (maps, timelines, bar/line charts, heatmaps, geo-trails, or network graphs).
- **Modus Operandi (MO) Linkage & Pattern Matching** — Compare entry methods, tools, target profiles, time windows, and getaway signatures across historical cases to surface organized, multi-location crime series.
- **Interactive 2D & 3D Crime Mapping** — Explore geospatial incident clusters, district risk scores, and temporal density heatmaps with drill-down filtering.
- **Syndicate & Relationship Network Graphs** — Map connections across primary suspects, co-accused associates, linked FIRs, vehicles, and handlers that span multiple jurisdictions.
- **Surveillance & ANPR Geo-Trail Tracking** — Monitor camera feeds with multi-layer fallback resilience and reconstruct unbroken vehicle movement timelines from watchlisted license-plate alerts.
- **Specialized Forensic Workbench** — A 6-module analytical suite featuring:
  1. **MO Linkage & Matcher** — Cross-district crime series similarity matching and linking.
  2. **24×7 Chrono Matrix** — Day-of-week and hour-of-day forecasting heatmatrix.
  3. **Rossmo Geographic Profiler** — Mathematical anchor-point estimation to narrow probable offender operating zones.
  4. **Telemetry Multi-Sensor Fusion** — Unified timeline correlating ANPR, crime-scene, toll, and cell-tower CDR signals.
  5. **ACH Hypothesis Matrix** — Structured *Analysis of Competing Hypotheses* scoring table to reduce confirmation bias.
  6. **Court-Admissible Dossier Generator** — Printable investigation briefs structured with statutory references (e.g., BNS 2023) and digital evidence certification blocks (e.g., BSA Section 63).
- **Digital Case Intake & Panchanama Assistance** — Structured FIR intake, upload, OCR extraction, and AI-assisted field report drafting.
- **Supervisory Workflows & Auditability** — Digital clearance queues for warrants/sanctions, officer performance monitoring, case assignments, fleet/patrol dispatch maps, escalations, and compliance audit logs.
- **Multilingual & Theme Support** — Built-in language context switching, light/dark theming, and quick role switching for streamlined demos and operational testing.

---

## Three Role-Based Workspaces

| Role | Route | Purpose |
| :--- | :--- | :--- |
| **Field Officer / Inspector** | `/dashboard` | Case intake & FIR registry (`/dashboard/fir`), panchanama drafting (`/dashboard/fir/panchanama`), crime maps (`/dashboard/map`), network graphs (`/dashboard/network`), surveillance grid (`/dashboard/surveillance`), ANPR geo-trails (`/dashboard/trail`), suspect profiles (`/dashboard/suspect`), analytics (`/dashboard/analytics`), statutes (`/dashboard/statutes`), hierarchy (`/dashboard/hierarchy`), logs (`/dashboard/logs`), news (`/dashboard/news`), and AI chat (`/dashboard/chat`). |
| **Crime Analyst** | `/analyst` | Intelligence overview (`/analyst`), 6-engine forensic workbench (`/analyst/workbench`), density heatmaps (`/analyst/heatmap`), cross-jurisdiction syndicates (`/analyst/network`), pattern & MO intelligence (`/analyst/patterns`), recidivism watchlist (`/analyst/watchlist`), reports (`/analyst/reports`), and analyst co-pilot (`/analyst/chat`). |
| **Command Supervisor** | `/supervisor` | Operations command center (`/supervisor`), officer & station performance (`/supervisor/performance`), case assignment (`/supervisor/assignment`), sanctions & warrants approval queue (`/supervisor/approvals`), patrol & fleet dispatch map (`/supervisor/dispatch`), cross-station network (`/supervisor/network`), escalations (`/supervisor/escalations`), audit & compliance logs (`/supervisor/audit`), and supervisor co-pilot (`/supervisor/chat`). |

---

## Architecture & Project Structure

```text
nextjs/
├── public/                     # Static assets & media
└── src/
    ├── app/
    │   ├── page.tsx            # Public landing page
    │   ├── dashboard/          # Field Officer / Inspector workspace
    │   ├── analyst/            # Crime Analyst workspace & forensic workbench
    │   ├── supervisor/         # Command Supervisor workspace
    │   └── api/                # Next.js API routes & serverless proxy handlers
    ├── components/
    │   ├── DrishtiChat.jsx     # Conversational intelligence panel
    │   ├── DrishtiOrb.jsx      # Interactive voice orb interface
    │   ├── DrishtiVoice.jsx    # Speech-to-text & voice playback
    │   ├── QuickRoleSwitcher.jsx
    │   ├── landing/            # Landing page interactive mockups
    │   ├── ui/                 # Reusable UI primitives
    │   └── visualization/      # Dynamic chart, map, timeline & graph renderers
    ├── context/                # Language & role-scoped telemetry providers
    ├── lib/                    # Intelligence engine, fallback fetcher, adapters & stores
    └── utils/                  # Speech & helper utilities
```

---

## API Overview

The backend exposes REST-style endpoints under `nextjs/src/app/api/` (backed by serverless cloud functions with local fallback handlers):

- **AI, Voice & OCR:** `/api/chat`, `/api/askDrishtiAI`, `/api/ai`, `/api/ai/panchanama`, `/api/drishtiVoice`, `/api/conversations`, `/api/zia-ocr`, `/api/zia-automl-predict`, `/api/ml-risk-score`
- **Cases & Documents:** `/api/firs`, `/api/upload-fir`, `/api/search-firs`, `/api/on-fir-insert`, `/api/analytics/firs`, `/api/export-pdf`, `/api/stratus-upload`
- **Spatial, Network & Surveillance:** `/api/hotspots`, `/api/cache-hotspots`, `/api/cameras-nearby`, `/api/trail`, `/api/anpr-check`, `/api/anpr-check/alerts`, `/api/network-graph-data`, `/api/investigation-circuit`, `/api/trends`, `/api/repeat-offenders`, `/api/underreporting`, `/api/victim-vulnerability`
- **Command & Supervisor:** `/api/supervisor/overview`, `/api/supervisor/approvals`, `/api/supervisor/assignments`, `/api/supervisor/escalations`, `/api/supervisor/performance`, `/api/supervisor/network`, `/api/supervisor/map`, `/api/supervisor/audit`
- **Auth, Alerts & System:** `/api/auth/login`, `/api/auth-verify`, `/api/on-alert-broadcast`, `/api/send-alert-mail`, `/api/push-notify`, `/api/cron-night-recalc`, `/api/news`

---

## Reliability & Guardrails

Law enforcement workflows cannot afford silent crashes, duplicate case entries, or ungrounded AI output. DRISHTI builds in three safeguards:

1. **Entity & Record Deduplication** — Normalizes linked cases, vehicles, and suspect aliases under consistent identifiers to prevent duplicate entries across stations.
2. **Structured Output & Schema Grounding** — Routes AI outputs into structured formats and statutory reference catalogs rather than unconstrained free text.
3. **Graceful Multi-Layer Fallbacks** — `fetch-with-fallback.js` applies timeouts, in-memory caching, and deterministic local fallback data so views remain operational even if an upstream AI or cloud endpoint is temporarily unavailable.

---

## Tech Stack

- **Frontend:** Next.js (App Router), React, TypeScript & JavaScript, Tailwind CSS
- **Visualization & Spatial Mapping:** D3.js (network graphs), interactive 2D/3D mapping, WebGL shader-driven voice visualizer
- **Backend & Cloud Services:** Next.js API Routes + Zoho Catalyst (Serverless Functions, DataStore, QuickML, Zia OCR/AI, Stratus File Store, Authentication & Role-Based Access)
- **Voice & Multilingual UX:** Browser/cloud speech-to-text and text-to-speech pipelines with configurable language contexts

---

## Getting Started

### Prerequisites

- **Node.js** 18+ and **npm**
- **Git**

### Local Setup

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-folder>/nextjs

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

---

## Environment Configuration

Create a `.env.local` file inside `nextjs/` if connecting to live cloud, AI, OCR, or voice services. Never commit secret keys or tokens to version control.

Typical configuration groups include:
- Serverless backend / cloud proxy URLs and authentication credentials
- AI / LLM, OCR, and speech synthesis API keys
- Email / push notification credentials

When optional external service keys are omitted, DRISHTI automatically falls back to its built-in intelligence engine and demo datasets for local exploration.

---

## Roadmap

- **Body-Worn Camera Sync** — Live video ingestion from field officers' body-worn cameras into the command view for real-time incident verification.
- **Tamper-Proof Digital Evidence Vault** — Cryptographic hashing and time-stamping of CCTV clips, CDR logs, and geo-trails to preserve chain of custody and court admissibility.
- **Automated Highway Toll-Gate Interception** — Integration with electronic toll networks to flag and alert nearby patrol units when watchlisted vehicles cross checkpoints.
- **AI Voice Citizen Helpline & SLA Tracker** — Automated voice-based complaint intake that drafts a report for both the complainant and the assigned officer while giving supervisors live resolution tracking.

---

## Team

Built by **Team poweredbycaffine**:

- **Vedesh Khatri** (Team Lead)
- **Swapnil Ghosh**
- **Aman Jain**
- **Vritika Rajani**
- **Aryan Bhojgaria**

---

## License

This project is provided for educational, demonstration, and evaluation purposes. Add a formal license file (e.g., MIT or Apache 2.0) before public production distribution.
