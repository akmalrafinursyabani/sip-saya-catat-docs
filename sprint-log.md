# Sprint Log — Sip Saya Catat

Lightweight Agile daily check-ins, Sprint Reviews, and Retrospectives.

---

## Sprint 0 — SDD Specifications & Agile Setup (Day 1)
- **Completed:**
  - Approved `spec-mvp.md` (Local-First Android + Optional Email JWT Sync, Soft Green WCAG 2.1 AA design tokens, EN/ID localization, 2-week Sprint plan).
  - Approved `api-contract.yaml` (OpenAPI 3.0.3 on Port `1411`, JSON Blocks/Spans, Notion-style error envelopes, Last-Write-Wins `/notes/sync`).
  - Approved `architecture.md` (Android Clean Architecture + Room/StateFlow, Node.js 3-layer Express + Prisma, React + Tailwind CSS, per-repo GitHub Actions CI/CD).
  - Created unified GitHub Projects Kanban board ([Projects #1](https://github.com/users/akmalrafinursyabani/projects/1)) with cross-repo Auto-add workflows.
  - Connected all 4 repositories (`docs`, `api`, `android`, `web`).

---

## Sprint 1 Issue Backlog (Created on GitHub)

All Sprint 1 issues are live on GitHub (labeled `sprint-1`) and linked to [Sip Saya Catat Kanban Board](https://github.com/users/akmalrafinursyabani/projects/1):

### In `sip-saya-catat-android`
1. [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/1) — `[US-03] Rename package to id.akmal.sipsayacatat, Soft Green M3 A11y theme & EN/ID strings`
2. [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/2) — `[US-03] Set up Room local database & reactive Note List screen (StateFlow)`
3. [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/3) — `[US-04/US-05] Implement pure-Kotlin Rich-Text Block/Span engine & JUnit tests`
4. [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/4) — `[US-04/US-05] Build Compose Note Editor & 48dp A11y formatting toolbar`
5. [#5](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/5) — `[US-14] Add Android GitHub Actions CI workflow`

### In `sip-saya-catat-api`
6. [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/1) — `[US-06] Bootstrap Express (Port 1411), Prisma SQLite & Email/Password JWT Auth`
7. [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/2) — `[US-07] Implement protected Notes CRUD, Zod block validation & Notion-style error handler`
8. [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/3) — `[US-08] Implement POST /api/v1/notes/sync (Last-Write-Wins) & Supertest suite`
9. [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/4) — `[US-14] Add API GitHub Actions CI workflow`
