<div align="center">

# 🏨 Mehmon PMS

**Hotel property management system built for Uzbekistan — reception, room grid, folio & cashier, housekeeping, reports and channel integrations**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%204-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

> **Case study.** The source code is private. This page shows the product and the engineering decisions behind it. Screenshots use seeded demo data. Happy to walk through the code in an interview.

---

<p align="center">
  <img src="screenshots/shaxmatka.png" alt="Room grid (reservation chart)" width="100%" />
  <br /><sub><b>Room grid</b> — drag reservations between rooms and dates, resize to change stay length, click an empty cell to book.</sub>
</p>

## Overview

Mehmon PMS is a multi-tenant system for hotels in Uzbekistan. It covers the full front-desk workflow — from booking and passport scanning to check-in, payments, night audit and tourist-tax reporting — with a UI available in **Uzbek, Russian and English**, including dark mode.

**My role:** full-stack engineer — domain modelling, API, database design, web app and integrations.

## Features

| Module | What it does |
| --- | --- |
| **Today** | Occupancy, arrivals, departures, in-house guests, debtors, rooms ready |
| **Room grid** | Drag-and-drop reservation chart, unassigned bookings, out-of-order rooms |
| **Reservations** | Rates and availability, check-in/out rules, no-shows, night audit |
| **Guests** | Guest profiles; passport/ID **MRZ reader** for scanners; passport numbers encrypted with AES-256-GCM |
| **Folio & cashier** | Charges, payments, multi-currency, cashier shifts, CBU exchange rates |
| **Housekeeping** | Cleaning tasks and live room status |
| **Reports** | Occupancy, ADR, RevPAR, channel mix, tourist tax |
| **Integrations** | E-mehmon (state guest registry), fiscal receipts, Booking.com & other OTAs via Channex |
| **UX** | `Ctrl+K` command palette, keyboard-first reception flow, i18n (uz / ru / en) |

<table>
  <tr>
    <td width="50%"><img src="screenshots/bugun.png" alt="Today dashboard" /><br /><sub><b>Today</b> — the reception dashboard</sub></td>
    <td width="50%"><img src="screenshots/yangi-bron.png" alt="New booking with MRZ scan" /><br /><sub><b>New booking</b> — nightly pricing and passport MRZ parsing with checksum validation</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    W["React 19 web app<br/>Vite · TanStack Query · Tailwind"] -->|REST + JWT| API

    subgraph API["NestJS API"]
        AUTH["auth · roles · tenant guard"]
        INV["inventory · rates"]
        RES["reservations · night audit"]
        FOL["folio · payments · shifts"]
        HK["housekeeping"]
        REP["reports"]
        OUT["integrations outbox"]
    end

    API --> DB[("PostgreSQL 16<br/>Drizzle ORM")]
    OUT --> EXT["E-mehmon · Fiscal · Channex · CBU"]
```

## Key engineering decisions

- 💰 **Money without floating-point errors** — amounts handled as integer tiyin (`bigint`), stored as `numeric(16,2)`.
- 🛡️ **Overbooking stopped at three layers** — per-hotel transaction lock, application check, and a PostgreSQL `EXCLUDE USING gist` constraint on overlapping stays.
- 📮 **Outbox pattern for integrations** — if an external system is down, reception keeps working; requests are retried and failures surface in Settings → Integrations.
- 🌐 **OTA bookings are always accepted** (they're already sold) but flagged as *OVERBOOKING* for staff to resolve.
- 🧾 **Immutable audit log** — `UPDATE`/`DELETE` blocked by database triggers.
- 🔐 **Privacy by design** — encrypted passport data, strict tenant isolation, role-based permissions.
- 🏛️ **Local compliance** — tourist tax as a separate, VAT-exempt line with its own tax classification code.

## Quality

**44 automated tests** (unit + end-to-end) run against a real PostgreSQL database and cover:
overbooking under concurrent requests, database-level overlap constraints, tenant isolation, role permissions, check-in/out rules, currency, cashier shifts, night audit, tourist tax and OTA booking import. The web app's MRZ reader has its own test suite.

Runs locally with `pnpm` or fully containerised with Docker Compose.

---

<div align="center">

Built by **[Burkhonjon Turdialiev](https://github.com/burhonjonturdaliyev)** · [LinkedIn](https://www.linkedin.com/in/burhonjonturdialiyev/) · [Telegram](https://t.me/TBA_003)

</div>
