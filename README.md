<div align="center">

# ChronoTrack — Privacy-Respecting Workforce Telemetry & Project ROI

**Consent-first input-density telemetry, Electron desktop agent, and multi-tenant utilization & project-ROI console.**

<p>
  <img src="https://img.shields.io/badge/Status-v3.2.5_%C2%B7_Live_Web_Platform-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `ChronoTrack`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `ChronoTrack-core`.

## Overview

ChronoTrack: DPDP-aware, consent-based workforce telemetry and project-ROI platform using Electron desktop agent + React/Vercel + Neon Postgres (v3.2.5). Public docs, roadmap & updates.

## Key Capabilities

- **Privacy-Respecting by Design**: Records only input-density counts (never keystroke content) and sanitized window titles with explicit employee consent.
- **Multi-Tenant Utilization & ROI**: Turns time allocation and drag-select day logs into per-employee utilization and per-project cost/ROI dashboards.
- **Enterprise Security**: JWT + RBAC, TOTP 2FA & passkey support, audit-log pagination, and clean session teardown on agent uninstall.
- **Production Web + Desktop Agent**: Live web console on Vercel + Neon Postgres alongside verified Linux desktop agent.

## High-Level Architecture

```mermaid
flowchart LR
  Agent["Electron Desktop Agent (Consent + Counts Only)"] --> API["Serverless API (JWT / RBAC / 2FA)"]
  API --> DB["Neon PostgreSQL (Multi-Tenant)"]
  DB --> Console["Admin, Team-Lead & Employee Consoles"]
```

## Technology Stack

| Component / Technology |
|---|
| `Electron` |
| `React` |
| `Vite` |
| `Tailwind CSS` |
| `Node.js Serverless` |
| `Neon PostgreSQL` |
| `Playwright` |

## Latest Updates

### v3.2.5 (2026-07-19)
- Shipped 3-page employee console (Dashboard, Log Hours, Profile) and drag-select day-log timeline.
- Moved consent controls to Profile, hardened uninstall session clearing, and polished admin sidebar UX.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
