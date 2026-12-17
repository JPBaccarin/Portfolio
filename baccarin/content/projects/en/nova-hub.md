---
title: "NovaHub"
category: "Operational Platform"
date: "2026"
image: "/Portfolio/images/projects/novahublogo.png"
tech:
  [
    "Next.js",
    "React",
    "TypeScript",
    "FastAPI",
    "Python",
    "PostgreSQL",
    "SQLAlchemy",
    "Docker",
    "Caddy",
    "Leaflet",
    "Tailwind CSS",
    "RBAC",
  ]
description: "Internal operational platform unifying telemetry, commercial management, stock, technical scheduling and support in a single interface."
---

> **Developer**

**NovaHub** is the internal operational platform built for a vehicle-tracking company, gathering in a single interface data and processes that were previously spread across multiple vendor portals. Instead of switching between several systems, the team uses one hub for telemetry, commercial operations, stock, technical scheduling and support — each user only seeing the modules allowed for their role.

---

### 🚀 Key Features

- **Telemetry and maps:** driving alerts with filters, indicators and on-demand photo evidence; driver rankings; event heatmaps and position history; tracker classification by model.
- **Commercial management:** lead pipeline with kanban, goals, installations and a TV dashboard; contracts with document processing and a confirmation flow into operational records.
- **Operations and stock:** technical bench for equipment checks and release, stock with movements and links, asset import and reconciliation, kanban service scheduling and work orders.
- **Connectivity:** M2M/IoT line and usage queries, supported by a local spatial base-station database for coverage analysis.
- **Role-based access and white-label:** authentication with per-module permissions and distinct roles (admin, sales, operations, technicians and clients), plus a client portal filtered by partner company (tenant) with its own branding.

---

### 🛠️ Technical Stack

| Layer              | Technologies                                                      |
| ------------------ | ----------------------------------------------------------------- |
| **Frontend**       | Next.js, React, TypeScript, Tailwind CSS, Leaflet (maps)          |
| **Backend**        | FastAPI (Python), SQLAlchemy, Pydantic                            |
| **Database**       | PostgreSQL (current Docker setup)                                 |
| **Infra**          | Docker Compose, Caddy (HTTPS/proxy), CI-driven automated deploy   |
| **Integrations**   | Telemetry/GPS APIs, M2M connectivity, asset and document import   |

---

### 💡 Technical Challenges

1. **Breaking up monoliths:** oversized pages and API layer were decomposed into components and per-domain modules (e.g. HTTP client split from telemetry, commercial and stock modules), keeping a 100% backward-compatible re-export facade so no existing import broke.
2. **Strict backend typing:** connectors previously handled as `Any` now follow typed protocols (`typing.Protocol`), restoring contracts between telemetry and position-history services.
3. **Tenant scoping:** telemetry queries enforce client/partner-company scope on the backend, so each white-label portal only sees its own data.

---

### 📺 Project Demo

_Production internal platform — no public repository. The description above summarizes, at a high level, the system's functional areas._
