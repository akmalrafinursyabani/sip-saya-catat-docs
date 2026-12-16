# QA Test Plan — Sip Saya Catat (`v0.1.0-mvp` → Sprint 3)

> **Owner:** Akmal Rafi Nursyabani
> **Related Docs:** [requirements.md](../requirements.md) | [designs.md](../designs.md) | [api-contract.yaml](../api-contract.yaml) | [test-cases.md](./test-cases.md) | [bug-reports.md](./bug-reports.md)

---

## 1. Objective
Verify that **Sip Saya Catat** delivers reliable **Local-First note-taking**, **lossless rich-text formatting**, **secure two-way Last-Write-Wins (LWW) cloud sync**, and **accessible UX guards** across Android, Backend API, and React Web — with zero critical regressions before every release.

---

## 2. Scope

### In Scope (MVP + Sprint 3)
- **Authentication & Multi-Account Safety:** Registration, login, session restore (`/auth/me`), wrong-credential handling, session expiry, sign-out confirmation, and Room cache isolation on account switch.
- **Note CRUD & Search:** Create, read, edit, debounced auto-save, search (title + body snippet highlighting), sort (`Latest` / `Oldest`), and bilingual EN/ID date formatting.
- **Structured Rich-Text Editor:** `H1–H3`, `Body`, `•` / `1.` / `a.` auto-lists, inline `Bold` / `Italic` / `Underline`, keyboard shortcuts (`Ctrl/Cmd + B/I/U`), cross-block selection (`Shift + Arrow`), and multi-line paste.
- **Destructive Action Guard:** 2-second left-to-right animated Delete Confirmation Dialog on both Android (Home + Editor) and Web (Sidebar + Editor), plus Back/Esc/Cancel safety.
- **Two-Way LWW Cloud Sync & Security:** First-login auto-upload, delta cursor sync, soft-delete tombstones, and cross-account isolation (IDOR prevention).
- **Responsive & Accessibility UX:** WCAG 2.1 AA Soft Green Light/Dark/System themes, `48dp`/`44px` touch targets, and Mobile Master-Detail navigation (`390×844`).

### Out of Scope (Parked for Sprint 4+)
- 7-Day Trash/Bin restore & auto-purge.
- Trello-style visual boards and color tags.
- Production cloud load/stress testing (PostgreSQL hosting).
- iOS / Kotlin Multiplatform targets.

---

## 3. Test Pyramid Strategy

| Layer | Target | Tools | Runs In CI? | Current Count |
| :--- | :--- | :--- | :--- | :--- |
| **1. Unit Tests** | Pure rich-text engines (`DocumentEditor`, `SpanStyleEditor`, `blockHelpers.js`), date/search/error helpers, ViewModels | Android JUnit 4 + Coroutines Test; Web Vitest | Yes (every PR) | **86 tests** (`58` Android + `28` Web) |
| **2. API Integration & Contract Tests** | REST Auth, Notes CRUD, Zod v4 validation, IDOR isolation, atomic LWW Sync | Vitest + Supertest on isolated `prisma/test.db` | Yes (every PR) | **17 tests** |
| **3. UI & E2E Automation** | Real browser user journeys (POM + Desktop & Mobile viewports) & Compose UI journeys | Playwright (Web E2E — Sprint 3 `T3.2`); Compose UI Test (`androidTest`) | Yes (Web E2E in `T3.2`; Android compile check on every PR) | Growing in Sprint 3 |

---

## 4. Test Environments

| Component | Environment Details |
| :--- | :--- |
| **Backend API** | Node.js 22 LTS, Express 5, SQLite (`dev.db` local / `test.db` isolated tests), `http://localhost:1411/api/v1` |
| **Web Dashboard** | Vite 6 + React 19 + Tailwind CSS v4 (`http://localhost:5173`), Desktop Chromium (`1280×800`) & Mobile Chromium (`390×844`) |
| **Android App** | Min SDK 30 / Target SDK 37, tested on Android Emulator (`10.0.2.2:1411`) & physical USB phone (`127.0.0.1:1411` via `adb reverse`) |

---

## 5. High-Risk Areas (Focused Regression Testing)
1. **Cross-Platform Timestamp & Serialization Drift:** JVM microseconds vs. Node.js milliseconds and Moshi null omission (`BUG-001`, `BUG-002`).
2. **Rich-Text Caret, IME & Keyboard Shortcuts:** Samsung/Gboard IME composition on Android; `Ctrl+B/I/U` `keyup` race and multi-paragraph paste layout on Web (`BUG-003`, `BUG-004`).
3. **Destructive Flows & Multi-Account Privacy:** Accidental note deletion without countdown (`BUG-005`) and lingering synced notes after switching accounts.

---

## 6. Entry & Exit Criteria

- **Entry Criteria (Ready to Test):**
  - Feature branch builds cleanly with zero lint errors (`ktlint`, `eslint`).
  - Backend `/api/v1/health` responds `200 OK` and database migrations are applied.
  - All unit & API integration tests pass locally.
- **Exit Criteria (Ready to Merge / Release):**
  - `100%` of Unit, API Integration, and Automated E2E tests pass in GitHub Actions CI.
  - **0** open `Critical / P0` or `High / P1` defects.
  - Every fixed defect has a documented Bug Report in [bug-reports.md](./bug-reports.md) and a linked automated regression test.
