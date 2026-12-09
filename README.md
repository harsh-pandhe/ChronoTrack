<div align="center">

# ChronoTrack — Privacy-Respecting Workforce Telemetry & Project ROI

**Consent-first input-density telemetry, Electron desktop agent, and multi-tenant utilization & project-ROI console.**

<p>
  <img src="https://img.shields.io/badge/Domain-Workforce_Analytics-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-v3.2.5_%C2%B7_Live_Web_Platform-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `ChronoTrack`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `ChronoTrack-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Enterprises need accurate project-level utilization and ROI metrics across large desk-bound teams (~1,600 employees), yet invasive employee monitoring (keyloggers, hidden screenshots) violates trust and data protection laws such as India's DPDP Act.

### The Solution
**ChronoTrack (v3.2.5)** provides transparent, consent-gated telemetry: an Electron desktop agent records only input-density *counts* (never keystroke contents) and sanitized window titles, syncing to a multi-tenant Vercel + Neon PostgreSQL backend with RBAC, TOTP/passkey 2FA, and drag-select day-log allocation.

### Key Capabilities
- **Privacy-Respecting by Design**: Records only input-density counts (never keystroke content) and sanitized window titles with explicit employee consent.
- **Multi-Tenant Utilization & ROI**: Turns time allocation and drag-select day logs into per-employee utilization and per-project cost/ROI dashboards.
- **Enterprise Security**: JWT + RBAC, TOTP 2FA & passkey support, audit-log pagination, and clean session teardown on agent uninstall.
- **Production Web + Desktop Agent**: Live web console on Vercel + Neon Postgres alongside verified Linux desktop agent.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Current Release** | `v3.2.5 (Live on Vercel + Neon)` | Production web console + verified Linux desktop agent |
| **Privacy Posture** | `DPDP-aware & consent-first` | Zero keystroke content, zero hidden screenshots, explicit profile consent controls |
| **Auth & Security** | `JWT + RBAC + TOTP/Passkeys` | Multi-tenant company isolation, paginated audit logs, clean uninstall session wipe |
| **Target Scale** | `~1,600-employee org design` | Admin, Team-Lead, and 3-page Employee consoles |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Agent["Electron Desktop Agent (Consent + Counts Only)"] --> API["Serverless API (JWT / RBAC / 2FA)"]
  API --> DB["Neon PostgreSQL (Multi-Tenant)"]
  DB --> Console["Admin, Team-Lead & Employee Consoles"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Emp as Employee PC (Electron Agent)
  participant Auth as JWT / TOTP / Passkey Gate
  participant API as Vercel Serverless API
  participant DB as Neon PostgreSQL
  participant Lead as Team Lead / Admin Console
  Emp->>Auth: Authenticate & verify active consent
  Emp->>API: Sync sanitized window counts & densities
  API->>DB: Store tenant-scoped telemetry
  Emp->>API: Allocate hours via drag-select timeline
  Lead->>API: Query utilization & project ROI breakdown
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> ConsentPending: Agent Installed
  ConsentPending --> TrackingActive: User Grants Consent in Profile
  TrackingActive --> ConsentPaused: User Pauses / Revokes
  TrackingActive --> HoursLogged: Drag-Select Day Timeline
  ConsentPaused --> [*]: Clean Session Wipe on Uninstall
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Electron Desktop Agent** | Linux / Windows Agent | Tracks input-density counts and sanitized window titles only while consent is active. |
| **Serverless API** | Vercel + Neon Postgres | Multi-tenant REST API for companies, users, projects, allocations, and audit logs. |
| **Employee Console** | Dashboard · Log Hours · Profile | Drag-select timeline allocation and self-service consent management. |
| **Team-Lead & Admin Consoles** | Utilization & Project ROI | Real-time project cost-vs-budget visibility, RBAC management, and auto-update installers. |

### Technology Stack
`Electron` `React` `Vite` `Tailwind CSS` `Node.js Serverless` `Neon PostgreSQL` `Playwright`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **v3.2.5 Multi-Page Employee Console & Drag Timeline** | `Completed` | Live on Vercel + Neon with TOTP 2FA and passkey auth. |
| **Linux Desktop Agent Verification** | `Completed` | Auto-update installer and clean uninstall session clearing verified. |
| **Windows Agent Clean-VM Build & Enterprise Pilot** | `In Progress` | Final clean-VM validation before full pilot rollout. |

### Recent Release Notes

### Public Product Portal (2026-12-09)
- Secured production web, API, and desktop agent source in private `ChronoTrack-core`; published public docs & release log.

### v3.2.5 (2026-07-19)
- Shipped 3-page employee console (Dashboard, Log Hours, Profile) and drag-select day-log timeline.
- Moved consent controls to Profile, hardened uninstall session clearing, and polished admin sidebar UX.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does ChronoTrack capture passwords or typed text?</strong></summary>

Never — only aggregate keystroke/mouse *counts* and sanitized active window titles are recorded.

</details>

<details>
<summary><strong>Where is the codebase hosted?</strong></summary>

Production web, serverless API, and desktop agent source are maintained privately in `ChronoTrack-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

