<div align="center">

<!-- Animated Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a5f,100:0ea5e9&height=220&section=header&text=NUWERAA&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Team%20Smist%20%7C%20Group%2045%20%E2%80%A2%20Faculty%20of%20IT%2C%20University%20of%20Moratuwa&descAlignY=62&descSize=16" width="100%" alt="NUWERAA - Team Smist | Group 45 Banner" />

<!-- Dynamic Typing Animation -->
<a href="https://github.com/Team-Smist">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=780&lines=AI-Enabled+Unified+Multi-Source+KPI+Dashboard+Platform;Multi-Tenant+NestJS+Modular+Monolith+%2B+PostgreSQL+18+%2B+Prisma+7;Deterministic+NUMERIC(20%2C6)+KPI+Engine+%26+Advisory+OpenAI+Insights;Built+by+Group+45+%40+Faculty+of+Information+Technology%2C+UoM" alt="Typing SVG" />
</a>

<br />

<img src="https://img.shields.io/badge/University%20of%20Moratuwa-Faculty%20of%20IT-0f172a?style=flat-square&logo=academia&logoColor=38bdf8" alt="University of Moratuwa - Faculty of IT" />
<img src="https://img.shields.io/badge/Team%20Smist-Group%2045-1e3a5f?style=flat-square&logo=github&logoColor=ffffff" alt="Team Smist Group 45" />
<img src="https://img.shields.io/badge/Architecture-Modular%20Monolith-0ea5e9?style=flat-square" alt="Modular Monolith" />

</div>

---

## Project Overview

> **Note:** The `NUWERAA` source repository is currently **private** for academic evaluation purposes. Access has been granted to our project supervisors and evaluation panel.

**NUWERAA** is an **AI-Enabled Unified Multi-Source KPI Dashboard Platform** engineered by **Team Smist (Group 45)** at the **Faculty of Information Technology, University of Moratuwa**.

Designed as a strict **multi-tenant, two-app / one-API / one-database** monorepo, NUWERAA unifies fragmented organizational data sources into deterministic, auditable KPI intelligence:

- **Strict Tenant & Identity Isolation:** Separate `User` (customer) and `PlatformOperator` identity domains with mandatory TOTP MFA, server-derived `Role + Scope + Permission` (default-deny) guards, and `D-033` suspended-tenant PII masking.
- **Deterministic KPI & Alert Lifecycle:** Restricted formula DSL (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT`) evaluated with `NUMERIC(20,6)` decimal precision, immutable `KPIBreach` detection, and mandatory follow-up workflows (`OPEN → ACKNOWLEDGED → RESOLVED`).
- **Advisory AI & Anomaly Detection:** Configurable OpenAI adapter and `rolling median + MAD` anomaly cues that strictly assist operators and leaders without ever mutating KPI truth, permissions, or tenant lifecycle state.
- **Enterprise Governance & Billing:** Append-only `AuditEvent` logging across `CUSTOMER`, `PLATFORM`, and `SYSTEM` actors, plus `USD` subscription plans and PayHere recurring billing integration.

---

## Tech Stack & Tools

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=0f172a)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7.10-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-30-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Advisory%20AI-412991?style=for-the-badge&logo=openai&logoColor=white)

</div>

---

## Architecture & Core Modules

| Workspace / Path | Layer | Responsibility |
|---|---|---|
| `apps/customer-web` | **Customer Frontend** (`React + Vite`, `:5173`) | Role-scoped workspace for `SUPER_ADMIN`, `ADMIN`, `TEAM_LEADER`, and `MEMBER` experiences. |
| `apps/control-console` | **Platform Console** (`React + Vite`, `:5174`) | Operator-only console for tenant onboarding, platform health, incidents, and operations. |
| `apps/api` | **Backend API** (`NestJS 10`, `/api/v1`) | Modular monolith housing `auth`, `tenancy`, `kpi`, `billing`, `ai`, `operations`, `health`, `worker`, and `prisma`. |
| `packages/shared` | **Shared Contracts** (`@nuweraa/shared`) | Canonical TypeScript DTOs, RBAC/scope helpers, `D-033` masking, alert lifecycle, and KPI/billing contracts. |
| `prisma/` | **Database Layer** (`PostgreSQL 18 + Prisma 7`) | Single canonical schema (81 models, 29 enums), ordered forward-only migrations, and DB invariant tests. |

---

## Team Smist — Group 45

| Member | Name | Role & Owned Domain | GitHub |
|---|---|---|---|
| **Member 01** | **Ishara Kariyawasam** (Team Lead) | Database & Prisma Architecture, Tenant/Org Lifecycle, `Customer Super Admin` | [@Ishara2004](https://github.com/Ishara2004) |
| **Member 02** | **Sithira** | Shared AuthN/AuthZ (MFA & RBAC), Data Sources & Semantic Mapping, `Customer Admin` | [@sithiraRandula](https://github.com/sithiraRandula) |
| **Member 03** | **Madhura Ravishan Abeywickrama** | Deterministic KPI Engine, Dashboards, Subscriptions & PayHere Billing, `Customer Team Leader` | [@Madhuravishan](https://github.com/Madhuravishan) |
| **Member 04** | **Thiseni** | Alert Lifecycle, Mandatory Follow-Up, Reports & `AuditEvent` Views, `Customer Member` | [@Thiseni-Nuda](https://github.com/Thiseni-Nuda) |
| **Member 05** | **Sahanmi Wijesiriwardhana** | Advisory OpenAI Adapter, Anomaly Detection, Worker/Scheduler & `Control Console` | [@Sahanmi2022](https://github.com/Sahanmi2022) |

---

<div align="center">

*Faculty of Information Technology · University of Moratuwa · Sri Lanka*

<!-- Animated Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e3a5f,100:0f172a&height=120&section=footer" width="100%" alt="NUWERAA Footer Wave" />

</div>
