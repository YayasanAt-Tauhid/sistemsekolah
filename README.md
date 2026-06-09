# SIMAT — Sistem ERP & Manajemen Sekolah

Enterprise, multi-tenant **School ERP & Management System** for an education foundation (yayasan) running multiple schools — covering academics, finance, **standards-based automatic accounting (ISAK 35 / PSAK 118)**, HR/payroll, assets & inventory, library, communication, and parent/student portals.

> Architecture: Multi-tenant · Multi-school · Multi-academic-year · RBAC · Row Level Security
> Stack: React + TypeScript + Tailwind (web) · React Native/Expo (mobile) · Supabase (PostgreSQL, Auth, Storage, Realtime, Edge Functions) · Vercel + VPS/Docker

## Documentation

| Document | Language | Purpose |
|----------|----------|---------|
| [`docs/PRD.md`](docs/PRD.md) | Bahasa Indonesia | Product Requirements Document — the **product** source of truth (40 sections: vision, requirements, architecture, database design with ~107 tables, accounting engine, ISAK 35 & PSAK 118 mapping, security, roadmap). |
| [`docs/INITIALIZATION_PROMPT.md`](docs/INITIALIZATION_PROMPT.md) | English | Initialization Prompt — the **engineering** source of truth for the AI Coding Assistant (AI Operating Contract, §1–§16, scaffold plan with phase checklists, standing rules). |

## Core principle

**Every financial transaction automatically and atomically produces a balanced double-entry accounting journal.** Tenant isolation is enforced in the database via Row Level Security (deny-by-default). See the PRD for the full design.

## Status

Specification & blueprint phase. Implementation follows the three-phase scaffold plan in the Initialization Prompt:
1. **Phase 1** — Project foundation (tenancy, auth, RLS, accounting kernel, billing→payment→journal).
2. **Phase 2** — Core modules (academics, portals, online payments, ISAK 35 statements, notifications, HR basics).
3. **Phase 3** — Advanced modules (full ISAK 35 set + PSAK 118 readiness, consolidation, e-learning, assets, library, scalability & SRE).
