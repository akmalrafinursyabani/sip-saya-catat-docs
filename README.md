# Sip Saya Catat — Local-First Cross-Platform Notes Case Study (`v0.1.0-mvp`)

[![Android CI](https://github.com/akmalrafinursyabani/sip-saya-catat-android/actions/workflows/ci.yml/badge.svg)](https://github.com/akmalrafinursyabani/sip-saya-catat-android/actions/workflows/ci.yml)
[![API CI](https://github.com/akmalrafinursyabani/sip-saya-catat-api/actions/workflows/ci.yml/badge.svg)](https://github.com/akmalrafinursyabani/sip-saya-catat-api/actions/workflows/ci.yml)
[![Web CI](https://github.com/akmalrafinursyabani/sip-saya-catat-web/actions/workflows/ci.yml/badge.svg)](https://github.com/akmalrafinursyabani/sip-saya-catat-web/actions/workflows/ci.yml)
[![Download Android APK v0.1.0-mvp](https://img.shields.io/badge/Android%20Release-v0.1.0--mvp%20APK-2D6A4F?logo=android&logoColor=white)](https://github.com/akmalrafinursyabani/sip-saya-catat-android/releases/tag/v0.1.0-mvp)

**Sip Saya Catat** is a **Local-First (Offline-First)** cross-platform note-taking application designed and engineered as a complete **Android Developer Portfolio Case Study** — combining Evernote-style structured rich-text editing on **Android (Jetpack Compose + Material 3)** with a synced **Node.js + Prisma REST API** and **React.js + Tailwind CSS v4 Web Dashboard**.

Built in **2 × 1-week Agile sprints** using **Spec-Driven Development (SDD)**, **1-issue-per-PR GitHub Projects Kanban**, **102 automated tests**, and **GitHub Actions CI/CD** across 4 independent repositories.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Android["Android App (Primary Showcase — Kotlin + Compose + M3)"]
        UI["Compose UI + Material 3\n(Soft Green WCAG AA, EN/ID)"]
        VM["ViewModels (StateFlow)\n+ DocumentEditor Engine"]
        ROOM["Room SQLite + Moshi\n+ DataStore Preferences"]
        SYNC["Mutex LWW Sync Engine\n(Retrofit + OkHttp + JWT)"]
        UI --> VM --> ROOM
        VM --> SYNC
    end

    subgraph API["Backend API (Node.js ESM + Express 5 — Port 1411)"]
        ROUTES["REST Routes + Zod v4\n+ JWT Auth Middleware"]
        SVC["Auth, Notes & Atomic\nLWW Sync Services"]
        DB["Prisma ORM + SQLite"]
        ROUTES --> SVC --> DB
    end

    subgraph Web["Web Dashboard (React 19 + Vite 6 + Tailwind v4 — Port 5173)"]
        WUI["Master-Detail UI + Unified\nSingle-Surface Rich Editor"]
        WCTX["Auth & Notes Context\n+ blockHelpers.js Engine"]
        WAPI["Fetch Client + JWT"]
        WUI --> WCTX --> WAPI
    end

    SYNC <-->|"POST /api/v1/notes/sync\n(LWW + Delta Cursor)"| ROUTES
    WAPI <-->|"REST CRUD + Auth\n(Shared JSON Block Contract)"| ROUTES
```

---

## Repositories & Live Engineering Metrics

| Repository | Stack | Role | Automated Quality Gate |
| :--- | :--- | :--- | :--- |
| **[sip-saya-catat-android](https://github.com/akmalrafinursyabani/sip-saya-catat-android)** | Kotlin, Jetpack Compose, Material 3, Room, Moshi, Retrofit, OkHttp, DataStore | **Primary Showcase** — Local-first mobile app, rich-text engine, LWW sync | `ktlint` + **58 JVM unit tests** + Compose UI tests + Android Lint + [`v0.1.0-mvp` APK Release](https://github.com/akmalrafinursyabani/sip-saya-catat-android/releases/tag/v0.1.0-mvp) |
| **[sip-saya-catat-api](https://github.com/akmalrafinursyabani/sip-saya-catat-api)** | Node.js (ESM), Express 5, Zod v4, Prisma, SQLite, bcrypt, JWT | Contract-driven REST API & atomic Last-Write-Wins sync engine | ESLint 10 + **17 Vitest/Supertest integration tests** |
| **[sip-saya-catat-web](https://github.com/akmalrafinursyabani/sip-saya-catat-web)** | React 19, Vite 6, Tailwind CSS v4 | Cross-platform desktop & mobile web dashboard (`89 kB` gzip) | ESLint + **27 Vitest unit tests** + Vite production build |
| **[sip-saya-catat-docs](https://github.com/akmalrafinursyabani/sip-saya-catat-docs)** | SDD Triad, OpenAPI 3.0.3, GitHub Projects Kanban | Architecture hub, contracts, sprint tracker & retrospectives | [Unified Kanban Board](https://github.com/users/akmalrafinursyabani/projects/1) |

---

## Specification Documents (SDD Triad + OpenAPI Contract)

| Document | Role | Purpose |
| :--- | :--- | :--- |
| **[requirements.md](./requirements.md)** | **WHAT** *(SSOT)* | Product vision, MoSCoW scope, Soft Green WCAG 2.1 AA palette, EN/ID jargon-free UX copy, User Stories (`US-01`–`US-15`), and Definition of Done |
| **[designs.md](./designs.md)** | **HOW** *(Technical)* | Clean Architecture layers (`id.arafindev.sipsayacatat`), Room DAO, Moshi codegen, Express 3-layer + Prisma, React + Tailwind, and CI/CD pipelines |
| **[tasks.md](./tasks.md)** | **NEXT** *(Live Tracker)* | Full Sprint 0–2 checklist linked to every GitHub Issue & PR, Sprint 0/1/2 Retrospectives, and Sprint 3 Post-MVP Backlog |
| **[api-contract.yaml](./api-contract.yaml)** | **CONTRACT** *(OpenAPI)* | OpenAPI 3.0.3 spec (Port `1411`), Structured JSON Block schema (`h1–h3`, `body`, `bullet_list`, `numbered_list`, `alpha_list`, `bold`/`italic`/`underline`), JWT Auth, and LWW Sync |
| **[qa/test-plan.md](./qa/test-plan.md)** | **QA STRATEGY** | Test Pyramid strategy, environments, high-risk regression focus, and entry/exit criteria |
| **[qa/test-cases.md](./qa/test-cases.md)** | **TEST MATRIX** | Traceable test cases (`TC-001`–`TC-018`) covering Positive, Negative, Boundary, Security (IDOR), and Regression flows |
| **[qa/bug-reports.md](./qa/bug-reports.md)** | **BUG TRACKER** | Real Sprint 1–2 defects (`BUG-001`–`BUG-005`) with Severity/Priority, Root Cause, and Regression Test links |

---

## Real Engineering Challenges Solved (Case Study Highlights)

1. **Zero Raw HTML — Canonical Structured JSON Blocks Across 3 Platforms:**
   - Instead of storing fragile platform-specific HTML, all 3 platforms share one validated JSON block/span model (`{ id, type, spans: [{ text, styles }] }`). Pure-Kotlin `DocumentEditor`/`SpanStyleEditor` on Android and pure-JS `blockHelpers.js` on Web keep formatting 100% lossless across round-trip syncs.
2. **Eliminating Compose Typing Lag & IME Resets on Real Hardware:**
   - Real-device testing on Android surfaced lag when Compose `BasicTextField` recomposed on every keystroke and reset IME composition. Isolating recomposition scopes, preserving `TextFieldValue.composition`, and unifying paragraphs into a single document surface delivered smooth 60fps typing.
3. **Fixing Cross-Runtime LWW Sync Timestamp & Null-Serialization Drift:**
   - Moshi omits `null` fields by default (failing strict Zod validation on `lastSyncedAt: null` / `deletedAt: null`), and JVM `Instant.now()` emits 6-digit microseconds while Node.js emits 3-digit milliseconds — causing synced notes to look newer locally and linger after sign-out. Fixed via `MoshiConverterFactory.create(moshi).withNullSerialization()`, `ChronoUnit.MILLIS` truncation, snapshot-based reconciliation, and multi-account Room cleanup on sign-out — all covered by targeted regression tests.
4. **Unified Single-Surface Web Editor & Mobile Master-Detail Ergonomics:**
   - Replacing per-block `contentEditable` islands with one unified `contentEditable` surface (with CSS `::before` list markers and `setBaseAndExtent` directional selection) enabled native `Shift+ArrowUp/Down` and mouse drag selection across paragraphs, while pure-CSS responsive Master-Detail (`hidden md:flex`) gave mobile browsers a native list → editor navigation flow with zero router bloat.
5. **Accessible, Calm Destructive Action Guard (Android + Web):**
   - Both Android and Web protect note deletion with a **2-second left-to-right animated danger fill confirmation dialog** (Compose dual-layer `clipRect` `Animatable` on Android; GPU-composited `clip-path` CSS animation on Web) that prevents accidental taps while letting Cancel or Back/Esc safely dismiss.

---

## Full-Stack Local Quickstart

```powershell
# 1. Start the Backend API (http://localhost:1411)
cd sip-saya-catat-api
npm ci
npx prisma migrate dev
npm run dev

# 2. Start the Web Dashboard (http://localhost:5173)
cd ..\sip-saya-catat-web
npm ci
npm run dev

# 3. Run the Android App (Android Studio or Gradle)
# - Emulator connects automatically via http://10.0.2.2:1411/api/v1/
# - Physical USB phone: set API_BASE_URL=http://127.0.0.1:1411/api/v1/ in android/local.properties
#   and run: adb reverse tcp:1411 tcp:1411
```

---

## Screenshots & Demo Captures

> Ready to drop final device captures into `assets/` (e.g., `android-home-light.png`, `android-editor-dark.png`, `android-delete-dialog.png`, `web-dashboard.png`) to showcase the live Soft Green Light/Dark themes and bilingual EN/ID UI side-by-side.
