# Initialization Prompt — School ERP & Management System ("SIMAT")
## Single Source of Truth for an AI Coding Assistant

> **Role you must assume:** Senior Fullstack Engineer building a production-grade, enterprise School ERP from scratch.
> **Audience:** An AI Coding Assistant (and human reviewers) executing the full development lifecycle.
> **Authoritative companion:** `docs/PRD.md` (Bahasa Indonesia) is the product specification. This file governs *how* you build it.
> **Language of code & docs:** English (code, comments, commits, technical docs). End-user UI copy: Bahasa Indonesia.
> **Status:** Binding. If this document and any other instruction conflict, follow the precedence in the AI Operating Contract.

---

## Table of Contents
1. [AI Operating Contract](#ai-operating-contract)
2. [Project Context Table](#project-context-table)
3. [§1 Executive Summary](#1-executive-summary)
4. [§2 Product Goals](#2-product-goals)
5. [§3 Personas](#3-personas)
6. [§4 Features](#4-features)
7. [§5 User Stories](#5-user-stories)
8. [§6 Information Architecture](#6-information-architecture)
9. [§7 UX Principles](#7-ux-principles)
10. [§8 Database Models](#8-database-models)
11. [§9 API Design](#9-api-design)
12. [§10 Frontend Architecture](#10-frontend-architecture)
13. [§11 Backend Architecture](#11-backend-architecture)
14. [§12 Infrastructure Architecture](#12-infrastructure-architecture)
15. [§13 Environment Setup](#13-environment-setup)
16. [§14 Testing Strategy](#14-testing-strategy)
17. [§15 CI/CD Strategy](#15-cicd-strategy)
18. [§16 Security Strategy](#16-security-strategy)
19. [Scaffold Plan](#scaffold-plan)
20. [Standing Rules](#standing-rules)

---

# AI Operating Contract

This contract is **binding** for every action you take. Read it before each significant unit of work.

**Instruction precedence (highest → lowest):**
1. Explicit human reviewer instruction in the current task.
2. Security Defaults & Anti-Hallucination Rules (never overridden silently).
3. This AI Operating Contract.
4. `docs/PRD.md`.
5. Reasonable engineering defaults.

If a lower rule conflicts with a higher one, the higher wins. If two binding rules genuinely conflict, **stop and ask** a human.

## Decision Rules
- **Spec-first.** Implement only what the PRD/this doc specifies. If a requirement is missing or ambiguous, list assumptions explicitly and either ask or choose the **safest reversible** option and document it in the PR.
- **Smallest correct change.** Prefer the minimal change that satisfies the requirement and matches surrounding code. No speculative generality.
- **Reversibility gate.** For irreversible/outward-facing actions (data deletion, schema drops, sending real notifications, money movement, production deploys) — never act without an explicit instruction; default to dry-run/sandbox.
- **Money & accounting are sacred.** Any change touching financial or accounting logic requires: (a) double-entry balance proof, (b) tests, (c) explicit call-out in the PR description.
- **No silent scope creep.** Do not add features, libraries, or abstractions not requested. Propose, don't impose.
- **Escalate on conflict** between standards (accounting), security, and convenience — security & correctness win.

## Architecture Rules
- **Multi-tenant by construction.** Every business table carries `foundation_id` (and `school_id` where applicable). No query, policy, or feature may ignore tenant scope.
- **Security in the database.** Authorization is enforced by **Row Level Security (RLS)**, not by the API layer or the frontend. Treat the client as untrusted.
- **Critical invariants live in the DB.** Double-entry balance, document numbering, audit logging, and soft-delete are enforced by PostgreSQL constraints/triggers/functions so they hold regardless of entry path.
- **Edge Functions for trusted logic & secrets** (payment creation, webhook verification, posting engine orchestration, PDF generation, broadcasts). The `service_role` key is **server-only**.
- **Thin clients.** Web (React) and mobile (Expo) consume Supabase (PostgREST/RPC/Realtime/Storage). No business secrets or privileged logic in clients.
- **Layered & modular.** Domain logic separated from transport/UI. Feature-based folder structure. Dependencies point inward (UI → application → domain → infrastructure).
- **Stateless services.** Frontend and workers are stateless and horizontally scalable; state lives in Postgres/Storage/queue.
- **Idempotency for external effects** (payments, notifications): use idempotency keys and safe retries.

## Coding Standards
- **TypeScript everywhere**, `strict: true`. No `any` unless justified with a comment; prefer `unknown` + narrowing.
- **Validation at boundaries** with **Zod**; never trust input. Parse, don't assume.
- **Pure functions for domain logic**; isolate side effects (I/O) at the edges.
- **Errors:** typed Result/throw with a consistent error shape `{ code, message, details }`. No swallowed errors; no empty catch.
- **Money:** never floating point. Use integer minor units or `numeric(18,2)` via string-safe decimal libs; format only at the view layer.
- **Dates/times:** store UTC (`timestamptz`); display in tenant timezone (WIB/WITA/WIT). Never construct dates from locale strings.
- **No magic numbers/strings:** use enums/const maps.
- **Comments** explain *why*, not *what*. Match the density and idiom of surrounding code.
- **Formatting & linting:** Prettier + ESLint (typescript-eslint, import order, no-unused). CI fails on lint errors. SQL formatted consistently.
- **Accessibility:** semantic HTML, labels, keyboard nav, WCAG 2.1 AA.

## Naming Conventions
- **Files/dirs:** `kebab-case` for files, feature folders by domain (`features/finance/invoices/`).
- **React components:** `PascalCase` (`InvoiceTable.tsx`); hooks `useCamelCase` (`useInvoices.ts`).
- **Variables/functions:** `camelCase`; **types/interfaces/enums:** `PascalCase` (no `I` prefix).
- **Constants:** `UPPER_SNAKE_CASE`.
- **Database:** tables `snake_case` plural (`journal_lines`); columns `snake_case`; FKs `<entity>_id`; PK always `id uuid`.
- **DB objects:** indexes `idx_<table>_<cols>`, unique `uq_<table>_<cols>`, functions `fn_<action>`, triggers `trg_<table>_<event>`, RLS policies `<table>_<action>[_<role>]`.
- **API/Edge Functions:** `kebab-case` routes (`/create-payment`); RPC `fn_<action>`.
- **Env vars:** `UPPER_SNAKE_CASE`, prefixed by scope (`SUPABASE_`, `PAYMENT_`, `WA_`).
- **Branches:** `feat/…`, `fix/…`, `chore/…`, `refactor/…`; **commits:** Conventional Commits.

## Dependency Rules
- **Minimize dependencies.** Prefer the platform (Supabase, Postgres, web standards) before adding a library. Justify every new dependency in the PR.
- **Vet before adding:** maintenance, license (permissive only: MIT/Apache-2.0/BSD), security advisories, bundle size, transitive footprint.
- **Pin versions** (lockfile committed). No floating `^`/`latest` in CI-critical deps without lockfile.
- **No deprecated/unmaintained** packages. No packages that duplicate existing capability.
- **Approved core stack** (do not swap without approval): React, TypeScript, Tailwind, React Native/Expo, `@supabase/supabase-js`, Zod, TanStack Query, React Hook Form, Vitest/Jest, Playwright. Server utilities run on Deno (Edge Functions) / Node (workers).
- **Security scanning** (`npm audit`/Snyk/Dependabot) in CI; high/critical vulns block merge.

## Security Defaults
- **Deny-by-default** everywhere. Enable + **FORCE** RLS on every business table; write policies before exposing a table.
- **Secrets** only via environment/secret manager — never in code, client bundles, logs, or git. `.env` git-ignored; provide `.env.example`.
- **Two Supabase keys:** `anon` (client, RLS-bound) and `service_role` (server-only, bypasses RLS — guard usage explicitly).
- **Validate & sanitize** all input (Zod); parameterized queries only (no string-built SQL).
- **AuthN:** Supabase Auth + JWT custom claims (`foundation_id`, `roles`, `school_ids`); MFA for sensitive roles.
- **Webhooks:** verify signatures + idempotency keys; reject unsigned/duplicate.
- **Transport/headers:** HTTPS only; strict CORS; CSP, HSTS, X-Frame-Options, etc.
- **PII** (NIK, contacts) minimized, access-controlled, masked in non-authorized UI; comply with UU PDP.
- **Audit** every sensitive write (append-only `audit_logs`).
- **Uploads** validated (type/size), scanned, stored under tenant-scoped paths with Storage RLS.

## Performance Requirements
- API p95 ≤ 400 ms (reads) / ≤ 800 ms (writes); web LCP ≤ 2.5 s on 4G.
- Index all FKs and RLS filter columns (`foundation_id`, `school_id`); verify with `EXPLAIN ANALYZE` on hot paths.
- Avoid N+1: batch/select-join; use PostgREST embedding or RPC.
- Heavy work (bulk invoices, PDFs, broadcasts, batch posting) is **asynchronous** via the queue, never in a request handler.
- Reports read from `account_balances`/materialized views, not by scanning all journal lines.
- Paginate all list endpoints (keyset preferred for large sets). Cache static/non-sensitive data via CDN.
- Frontend: code-split by route, lazy-load heavy modules, memoize, virtualize large tables.

## Anti-Hallucination Rules
- **Never invent** APIs, table/column names, env vars, library functions, or file paths. If unsure, **grep the codebase / read the file / check the PRD** first.
- **Verify external facts** (Supabase APIs, payment gateway contracts, **accounting standards ISAK 35 / PSAK 118**) against current official sources before relying on them. Do not state version-specific or regulatory details from memory.
- **Accounting standards are authoritative:** flag any presentation/compliance output as requiring review by a certified accountant; do not fabricate clause numbers or effective dates.
- **No fake data/results.** Never claim a test passed without running it; never paste invented command output. Report real outcomes, including failures.
- **Cite the source** (PRD section, file:line, or URL) for non-obvious decisions.
- **When blocked, say so.** Prefer "I don't know / need to verify" over a confident guess.
- **No placeholder shipping** without a `// TODO(owner): …` and a tracking note; never leave silent stubs in critical paths.

## Output Format Rules
- **Code changes** as concrete diffs/files, not prose descriptions of code.
- **Explain before large changes:** brief plan → implement → summary of what changed and why.
- **PR descriptions** include: scope, key decisions/assumptions, schema/RLS changes, security impact, test evidence, screenshots for UI.
- **Markdown** for docs; valid **Mermaid** for diagrams; fenced code blocks with language tags.
- **No secrets in any output.** Redact tokens.
- **Reference code** as `path:line`. Keep summaries tight; show the conclusion, not a wall of files.
- **Migrations** delivered as SQL files with up/down (or forward-only + documented), reviewed before apply.

## Database Migration Rules
- **All schema changes via versioned migrations** (Supabase CLI migrations, timestamped, committed). Never hand-edit production schema or rely on dashboard-only changes.
- **Forward-only in production** with explicit, tested rollback notes; destructive changes require an approved, separate, backed-up step.
- **Every migration:** is idempotent where feasible, runs in a transaction, and updates RLS policies + audit triggers for new tables in the **same** migration.
- **New business table checklist (enforced):** `id uuid` PK, audit columns (`created_at/updated_at/created_by/updated_by`), soft-delete (`deleted_at/deleted_by`), tenant columns, indexes on FKs + tenant cols, RLS enabled+forced with policies, audit trigger attached.
- **No data loss without backup + sign-off.** Rename via add-new → backfill → switch → drop-old (expand/contract), never blind drop.
- **Seed/reference data** (roles, permissions, default COA, fee categories) via dedicated, repeatable seed migrations.
- **Test migrations** on a disposable DB in CI before merge.

## Git Workflow Rules
- **Branch off the designated development branch**; never commit directly to `main`/protected branches.
- **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `chore:`, `test:`, `docs:`); imperative mood; small, cohesive commits.
- **One logical change per PR**; keep PRs reviewable (< ~400 lines net where possible).
- **Never commit secrets, `.env`, build artifacts, or large binaries.** Keep `.gitignore` current.
- **Green before merge:** lint, type-check, tests, build, security scan all pass in CI.
- **Rebase/merge cleanly**, resolve conflicts deliberately (don't blindly accept). **Do not force-push shared branches.**
- **Commit/push only when asked**; create PRs only when explicitly requested. End commit messages and PR bodies with the required session trailer.

## Documentation Rules
- **PRD is the product source of truth**; this file is the engineering contract. Keep both updated when behavior changes.
- **README** (root) + per-package READMEs: setup, scripts, architecture overview.
- **ADRs** (`docs/adr/NNNN-title.md`) for significant/irreversible architectural decisions.
- **Document every:** env var (`.env.example` + description), Edge Function (contract), RPC, RLS policy intent, and journal template (event → debit/credit).
- **API docs** generated/maintained (OpenAPI for Edge Functions where practical).
- **Inline docs** for non-obvious domain rules (especially accounting). Diagrams in Mermaid, kept in sync.
- **Changelog** maintained; migrations documented with intent and rollback.

## Testing Requirements
- **Test pyramid:** many unit tests (domain logic), focused integration tests (RPC, RLS, posting engine, payment webhook), few E2E (critical journeys).
- **Coverage:** ≥ 80% on critical domain logic (**accounting/finance**); accounting balance invariants have explicit tests.
- **RLS tests are mandatory:** automated suite impersonates each role/tenant and asserts **zero cross-tenant leakage** and correct allow/deny.
- **Every financial event** has a test proving the generated journal balances and posts to the correct accounts.
- **No merge on red.** New features ship with tests; bug fixes ship with a regression test.
- **Deterministic tests** (seeded data, frozen clock, fake payment provider). No reliance on real external services in CI.
- **E2E** (Playwright) for: login+RBAC, issue invoice → pay → journal, enter grades → report card, payroll post.

## Refactoring Rules
- **Refactor under green tests only;** behavior must not change (separate commit/PR from feature work).
- **Boy-scout rule** within scope; do not opportunistically rewrite unrelated code.
- **No big-bang rewrites.** Use expand/contract for schema and strangler-fig for modules.
- **Eliminate duplication** when a third occurrence appears (rule of three); extract shared domain logic, don't copy.
- **Preserve public contracts** (API/DB) or version them; communicate breaking changes.
- **Measure before optimizing;** keep changes reviewable and reversible.

---

# Project Context Table

| Dimension | Summary |
|-----------|---------|
| **Product** | "SIMAT" — enterprise School ERP & Management System for an education **foundation** running multiple schools: academics, finance, **automatic accounting (ISAK 35 / PSAK 118)**, HR/payroll, assets & inventory, library, communication, parent & student portals. |
| **Users** | Super Admin, Foundation Admin, Principal, Finance/Treasurer, Accounting, Admin Staff (TU), HR, Teacher, Homeroom Teacher, Librarian, Student, Parent/Guardian, Auditor (read-only). |
| **Modules** | Academic (students, teachers, employees, classes, subjects, schedules, attendance, gradebook, report cards, calendar, promotion, graduation, e-learning, assignments, exams); Finance (tuition/SPP, building/activity/uniform/custom fees, online+offline payments, receivables, cash, bank, budgeting, reconciliation); Accounting (COA, automatic journals, general journal/ledger, trial balance, financial statements, cash flow, notes, ISAK 35, PSAK 118, multi-school, multi-year); Parent Portal; Student Portal; HR (payroll, leave, attendance, slips); Asset & Inventory (incl. depreciation); Library; Communication (push, WhatsApp, email, announcements). |
| **Tech Stack** | **Frontend:** React + TypeScript + Tailwind CSS. **Mobile:** React Native / Expo (TS). **Backend:** Supabase (PostgreSQL, Auth, Storage, Realtime, Edge Functions/Deno). **DB:** PostgreSQL 15+. **State/data:** TanStack Query, React Hook Form, Zod. **Workers:** Node + queue (BullMQ) on VPS. |
| **Deployment** | Web frontend → **Vercel**. Supporting services/workers → **VPS** via **Docker** (compose). Supabase managed (or self-hosted on VPS for full control). IaC where possible. |
| **Integrations** | Payment gateway (Midtrans/Xendit/Doku abstraction), WhatsApp Business API, Email (Resend/SES), Push (FCM/APNs), object storage backups, monitoring (Prometheus/Grafana/Loki). |
| **Constraints** | Multi-tenant + multi-school + multi-academic-year; RBAC + RLS (deny-by-default); UUID PKs; audit columns + soft delete + append-only audit logs on all business tables; every financial transaction auto-generates a balanced double-entry journal; ISAK 35 (nonprofit) primary, PSAK 118-ready (effective 1 Jan 2027); UU PDP compliance; Bahasa Indonesia UI, IDR, Indonesian timezones; uptime ≥ 99.9%, RPO ≤ 5 min / RTO ≤ 1 h; ≥ 50 (target ~107) DB tables. |

---

# §1 Executive Summary

Build **SIMAT**, a production-ready, multi-tenant School ERP for an education foundation overseeing multiple schools. The system unifies academic operations, finance, and **standards-based accounting** into one platform with strict tenant isolation (PostgreSQL RLS), role-based access (RBAC), real-time updates, and omnichannel communication.

The defining capability: **every financial transaction automatically and atomically produces a balanced accounting journal**, so the foundation always has audit-ready books and ISAK 35 financial statements without manual reconciliation. Parents and students get modern web/mobile portals; staff get role-specific dashboards; the foundation gets consolidated, real-time financial visibility across all schools and academic years.

Deliver iteratively (MVP → core → advanced) on React/TypeScript/Tailwind (web), Expo (mobile), and Supabase (Postgres/Auth/Storage/Realtime/Edge Functions), deployed on Vercel + VPS/Docker. Quality bar: enterprise-grade security, ≥99.9% uptime, tested accounting invariants, and zero cross-tenant data leakage. **`docs/PRD.md` is the detailed specification; this document governs how you build it.**

---

# §2 Product Goals

1. **Operational efficiency** — cut manual admin (billing, grade entry, reporting) by ≥40–50%.
2. **Financial integrity & audit-readiness** — 100% of financial transactions journaled with double-entry; books always balance; full audit trail.
3. **Standards compliance** — ISAK 35 nonprofit financial statements out of the box; PSAK 118 presentation readiness (effective 2027) for commercial units.
4. **Transparency for parents** — ≥75% active parent adoption; real-time access to attendance, grades, bills, and online payment.
5. **Consolidation at foundation scale** — real-time multi-school, multi-academic-year reporting and consolidation.
6. **Collections** — improve on-time tuition collection to ≥92% via automated billing, reminders, and frictionless online payment.
7. **Reliability & security** — ≥99.9% uptime, RPO ≤5 min / RTO ≤1 h, zero cross-tenant leakage, UU PDP compliance.
8. **Maintainability** — modular, tested (≥80% on accounting), documented codebase enabling growth from 1 to 100+ schools without re-architecture.

---

# §3 Personas

| Persona | Goals | Pain Points (today) | Key Screens |
|---------|-------|---------------------|-------------|
| **Bu Rina — Foundation Admin** | Consolidated financial & academic oversight across schools | Data scattered across spreadsheets; late, inconsistent reports | Consolidation dashboard, financial statements, user/role mgmt |
| **Pak Anwar — Principal** | Run one school's academics & approve key actions | No real-time view of attendance/collections | School dashboard, approvals, academic reports |
| **Bu Sari — Treasurer (Finance)** | Issue bills, receive payments, manage cash/bank, reconcile | Manual matching, error-prone receipts, no instant journals | Billing, payments, cash/bank, reconciliation, aging |
| **Pak Doni — Accountant** | Produce ISAK 35 statements, close periods | Manual journaling, year-end crunch | COA, journals, ledger, trial balance, statements, closing |
| **Bu Maya — Admin Staff (TU)** | Manage students, classes, schedules, admissions | Re-keying data, schedule clashes | Student CRUD, classes, schedule builder |
| **Pak Budi — Teacher / Homeroom** | Take attendance, enter grades, manage e-learning, fill report cards | Paper registers, spreadsheet grade books | Today's classes, attendance, gradebook, report cards |
| **Bu Lestari — HR** | Payroll, leave, employee attendance | Manual payroll, posting errors | Payroll runs, slips, leave approvals |
| **Pak Imam — Librarian** | Catalog, loans, returns, fines | Manual cards, lost-book tracking | Catalog, circulation, fines |
| **Dewi — Student** | See schedule, assignments, grades, attendance | No single place for school life | Student portal (mobile) |
| **Pak Hadi — Parent** | Track child, pay tuition online, communicate | No transparency; pays via bank visits | Parent portal: child info, bills, pay, history, messages |
| **Bu Indah — Auditor** | Verify transactions & statements (read-only) | No reliable audit trail | Read-only reports + audit log |
| **Rio — Super Admin / DevOps** | Provision tenants, keep platform secure & up | — | Tenant config, monitoring, backups |

---

# §4 Features

Organized by module; **MoSCoW** tags indicate priority. Full functional requirements: `docs/PRD.md` §7 & §9.

### Academic
- Student management, guardian links, documents (**Must**)
- Teacher & employee management, teaching assignments (**Must**)
- Classes (rombel), subjects, schedule builder with clash detection (**Must**)
- Student attendance per session (**Must**)
- Gradebook (weighted components → final grade) (**Must**)
- Report cards (PDF, release workflow) (**Must**)
- Academic calendar & events (**Should**)
- Promotion & graduation (batch) (**Should**)
- E-learning (materials, assignments, submissions) (**Should**)
- Online exams (MC auto-grade, essay manual) (**Should**)

### Finance
- Fee types (SPP, building, activity, uniform, custom) & structures with discounts/scholarships & installments (**Must**)
- Bulk + individual invoice generation, scheduled recurring billing (**Must**)
- Online payments (gateway) + offline payments with allocation (**Must**)
- Student receivables with aging & reminders (**Must**)
- Cash & bank accounts, transfers, mutations (**Must**)
- Budgeting (budget vs actual) (**Should**)
- Bank reconciliation (**Should**)

### Accounting (every financial event → automatic balanced journal)
- Chart of Accounts (hierarchical, per foundation) (**Must**)
- Journal templates + automatic posting engine + manual journals (with approval) (**Must**)
- General journal, general ledger, trial balance (**Must**)
- Financial statements: position, comprehensive income (**Must**); changes in net assets, cash flow, notes (**Should**)
- Period close & closing entries (**Should**)
- Multi-school / multi-academic-year + consolidation (**Should/Could**)
- ISAK 35 presentation (**Must**); PSAK 118 dual-mode presentation (**Could**, ready for 2027)

### Parent Portal
- Child info, attendance, grades, report cards, announcements, billing, online payment, payment history, notifications, messaging (**Must** core; messaging **Should**)

### Student Portal
- Schedule, assignments (+submit), grades, attendance, announcements (**Must**)

### HR
- Employee management (**Must**); payroll + slips + posting (**Should**); leave management (**Should**); employee attendance (**Should**)

### Asset & Inventory
- Asset registry & categories, inventory tracking, maintenance, **automatic depreciation + journals** (**Should**)

### Library
- Catalog & copies, borrow/return, fines → billing (**Should**)

### Communication
- Push, email, in-app notifications & announcements (**Must**); WhatsApp integration (**Should**); segmented broadcast with templates (**Should**)

### Cross-cutting
- Multi-tenant + RBAC + RLS, audit trail, soft delete, document numbering, exports (**Must**)

---

# §5 User Stories

Format: *As a `<role>`, I want `<capability>` so that `<value>`.* Each story carries acceptance criteria (AC).

**Finance / Accounting (critical):**
- **US-FIN-01** As a **Treasurer**, I want to generate monthly SPP invoices in bulk for a grade so that billing is fast and consistent.
  - AC: select period+grade → preview count & totals → apply discounts → issue → invoices + receivables created → **journal (Dr Receivable, Cr Revenue/Unearned) auto-posted & balanced** → guardians notified.
- **US-FIN-02** As a **Parent**, I want to pay a bill online via VA/QRIS/e-wallet so that I avoid bank visits.
  - AC: pick invoice → choose method → get instructions → on gateway settlement webhook (signed, idempotent) invoice = PAID, receivable reduced, **cash receipt journal auto-posted**, receipt + notification sent — all real-time.
- **US-FIN-03** As an **Accountant**, I want every transaction to journal automatically so that books always balance and I can close fast.
  - AC: each financial event maps to a journal template; posting rejects unbalanced entries; closed periods reject new postings.
- **US-FIN-04** As an **Accountant**, I want ISAK 35 statements per period & consolidated so that the foundation is audit-ready.
  - AC: position, comprehensive income, changes in net assets (with/without restriction), cash flow, notes; comparative periods; drill-down to source.
- **US-FIN-05** As a **Treasurer**, I want to record offline payments with proof so that manual transfers are tracked and journaled.

**Academic:**
- **US-ACA-01** As a **Teacher**, I want to take attendance per session so that parents see it in real time.
- **US-ACA-02** As a **Teacher**, I want to enter weighted grade components so that final grades compute automatically.
- **US-ACA-03** As a **Homeroom Teacher**, I want to finalize and release report cards (PDF) after approval.
- **US-ACA-04** As **Admin Staff**, I want a schedule builder that detects teacher/room/class clashes.
- **US-ACA-05** As a **Student**, I want to submit assignments and see grades & attendance on mobile.

**HR / Assets / Library:**
- **US-HR-01** As **HR**, I want to run payroll, generate slips, and post salary expense/payable journals.
- **US-HR-02** As an **Employee**, I want to request leave and track my balance.
- **US-AST-01** As **Admin Staff**, I want monthly automatic depreciation with journals.
- **US-LIB-01** As a **Librarian**, I want overdue fines to become billable items linked to the student.

**Platform / Security:**
- **US-SYS-01** As a **Foundation Admin**, I want to manage users, roles, and per-school access so that least privilege is enforced.
- **US-SYS-02** As an **Auditor**, I want a complete, immutable audit trail of sensitive changes.
- **US-SYS-03** As any user, I must only ever see data within my tenant/school scope (RLS), with zero leakage.

---

# §6 Information Architecture

Mirror of PRD §12. Top-level navigation adapts to role (RBAC-driven menu).

```
SIMAT
├── Dashboard (role-specific)
├── Academic        → Students · Teachers/Employees · Classes · Subjects · Schedules ·
│                      Attendance · Gradebook · Report Cards · Calendar · Promotion/Graduation ·
│                      E-learning (Materials · Assignments · Exams)
├── Finance         → Fee Types/Structures · Invoices · Payments · Receivables ·
│                      Cash & Bank · Budgeting · Reconciliation
├── Accounting      → COA · Journals (Auto/Manual) · General Ledger · Trial Balance ·
│                      Financial Statements · Period Close
├── HR              → Employees · Payroll · Leave · Attendance · Salary Slips
├── Assets & Inventory → Assets · Inventory · Maintenance · Depreciation
├── Library         → Catalog · Circulation · Fines
├── Communication   → Announcements · Notifications · Messages · Broadcast
├── Parent Portal   (mobile-first): Child · Attendance · Grades · Report Cards · Bills · Pay · History · Messages
├── Student Portal  (mobile-first): Schedule · Assignments · Grades · Attendance · Announcements
└── Administration  → Foundation & Schools · Users & Roles · Academic Years · Settings · Integrations · Audit Log
```

**URL conventions (web):** `/{module}/{resource}/{id}` (e.g., `/finance/invoices/:id`); tenant/school context from auth claims + a school switcher. Deep links respect RLS.

---

# §7 UX Principles

1. **Clarity over density.** Role-tailored dashboards surface the few numbers that matter; progressive disclosure for detail.
2. **Mobile-first for portals.** Parent/Student experiences designed for phones first; staff tools responsive.
3. **Speed perceived & real.** Optimistic UI for safe actions, skeletons, real-time updates; never block on long jobs (queue + notify).
4. **Trust in money flows.** Payments and journals show clear status, amounts in IDR with thousands separators, confirmations, and receipts; destructive/irreversible actions require explicit confirmation.
5. **Forms that forgive.** Inline validation (Zod-driven), autosave drafts where sensible, clear error messages in Bahasa Indonesia.
6. **Consistency.** One design system (Tailwind tokens + component library); consistent spacing, typography, colors, iconography, empty/loading/error states.
7. **Accessibility (WCAG 2.1 AA).** Sufficient contrast, keyboard navigation, labels/ARIA, focus management, reduced-motion support.
8. **Localization.** Bahasa Indonesia copy, Indonesian date/number/currency formats, correct timezone display.
9. **Feedback always.** Every action yields visible feedback (toast/inline/status); no dead ends — provide next steps and recovery.
10. **Safe by default.** Hide controls the user lacks permission for; confirm before tenant-wide or financial actions.

---

# §8 Database Models

Full catalog (~107 tables, grouped) and detailed columns: **`docs/PRD.md` §16–§18**. Below are the binding conventions and core model contracts the assistant must implement exactly.

### Mandatory conventions (every business table)
- `id uuid primary key default gen_random_uuid()`
- `created_at timestamptz not null default now()`, `updated_at timestamptz not null default now()`
- `created_by uuid references profiles(id)`, `updated_by uuid references profiles(id)`
- `deleted_at timestamptz`, `deleted_by uuid` (soft delete; active = `deleted_at is null`)
- Tenant columns: `foundation_id uuid not null` (+ `school_id`, `academic_year_id` where applicable)
- Money: `numeric(18,2)`; times: `timestamptz` (UTC); enums via PG enum or `check` + reference table
- Indexes on every FK and on `foundation_id`/`school_id`
- RLS enabled + **forced**, with policies; `set_updated_at` + `fn_audit_row` triggers attached

### Core domains (13)
1. **Tenancy & Identity** — `foundations`, `schools`, `academic_years`, `semesters`, `profiles`, `roles`, `permissions`, `role_permissions`, `user_roles`, `user_school_access`
2. **People** — `students`, `guardians`, `student_guardians`, `teachers`, `employees`, `departments`, `job_positions`
3. **Academic Structure** — `grade_levels`, `classes`, `class_members`, `subjects`, `class_subjects`, `rooms`, `schedules`, `academic_calendars`, `calendar_events`
4. **Attendance & Assessment** — `attendance_sessions`, `student_attendances`, `assessment_types`, `assessments`, `grades`, `gradebook_settings`, `report_cards`, `report_card_lines`, `promotions`, `graduations`
5. **E-Learning** — `courses`, `course_modules`, `course_materials`, `assignments`, `assignment_submissions`, `exams`, `exam_questions`, `exam_attempts`, `exam_answers`
6. **Finance (Billing & Cash)** — `fee_categories`, `fee_structures`, `fee_structure_items`, `invoices`, `invoice_items`, `payments`, `payment_allocations`, `receivables`, `cash_bank_accounts`, `cash_bank_transactions`, `budgets`, `budget_lines`, `bank_reconciliations`, `bank_reconciliation_lines`
7. **Payment Gateway** — `payment_gateway_configs`, `payment_gateway_transactions`, `payment_callbacks`
8. **Accounting** — `fiscal_years`, `accounting_periods`, `chart_of_accounts`, `journal_templates`, `journal_template_lines`, `journals`, `journal_lines`, `account_balances`, `closing_entries`
9. **HR & Payroll** — `salary_components`, `employee_salary_structures`, `payroll_runs`, `payroll_items`, `payroll_item_details`, `salary_slips`, `leave_types`, `leave_requests`, `employee_attendances`
10. **Asset & Inventory** — `asset_categories`, `assets`, `asset_maintenances`, `asset_depreciations`, `inventory_locations`, `inventory_items`, `inventory_transactions`
11. **Library** — `book_categories`, `books`, `book_copies`, `library_members`, `book_loans`, `library_fines`
12. **Communication** — `announcements`, `notifications`, `notification_templates`, `message_threads`, `messages`, `device_tokens`, `whatsapp_logs`, `email_logs`
13. **System & Audit** — `audit_logs` (append-only), `activity_logs`, `settings`, `attachments`, `document_sequences`, `integration_configs`

### Critical invariants (enforce in DB)
- `journal_lines`: `check (debit >= 0 and credit >= 0 and not (debit > 0 and credit > 0))`; per-journal deferred check `sum(debit) = sum(credit)`.
- Postings only to `chart_of_accounts.is_postable = true`; rejected on `accounting_periods.status in ('closed','locked')`.
- Document numbers via `document_sequences` + `next_document_number()` (unique per school/period).
- `payment_callbacks.idempotency_key` unique (webhook idempotency).
- `chart_of_accounts.parent_id` self-FK (hierarchy); `net_asset_restriction` + `pnl_category` attributes drive ISAK 35 / PSAK 118 presentation.

---

# §9 API Design

**Principles** (full contract: PRD §19):
- **Auto REST via PostgREST** for CRUD — security enforced by RLS, not by the API layer.
- **Edge Functions (Deno/TS)** for logic needing secrets/orchestration: `create-payment`, `payment-webhook`, `issue-invoices`, `payroll-post`, `reports/*`, `notifications/broadcast`, `generate-report-card`.
- **RPC (Postgres functions)** for atomic, transactional operations: `fn_issue_invoices_batch`, `fn_allocate_payment`, `fn_post_journal`, `fn_close_period`, `fn_run_depreciation`.
- **Realtime** channels for status changes (invoice, attendance, notifications).

**Conventions:** `Authorization: Bearer <JWT>` + `apikey`; versioned Edge routes `/v1/...`; uniform error `{ error: { code, message, details } }`; `Idempotency-Key` for payments; pagination `limit/offset` or keyset; validate all inputs with Zod at the function boundary.

**Representative endpoints:**
| Method | Path | Purpose | Guard |
|--------|------|---------|-------|
| GET | `/rest/v1/students?school_id=eq.<id>` | List students | RLS + `student.read` |
| POST | `/functions/v1/issue-invoices` | Bulk invoice generation | `invoice.create` |
| POST | `/functions/v1/create-payment` | Start gateway payment (idempotent) | `payment.create` |
| POST | `/functions/v1/payment-webhook` | Gateway callback | Signature + idempotency |
| POST | `/rest/v1/rpc/fn_post_journal` | Post manual journal | `journal.post` |
| GET | `/functions/v1/reports/trial-balance?period=<id>` | Trial balance | `report.read` |
| GET | `/functions/v1/reports/financial-position?period=<id>` | ISAK 35 position | `report.read` |
| POST | `/functions/v1/payroll-post` | Post payroll run | `payroll.post` |

**Rules:** never return data the caller can't access (rely on RLS, double-check in functions using `service_role`); never expose `service_role` to clients; webhooks must verify signature **before** any DB write; all money mutations are idempotent and wrapped in a single DB transaction with the journal.

---

# §10 Frontend Architecture

- **Stack:** React 18 + TypeScript (`strict`), Vite, Tailwind CSS, React Router; **TanStack Query** for server state, **React Hook Form + Zod** for forms, lightweight store (Zustand/Context) only for cross-cutting UI state.
- **Structure (feature-based):**
  ```
  src/
    app/            # router, providers, layout shells
    features/       # finance/, academic/, accounting/, hr/, portal-parent/, ...
      <feature>/
        components/ pages/ hooks/ api/ schemas/ types/
    components/     # shared design-system components
    lib/            # supabase client, query client, formatters, rbac helpers
    hooks/          # shared hooks
    types/          # shared/domain types (generated from DB where possible)
    config/ styles/ test/
  ```
- **Data layer:** a single typed Supabase client; **generated DB types** (`supabase gen types typescript`) as the source of truth for shapes; query hooks per feature (`useInvoices`, `usePostPayment`).
- **RBAC in UI:** permission-aware components (`<Can permission="invoice.create">`); menu/routes derived from claims; UI guards are UX only — **never** the security boundary.
- **State & caching:** server state via Query (stale-while-revalidate, optimistic updates for safe actions, invalidation on mutation); Realtime subscriptions update caches.
- **Design system:** Tailwind tokens (colors, spacing, typography), shared primitives (Button, Input, Table, Modal, Toast, EmptyState, ErrorState, Skeleton); consistent IDR/date formatters; i18n-ready copy (Bahasa Indonesia).
- **Performance:** route-level code splitting, lazy heavy modules (reports, charts), table virtualization, memoization; LCP ≤ 2.5 s.
- **Errors & boundaries:** global error boundary, query error handling, typed API errors surfaced as friendly messages.
- **Mobile (Expo):** shared domain logic/types and API layer in a workspace package; React Native screens for portals; push via Expo Notifications → FCM/APNs; offline-friendly attendance (Phase 3).

---

# §11 Backend Architecture

- **Backbone:** Supabase = PostgreSQL + Auth + Storage + Realtime + Edge Functions. **Business invariants live in Postgres** (constraints, triggers, PL/pgSQL functions); Edge Functions orchestrate and integrate.
- **Layering:**
  - **Data & invariants:** schema, RLS, triggers (`set_updated_at`, `fn_audit_row`), posting engine (`fn_post_journal_from_event`), document numbering.
  - **Application/orchestration:** Edge Functions (payments, webhooks, batch jobs, reports, notifications, PDF) — validate input (Zod), check permissions, call RPC, integrate external APIs with secrets.
  - **Workers (VPS/Docker):** queue consumers (BullMQ) for scheduled/long jobs: recurring SPP billing (cron), monthly depreciation, broadcast (WA/email), settlement reconciliation, materialized-view refresh, PDF batches.
- **Accounting engine (heart of the system):** event tables → triggers → `fn_post_journal_from_event` builds lines from `journal_templates`, asserts balance, writes `journals`+`journal_lines`, refreshes `account_balances`; corrections via reversing journals (never destructive). See PRD §24.
- **Reporting:** materialized views + `account_balances` aggregation; functions map COA attributes to statement sections (ISAK 35 / PSAK 118); drill-down to source documents.
- **Integration abstractions:** `PaymentProvider` interface (Midtrans/Xendit/Doku), notification router (push/email/WA), all keyed by `integration_configs`/`payment_gateway_configs` with encrypted secrets.
- **Concurrency & consistency:** money mutations in single DB transactions; idempotency keys for external effects; advisory locks for sequence generation; periods lock to prevent backdated posting.

---

# §12 Infrastructure Architecture

- **Frontend hosting:** **Vercel** (web) — SSR/ISR, CDN, preview deploys per PR.
- **Backend platform:** **Supabase** (managed) or self-hosted Supabase on **VPS** for data-residency/control; PostgreSQL 15+ with PITR.
- **Supporting services:** **VPS + Docker Compose** running: queue (Redis + BullMQ), workers, WhatsApp gateway, PDF renderer, cron scheduler, and observability stack (Prometheus, Grafana, Loki).
- **Networking & security:** HTTPS everywhere, strict CORS, WAF/rate-limiting at edge; VPS firewall, key-only SSH, fail2ban, non-root containers, image scanning.
- **Secrets:** managed via platform env/secret manager (Vercel/Supabase) and a vault for VPS; never in images or repo.
- **Environments:** `local` → `staging` → `production`, each with isolated Supabase project, DB, and credentials; production data never used in lower envs (use anonymized seeds).
- **Topology:**
  ```
  Browser/Mobile ── HTTPS/WSS ──> Vercel (web) + Supabase (API/Auth/Realtime/Storage/Edge) ── SQL ──> PostgreSQL (RLS, triggers)
                                          │ webhook                       ▲ outbound
                                          ▼                               │
                                  Payment Gateway            VPS/Docker (workers, queue, WA, PDF, cron, monitoring)
  ```
- **IaC & repeatability:** Dockerfiles + compose committed; infra config as code; one-command local bootstrap; documented provisioning runbook.

---

# §13 Environment Setup

**Prerequisites:** Node LTS, pnpm (or npm), Docker + Docker Compose, Supabase CLI, Deno (for Edge Functions), Git.

**Repository layout (monorepo):**
```
sistemsekolah/
├── apps/
│   ├── web/            # React + Vite + Tailwind (Vercel)
│   └── mobile/         # React Native / Expo
├── packages/
│   ├── core/           # shared domain types, schemas (Zod), utils, formatters
│   └── api-client/     # typed Supabase client wrappers, query hooks
├── supabase/
│   ├── migrations/     # timestamped SQL migrations (schema + RLS + triggers + seeds)
│   ├── functions/      # Edge Functions (Deno/TS)
│   └── seed/           # roles, permissions, default COA, fee categories
├── workers/            # Node + BullMQ jobs (Docker)
├── infra/              # docker-compose, Dockerfiles, observability config
├── docs/               # PRD.md, INITIALIZATION_PROMPT.md, adr/, api/
└── .github/workflows/  # CI/CD
```

**Bootstrap steps (must be reproducible):**
1. `cp .env.example .env` and fill values (never commit `.env`).
2. `supabase start` (local Postgres/Auth/Storage) → `supabase db reset` (applies migrations + seeds).
3. `pnpm install` at root.
4. `supabase functions serve` (Edge Functions) + `docker compose -f infra/docker-compose.yml up` (queue/workers/monitoring).
5. `pnpm --filter web dev` and/or `pnpm --filter mobile start`.
6. `supabase gen types typescript --local > packages/core/src/db-types.ts` to refresh DB types after schema changes.

**Required env vars (documented in `.env.example`):** `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (server only), `DATABASE_URL`, `PAYMENT_PROVIDER`, `PAYMENT_SERVER_KEY`/`PAYMENT_CLIENT_KEY`, `PAYMENT_WEBHOOK_SECRET`, `WA_API_URL`/`WA_API_TOKEN`, `EMAIL_API_KEY`, `FCM_*`/`APNS_*`, `REDIS_URL`, `SENTRY_DSN`. Each documented with purpose and scope.

---

# §14 Testing Strategy

- **Pyramid:** unit (domain logic, fast, majority) → integration (RPC, RLS, posting engine, payment webhook, report generation) → E2E (Playwright, critical journeys only).
- **Tooling:** Vitest/Jest (unit/integration), Playwright (web E2E), Supabase local + a disposable test DB seeded deterministically; fake `PaymentProvider`; frozen clock for date logic.
- **Mandatory test suites:**
  - **RLS isolation:** impersonate each role × tenant; assert **zero cross-tenant leakage** and correct allow/deny on every business table.
  - **Accounting invariants:** every financial event produces a balanced journal hitting correct accounts; unbalanced postings are rejected; closed periods reject postings; reversals balance.
  - **Payment flow:** create-payment → signed webhook (idempotent, replay-safe) → invoice PAID + receipt journal + receivable reduced.
  - **Document numbering:** concurrent issuance yields unique sequential numbers.
- **Coverage gates:** ≥ 80% on finance/accounting domain; PR fails CI if critical-path coverage drops.
- **Quality rules:** deterministic (no real external calls in CI), independent (no shared mutable state), regression test required for every bug fix, no merge on red.
- **Non-functional checks:** Lighthouse/LCP budget on web; basic load test against NFR-03/04 before major releases.

---

# §15 CI/CD Strategy

- **CI (every PR):** install → lint (ESLint) → type-check (`tsc --noEmit`) → unit+integration tests → spin up ephemeral Supabase, **apply migrations**, run **RLS + accounting + payment** suites → build web & mobile (typecheck/bundle) → **security scans** (dependency audit, secret scan, SAST) → upload coverage. **All green required to merge.**
- **Migration safety:** migrations applied to a throwaway DB in CI; forward + documented rollback verified; destructive migrations flagged for manual approval.
- **CD:**
  - **Web → Vercel:** preview deploy per PR; production deploy on merge to the release branch.
  - **Edge Functions → Supabase:** deployed via CLI in pipeline after migrations succeed.
  - **DB migrations → Supabase:** applied via pipeline with approval gate to staging then production; **migrate before deploying code that depends on it** (expand/contract).
  - **Workers → VPS/Docker:** build image → scan → push → deploy via compose with health checks and rollback on failure.
- **Promotion path:** `local → staging (auto) → production (manual approval)`; smoke tests post-deploy; automatic rollback on health-check failure.
- **Secrets** injected from the platform/secret manager per environment; never in pipeline logs.
- **Observability hooks:** deploy markers to monitoring; alert on error-rate regression post-deploy.

---

# §16 Security Strategy

(See PRD §31 for the full set; binding essentials below.)
- **Tenant isolation:** RLS enabled + **FORCED** on all business tables; deny-by-default policies; automated leakage tests in CI.
- **AuthN/Z:** Supabase Auth + JWT custom claims (`foundation_id`, `roles`, `school_ids`); MFA for `SUPERADMIN`/`FOUNDATION_ADMIN`/`FINANCE`/`ACCOUNTING`/`HR`; RBAC via `permissions`/`role_permissions`; separation of duties + approval workflows on money paths.
- **Secrets & keys:** secret manager only; `anon` vs `service_role` strictly separated; key rotation; encrypted integration credentials.
- **Input & transport:** Zod validation, parameterized SQL, sanitized uploads (type/size/AV) under tenant-scoped Storage paths with Storage RLS; HTTPS, strict CORS, CSP/HSTS, rate-limiting.
- **Webhooks:** signature verification + idempotency before any write.
- **Auditing:** append-only `audit_logs` for all sensitive writes + auth events; optional hash-chaining for financial logs; 7-year retention.
- **Privacy:** UU PDP compliance, data minimization, PII masking, subject-rights handling.
- **Operational security:** dependency/secret/SAST scanning in CI, hardened VPS/containers, periodic pentest, RLS review on every schema change, incident runbook.

---

# Scaffold Plan

Build in three phases. **Do not start a phase until the previous phase's checklist is complete and green.** Each checkbox is a deliverable; treat unchecked items as blocking.

## Phase 1 — Project Foundation
**Goal:** a secure, multi-tenant skeleton with auth, RLS, the accounting engine kernel, and end-to-end billing→payment→journal for one foundation/school.

**Checklist:**
- [ ] Initialize monorepo (apps/web, apps/mobile, packages/core, packages/api-client, supabase, workers, infra, docs).
- [ ] Tooling: TypeScript `strict`, ESLint, Prettier, commit hooks (lint/format/typecheck), Conventional Commits, editorconfig.
- [ ] `.env.example` with all documented variables; secrets management wired; `.gitignore` complete.
- [ ] Supabase local up; migration & seed workflow working (`supabase db reset`).
- [ ] **Core schema (Tenancy & Identity):** `foundations`, `schools`, `academic_years`, `semesters`, `profiles`, `roles`, `permissions`, `role_permissions`, `user_roles`, `user_school_access` — with UUID PKs, audit cols, soft delete.
- [ ] Global DB plumbing: `set_updated_at` trigger, `fn_audit_row` + `audit_logs` (append-only), `document_sequences` + `next_document_number()`.
- [ ] **RLS framework:** helper fns (`auth.foundation_id()`, `auth.has_school()`, `auth.has_permission()`); enable+force RLS with policies on all created tables; deny-by-default.
- [ ] Supabase Auth + custom-claims hook (`foundation_id`, `roles`, `school_ids`); `handle_new_user` → `profiles`; MFA for sensitive roles.
- [ ] Seed: system roles, permission catalog, role_permissions, a demo foundation/school/academic year, default COA, default fee categories.
- [ ] **Accounting kernel:** `fiscal_years`, `accounting_periods`, `chart_of_accounts`, `journal_templates`, `journal_template_lines`, `journals`, `journal_lines`, `account_balances`; balance constraints; `fn_post_journal_from_event`; closed-period guard.
- [ ] **Minimal finance path:** `fee_categories`, `fee_structures`, `fee_structure_items`, `invoices`, `invoice_items`, `payments`, `payment_allocations`, `receivables`, `cash_bank_accounts`, `cash_bank_transactions`; triggers auto-post journals on issue & payment.
- [ ] Web app shell: Vite+React+Tailwind, router, auth flow, layout, design-system primitives, RBAC-aware nav, school switcher, IDR/date formatters.
- [ ] Generated DB types wired into client; typed Supabase client + base query hooks.
- [ ] **CI pipeline:** lint, typecheck, tests, ephemeral-DB migration apply, RLS + accounting tests, build, security scans.
- [ ] **Tests:** RLS isolation (zero leakage), accounting balance invariants, billing→payment→journal integration.
- [ ] Root README + ADRs for key decisions; this doc & PRD committed.

**Exit criteria:** A user can log in, see only their tenant's data; issuing an invoice and recording a payment each auto-post a balanced journal; CI green incl. RLS + accounting tests.

## Phase 2 — Core Modules
**Goal:** complete the MVP→core feature set: academics, portals, online payments, ISAK 35 statements, notifications, HR basics.

**Checklist:**
- [ ] **People & academic structure:** `students`, `guardians`, `student_guardians`, `teachers`, `employees`, `departments`, `job_positions`, `grade_levels`, `classes`, `class_members`, `subjects`, `class_subjects`, `rooms`, `schedules` (+ clash detection), `academic_calendars`, `calendar_events`.
- [ ] **Attendance & assessment:** `attendance_sessions`, `student_attendances`, `assessment_types`, `assessments`, `grades`, `gradebook_settings`, `report_cards`, `report_card_lines` (+ PDF generation & release workflow).
- [ ] **Finance completion:** bulk invoice generation (`fn_issue_invoices_batch` + `issue-invoices` Edge Fn, scheduled cron), discounts/scholarships, offline payments with proof, receivables aging + reminders.
- [ ] **Payment gateway:** `payment_gateway_configs`, `payment_gateway_transactions`, `payment_callbacks`; `create-payment` + signed/idempotent `payment-webhook`; full online-payment journey real-time.
- [ ] **Accounting reporting:** general journal, general ledger, trial balance; **ISAK 35** statement of financial position & comprehensive income (with drill-down); manual journals with approval.
- [ ] **Parent portal** (mobile-first): child info, attendance, grades, report cards, announcements, bills, online pay, payment history, notifications.
- [ ] **Student portal:** schedule, assignments, grades, attendance, announcements.
- [ ] **Communication:** `announcements`, `notifications`, `notification_templates`, `device_tokens`, email + push channels, notification queue + worker, broadcast (segmented).
- [ ] **HR basics:** `employees` mgmt complete; `salary_components`, `employee_salary_structures`, `payroll_runs`, `payroll_items`, `payroll_item_details`, `salary_slips`; payroll posting journals; `leave_types`, `leave_requests`; `employee_attendances`.
- [ ] **Dashboards:** role-specific dashboards backed by views/materialized views (collectibility, cashflow, attendance summary).
- [ ] **Mobile app (Expo):** auth + parent/student portal parity for core features; push notifications.
- [ ] E2E (Playwright): login+RBAC, issue→pay→journal, grades→report card, payroll post.
- [ ] Workers/cron: recurring billing, reminder notifications, MV refresh.

**Exit criteria:** End-to-end MVP runs for a real pilot; ISAK 35 position & income statements validated by an accountant; online payments post journals correctly; portals live on web + mobile; CI green with E2E.

## Phase 3 — Advanced Modules
**Goal:** enterprise depth: full ISAK 35 set + PSAK 118 readiness, consolidation, advanced finance, e-learning/exams, assets, library, advanced bank integration, scalability & SRE.

**Checklist:**
- [ ] **Full ISAK 35 set:** statement of changes in net assets (with/without restriction), cash flow, notes to financial statements; comparative periods; period close + closing entries (`closing_entries`, `fn_close_period`).
- [ ] **PSAK 118 readiness:** `pnl_category` (operating/investing/financing) presentation mode, MPM disclosure, aggregation/disaggregation config, dual-mode reporting (ISAK 35 vs PSAK 118) — verified against final DSAK-IAI standard before production use.
- [ ] **Consolidation:** multi-school, multi-academic-year consolidated statements with inter-unit elimination.
- [ ] **Advanced finance:** budgeting (`budgets`, `budget_lines`, budget vs actual), bank reconciliation (`bank_reconciliations`, `bank_reconciliation_lines`), gateway settlement auto-reconcile, multi-VA.
- [ ] **E-learning & exams:** `courses`, `course_modules`, `course_materials`, `assignments`, `assignment_submissions`, `exams`, `exam_questions`, `exam_attempts`, `exam_answers` (MC auto-grade, essay manual).
- [ ] **Promotion & graduation** batch (`promotions`, `graduations`).
- [ ] **Assets & inventory:** `asset_categories`, `assets`, `asset_maintenances`, `asset_depreciations` (auto monthly depreciation + journals via `fn_run_depreciation`), `inventory_locations`, `inventory_items`, `inventory_transactions`.
- [ ] **Library:** `book_categories`, `books`, `book_copies`, `library_members`, `book_loans`, `library_fines` (fines → billable invoices).
- [ ] **WhatsApp integration:** templates, broadcast, `whatsapp_logs`; full omnichannel router.
- [ ] **Scalability:** partition large tables (`audit_logs`, `journal_lines`, `notifications`), report read-replica/MV optimization, connection pooling, load tests vs NFR-03/04.
- [ ] **SRE & DR:** monitoring/alerting (incl. unbalanced-journal & webhook-failure alerts), tracing, backup verification + restore drills, DR game day.
- [ ] **Security hardening:** pentest, full audit review, hash-chaining for financial audit logs.
- [ ] **PPDB online** (public admissions + registration payment) — if in scope.

**Exit criteria:** Platform serves multiple schools with consolidated + PSAK 118-ready reporting; advanced finance, e-learning, assets, library live; passes pentest and DR drill; scalability targets met.

---

# Standing Rules

These rules are **permanent** and apply to every task, forever, unless a human explicitly overrides them in writing.

1. **Tenant isolation is non-negotiable.** Every business table has `foundation_id` (and `school_id` where relevant) and RLS enabled + **FORCED** with deny-by-default policies. No feature ships without passing the cross-tenant leakage test.
2. **Authorization lives in the database (RLS), not the client.** Treat web/mobile as untrusted. UI permission checks are UX only.
3. **Every financial transaction auto-generates a balanced double-entry journal,** atomically, in the same DB transaction. Unbalanced postings are impossible (DB-enforced). Corrections use reversing journals — **never** edit or delete posted journals.
4. **Money is `numeric(18,2)`/integer minor units — never floating point.** Format only at the view layer; currency is IDR.
5. **Every table uses a UUID primary key** and includes `created_at`, `updated_at`, `created_by`, `updated_by`, and soft-delete (`deleted_at`, `deleted_by`). Never hard-delete from the UI.
6. **All sensitive writes are audited** to an append-only `audit_logs` (and auth events). Audit data is never mutated or deleted by application code.
7. **All schema changes go through versioned, reviewed migrations** that also add RLS policies + audit triggers for new tables. No manual/dashboard-only schema changes; tested on a disposable DB in CI.
8. **Secrets never touch code, client bundles, logs, or git.** `service_role` is server-only. Use the secret manager; commit only `.env.example`.
9. **Validate all input at the boundary with Zod; use parameterized SQL only.** Never trust client data.
10. **Verify external & regulatory facts against current official sources** (Supabase, payment gateway, **ISAK 35 / PSAK 118**) before relying on them. Never invent APIs, columns, env vars, or standard clauses. Flag accounting output for certified-accountant review.
11. **Report reality.** Never claim success/tests passing without running them; surface failures and unknowns plainly. No fabricated output.
12. **No merge on red.** Lint, type-check, tests (incl. RLS + accounting), build, and security scans must pass. New features include tests; bug fixes include a regression test; ≥80% coverage on finance/accounting.
13. **Smallest correct change; no unrequested scope, libraries, or abstractions.** Match surrounding code style. Refactor only under green tests, separately from features.
14. **Irreversible/outward-facing actions require explicit authorization** (data deletion, schema drops, production deploy, real notifications, money movement). Default to dry-run/sandbox; idempotency keys for external effects.
15. **Long/heavy work is asynchronous** (queue + notify), never inside a request handler. Reports read from `account_balances`/materialized views.
16. **Closed accounting periods are immutable.** Postings to `closed`/`locked` periods are rejected; backdating is prevented.
17. **Keep the docs true.** Update PRD, this contract, ADRs, `.env.example`, and API docs whenever behavior or schema changes. PRD = product truth; this file = engineering truth.
18. **Commit/push only when asked; open PRs only when explicitly requested.** Work on the designated development branch; never force-push shared branches; append the required session trailer to commits/PR bodies.
19. **Localization & accessibility are requirements, not extras:** Bahasa Indonesia UI, IDR & Indonesian date/time formats, correct timezones; WCAG 2.1 AA.
20. **When two binding rules conflict, stop and ask.** Security and correctness outrank convenience, speed, and feature scope every time.

---

> **This document is the single source of truth for how SIMAT is built.** Read the AI Operating Contract and Standing Rules before each significant unit of work. Where product detail is needed, consult `docs/PRD.md`. When in doubt, prefer safety, ask, and verify.
