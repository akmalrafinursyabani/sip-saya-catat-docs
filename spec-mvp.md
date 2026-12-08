# Product Specification & 2-Week Agile Plan — Sip Saya Catat (MVP)

> **Status:** Approved v1.1 (Sprint 0 — Spec-Driven Development)
> **Project Name:** Sip Saya Catat
> **Target Role Focus:** Android Developer Portfolio & Case Study
> **Methodology:** Agile (2 × 1-week sprints) + Spec-Driven Development (SDD) + CI/CD
> **Timeline:** 14 Days (2 Weeks)

---

## 1. Product Vision & Architecture Philosophy

**Sip Saya Catat** is a **Local-First (Offline-First)** cross-platform note-taking application combining the structured note editor of **Evernote** with the visual organization of **Trello** (introduced in post-MVP sprints).

### Core Product Flow
1. **Guest / Local-First Mode (Android):** Users can open the Android app and immediately create, format, search, and delete notes stored locally in **Room**—no account required.
2. **Optional Email Login to Sync:** When a user wants to sync notes across devices or access them on the Web Dashboard, they register/log in with **Email + Password (JWT)**.
3. **Automatic First-Login Merge:** On first login, existing local guest notes are automatically uploaded and merged into the user's cloud account using **client-generated UUIDs** and **Last-Write-Wins (LWW)** based on `updatedAt`.
4. **Web Dashboard (React.js):** Authenticated users log in with their email to view, create, edit, and delete the exact same formatted notes in the browser, synced back to Android.

### Engineering & Career Case Study Goals
1. **Spec-Driven Development (SDD):** Lock down `spec-mvp.md`, `api-contract.yaml`, and `architecture.md` before writing code.
2. **Offline-First Android Craftsmanship:** Clean Architecture / MVVM, Jetpack Compose, Room local persistence, OkHttp JWT Interceptor, sync state handling, and automated unit/UI tests.
3. **Agile Execution:** 1-week sprints, User Stories with testable Acceptance Criteria, Definition of Done (DoD), and Sprint Retrospectives tracked on one cross-repo **GitHub Projects Kanban board**.
4. **CI/CD Automation:** Clean, independent GitHub Actions workflows per repository (lint, tests, Android debug APK build, tagged release APK).

---

## 2. Repository & Workspace Strategy (Multi-Repo + SDD Hub)

Each component lives in its own Git repository inside the local `sip-saya-catat/` parent folder so CI/CD pipelines stay clean and recruiters can inspect the Android repo directly:

```text
sip-saya-catat/            (Local container folder — NOT a Git repo)
├── docs/                  → Git Repo: akmalrafinursyabani/sip-saya-catat-docs (SDD Hub & Case Study)
├── api/                   → Git Repo: akmalrafinursyabani/sip-saya-catat-api (Node.js + Express, Port 1411)
├── android/               → Git Repo: akmalrafinursyabani/sip-saya-catat-android (Kotlin + Jetpack Compose + Material 3)
└── web/                   → Git Repo: akmalrafinursyabani/sip-saya-catat-web (React.js + Vite + Tailwind CSS)
```

### Connected Repositories
- **Kanban Board (Unified):** [Sip Saya Catat GitHub Project](https://github.com/users/akmalrafinursyabani/projects/1)
- **Docs (SDD Hub):** [akmalrafinursyabani/sip-saya-catat-docs](https://github.com/akmalrafinursyabani/sip-saya-catat-docs)
- **API:** [akmalrafinursyabani/sip-saya-catat-api](https://github.com/akmalrafinursyabani/sip-saya-catat-api)
- **Android:** [akmalrafinursyabani/sip-saya-catat-android](https://github.com/akmalrafinursyabani/sip-saya-catat-android)
- **Web:** [akmalrafinursyabani/sip-saya-catat-web](https://github.com/akmalrafinursyabani/sip-saya-catat-web)

### Multi-Repo Guardrails
- **Single Source of Truth:** All JSON schemas and endpoints are defined in `docs/api-contract.yaml`. Code never changes a payload field until the contract is updated first.
- **Unified Agile Board:** One profile-level **GitHub Projects** Kanban board tracks issues across all 4 repos (`Backlog → To Do → In Progress → In Review → Done`) with a `Sprint` iteration field.

---

## 3. Scope & Feature Roadmap (MoSCoW)

### Must Have — MVP (Sprints 1 & 2 / Weeks 1–2)
- **Local-First Android Notes (Guest Mode):** Full Note CRUD stored locally in Room with client-generated UUIDs and soft-delete tombstones (`deletedAt`).
- **Rich-Text Editor Utilities:**
  - **Block Types:** Heading 1 (`h1`), Heading 2 (`h2`), Heading 3 (`h3`), Body (`body`).
  - **Inline Text Styles:** Bold (`bold`), Italic (`italic`), Underline (`underline`) — combinable (e.g., bold + italic + underline).
- **Structured JSON Block Format:** Single canonical representation defined in `docs/api-contract.yaml`, shared across Android, Node.js API, and React.js.
- **Email + Password Authentication (JWT):** Register & Login endpoints in Node.js (`bcrypt` + `jsonwebtoken`), optional Login screen in Android to enable sync, and Login screen in React Web Dashboard.
- **Cross-Device Sync Engine:** Dedicated `POST /api/v1/notes/sync` endpoint using **Last-Write-Wins (`updatedAt`)** + automatic upload of local guest notes upon first login.
- **Web Dashboard (React.js):** Beginner-friendly Vite + React web app with Email Login, Note List sidebar, and Rich-Text Block Editor.
- **CI/CD Pipelines (GitHub Actions):** PR checks (lint, unit tests, builds) in each repo + tagged Android APK release artifact.

### Should / Could Have — Post-MVP Backlog (Sprint 3+)
- **Sprint 3 (Evernote Depth):**
  - Checklist blocks (`type: "checklist"`, `checked: boolean`).
  - Note pinning, tags/folders, and background periodic sync (`WorkManager` on Android).
  - Refresh tokens / password reset flow.
- **Sprint 4 (Trello + Android Widgets):**
  - Kanban Board view (columns like *To Do / In Progress / Done* linking directly to notes as cards).
  - Android Home Screen Widget using **Jetpack Glance**.

### Won't Have in MVP (Explicit Non-Goals)
- Real-time collaborative editing (WebSockets / CRDT).
- Email OTP / SMTP verification service.
- Image, file, or audio attachments.
- Push notifications or Google Play Store publishing.

---

## 4. Core Content Model: Structured JSON Blocks

Every note's body is stored as an ordered array of typed blocks containing inline styled text spans. This maps cleanly to **Jetpack Compose** (`AnnotatedString` + `SpanStyle`) and **React.js** (`<h1>–<h3>`, `<p>`, `<span>`).

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Sprint 1 Kickoff",
  "blocks": [
    {
      "id": "blk_1",
      "type": "h1",
      "spans": [
        { "text": "Meeting Agenda", "styles": [] }
      ]
    },
    {
      "id": "blk_2",
      "type": "body",
      "spans": [
        { "text": "Finalize the ", "styles": [] },
        { "text": "API contract", "styles": ["bold", "underline"] },
        { "text": " before ", "styles": [] },
        { "text": "Day 2", "styles": ["italic"] },
        { "text": ".", "styles": [] }
      ]
    }
  ],
  "createdAt": "2026-12-08T14:00:00.000Z",
  "updatedAt": "2026-12-08T14:15:00.000Z",
  "deletedAt": null
}
```

### Sync & Local-First Rules
- **Client-Generated UUID (`id`):** Android generates a UUID v4 immediately when creating a local guest note so the note keeps the exact same ID once synced to the cloud.
- **Soft Delete (`deletedAt`):** Deleting a note marks `deletedAt` with an ISO-8601 UTC timestamp (tombstone) rather than hard-deleting immediately, ensuring deletions propagate cleanly across Android and Web.
- **Conflict Resolution (Last-Write-Wins):** During sync, if the same note `id` was edited on two devices, the version with the newer `updatedAt` timestamp wins.

*(Full request/response schemas and validation rules live in `docs/api-contract.yaml`.)*

---

## 5. Locked Tech Stack

| Layer | Technology Choice | Key Guardrails |
| :--- | :--- | :--- |
| **Android (Primary Showcase)** | **Kotlin + Jetpack Compose + Material 3**, MVVM / Clean Architecture, Coroutines & Flow, **Room**, **Retrofit + OkHttp**, **Hilt**, DataStore | Offline-first Room as Single Source of Truth; unit tests for block/span mapper & sync logic; ktlint + JUnit CI. |
| **Backend API** | **Node.js + Express** (dev port **`1411`**), **Zod** (schema validation), **SQLite**, `bcrypt` + `jsonwebtoken` | 3-layer layout (`routes` → `controllers` → `services`); strict Zod validation against `api-contract.yaml`; Supertest API tests. |
| **Web Dashboard** | **React.js (Vite) + Tailwind CSS**, Fetch/Axios API client | Beginner-friendly component structure; renders & edits the exact same JSON blocks as Android. |
| **CI/CD** | **GitHub Actions** (1 workflow per repo) | PR checks block broken merges; tag `v*` in `android/` publishes a downloadable APK release. |

---

## 5.5 Design System, Accessibility (A11y) & Localization (EN / ID)

### Global Brand Palette — Soft Green (WCAG 2.1 AA Compliant)
Because pastel green text on white fails contrast, **Sip Saya Catat** pairs soft sage/mint surfaces with deep forest green foregrounds across both **Material 3** (Android) and **Tailwind CSS** (Web):

| Role | Light Mode Token | Contrast Check | Usage |
| :--- | :--- | :--- | :--- |
| **Primary (Action)** | `#2D6A4F` (Deep Forest Sage) + `#FFFFFF` text | **6.3:1** (AA/AAA) | Primary buttons, active icons, links |
| **Primary Container** | `#D8F3DC` (Soft Green) + `#1B4332` text | **10.7:1** (AAA) | Selected toolbar chips, soft-green accents, FAB container |
| **Subtle Surface / Tint** | `#E9F5EC` (Pale Mint) / `#95D5B2` border | — | Active note row, subtle banners, input focus ring |
| **Background / Surface** | `#FAFCFA` / `#FFFFFF` + `#1B2620` text | **15.1:1** (AAA) | Page canvas, cards, note body text |
| **Muted Text** | `#4A5D52` on `#FFFFFF` | **6.7:1** (AA) | Timestamps, secondary labels, helper hints |
| **Error Surface** | `#FDECEC` bg + `#9B1C1C` text | **7.4:1** (AAA) | Warm, readable error banners (paired with icon, never color alone) |

*(Dark theme pairs soft mint `#84D2A4` primary with deep charcoal-green `#111915` surface — **10.2:1** contrast.)*

### Accessibility (A11y) Guardrails
- **Scalable Typography:** Android uses `sp` (handles system font scaling up to 200% without clipping); Web uses `rem` (`1rem` / 16px minimum body size, `1.5–1.6` line height).
- **Touch Targets:** Minimum **`48dp × 48dp`** on Android and **`44px × 44px`** on Web for every formatting button (`H1–H3`, `Body`, `B`, `I`, `U`), note action, and FAB.
- **Semantics & Screen Readers:** Compose `contentDescription`, heading semantics, and toggleable state on formatting chips; Web semantic landmarks (`<aside>`, `<main>`), `aria-label`, `aria-pressed`, and visible keyboard `focus-visible` rings.
- **Not Color Alone:** Active formatting tools and error/sync states always combine color with borders, icons, or text labels.

### Localization (i18n) — English (`en`) & Bahasa Indonesia (`id`)
- **Android:** `res/values/strings.xml` (English) + `res/values-in/strings.xml` (Bahasa Indonesia), zero hardcoded UI strings in Composables, with in-app language toggle (`AppCompatDelegate.setApplicationLocales`).
- **Web:** Lightweight `src/i18n/en.js` + `src/i18n/id.js` dictionaries managed via reactive `LocaleContext` with an instant `EN | ID` switcher saved in `localStorage`.
- **Voice & Tone (Notion-Style, Warm & Non-Technical):**

| Scenario | English (`en`) | Bahasa Indonesia (`id`) | Clickable Action |
| :--- | :--- | :--- | :--- |
| **Missing on device (signed in)** | "This note doesn't exist on this device yet." | "Catatan ini belum ada di perangkat ini." | **Sync notes across this account** / **Sinkronkan catatan di akun ini** |
| **Missing on device (guest)** | "This note isn't saved on this device." | "Catatan ini belum tersimpan di perangkat ini." | **Sign in to sync your account** / **Masuk untuk sinkronisasi akun** |
| **Missing everywhere** | "We couldn't find this note — it may have been deleted on another device." | "Catatan tidak ditemukan — mungkin sudah dihapus di perangkat lain." | **Back to all notes** / **Kembali ke semua catatan** |
| **Offline save (Android)** | "Saved on this device — we'll sync it once you're back online." | "Tersimpan di perangkat ini — akan disinkronkan saat kamu online lagi." | — |
| **Sync success** | "All caught up! Your notes are synced across devices." | "Semua sudah rapi! Catatanmu tersinkronisasi di semua perangkat." | — |
| **Session expired** | "Your session took a little break. Sign in again to keep your notes synced." | "Sesimu sedang istirahat sebentar. Masuk lagi ya biar catatan tetap sinkron." | **Sign in** / **Masuk** |

---

## 6. MVP Epics, User Stories & Acceptance Criteria

### Epic 1: Sprint 0 — Spec, Contracts & Agile Setup
- **US-01 (SDD Specs):** As a developer, I have approved `spec-mvp.md`, `api-contract.yaml`, and `architecture.md` before writing code.
  - *AC:* JSON block schema, auth endpoints, sync contract, and error format are documented and reviewed.
- **US-02 (Repos & Kanban Board):** As a developer, I have 4 clean Git repos linked to one profile-level GitHub Projects Kanban board.
  - *AC:* Issues created from US-03 to US-15, assigned to Sprints 1–2, with Conventional Commits enabled.

### Epic 2: Local-First Android App — Jetpack Compose (Primary Showcase)
- **US-03 (Guest Mode Note List):** As an Android user, I can immediately create, view, search by title, and delete notes without creating an account.
  - *AC:* Notes persist locally in Room with UUID v4 IDs and update the UI reactively via `StateFlow`/`Flow`; UI uses the Soft Green Material 3 A11y theme, supports EN & ID localization, and handles loading, empty, and error states.
- **US-04 (Android Heading & Body Blocks):** As an Android user, I can switch any block between Heading 1, Heading 2, Heading 3, and Body from the formatting toolbar.
  - *AC:* Typography clearly differentiates `h1 > h2 > h3 > body`, updates the structured JSON block model, and persists in Room.
- **US-05 (Android Inline Formatting):** As an Android user, I can toggle **Bold**, *Italic*, and <u>Underline</u> on selected text or upcoming typed text.
  - *AC:* Active styles highlight in the toolbar; combined styles render accurately via `AnnotatedString` and serialize cleanly back to `spans[]` (covered by unit tests).

### Epic 3: Backend API — Node.js + Express
- **US-06 (Email + Password Auth):** As a user, I can register and log in with email and password to receive a JWT access token.
  - *AC:* `POST /api/v1/auth/register` hashes passwords with `bcrypt` and rejects duplicate emails (`409`); `POST /api/v1/auth/login` verifies credentials (`200` with JWT or `401`).
- **US-07 (Protected Note CRUD & Zod Validation):** As an authenticated user, I can CRUD my own notes while malformed payloads are rejected.
  - *AC:* `requireAuth` middleware enforces valid Bearer JWT (`401` if missing/invalid); users can only access their own `userId` notes; Zod rejects unknown block types or styles with `400`.
- **US-08 (Last-Write-Wins Sync Endpoint):** As a sync client, I can push local changes and pull remote changes in one request via `POST /api/v1/notes/sync`.
  - *AC:* Server merges notes using `updatedAt` (Last-Write-Wins), preserves `deletedAt` tombstones, and returns `serverTime` + all notes updated since `lastSyncedAt`.

### Epic 4: Android Cloud Sync & Optional Email Login
- **US-09 (Android Optional Email Login):** As an Android guest user, I can optionally open "Sign in to Sync" to register or log in with my email and password.
  - *AC:* JWT token is stored securely; OkHttp `AuthInterceptor` attaches `Authorization: Bearer <token>`; user can also sign out cleanly.
- **US-10 (First-Login Auto-Upload & Two-Way Sync):** As an Android user who just logged in, my existing local guest notes automatically upload to my account and sync with any cloud notes.
  - *AC:* Local notes marked `PENDING_SYNC` are pushed via `POST /api/v1/notes/sync`; newer cloud edits update Room; offline edits queue locally and sync when back online.

### Epic 5: Web Dashboard — React.js
- **US-11 (Web Email Login):** As a web user, I can register or log in with my email and password to access my synced notes.
  - *AC:* Authenticated session persists JWT, protects dashboard routes, and supports logout.
- **US-12 (Web Note List & CRUD):** As a web user, I can view all synced notes sorted by `updatedAt`, search by title, create a note, and delete a note.
  - *AC:* Reactive React state updates sidebar & editor immediately without page reloads; uses the Soft Green Tailwind A11y theme and supports EN & ID language switching.
- **US-13 (Web Block Rich-Text Editor):** As a web user, I can view and edit notes with Heading 1–3, Body, Bold, Italic, and Underline.
  - *AC:* Notes formatted on Android render identically on Web, and edits saved on Web re-open on Android with all headings and inline styles intact.

### Epic 6: Quality & CI/CD
- **US-14 (Per-Repo Automated CI):** Every Pull Request automatically runs quality gates.
  - *AC:* `api/` runs ESLint + API tests; `android/` runs ktlint + JUnit tests + `./gradlew assembleDebug`; `web/` runs ESLint + `npm run build`.
- **US-15 (Android Release CD Artifact):** Tagging a release (`v0.1.0-mvp`) in `sip-saya-catat-android` automatically builds and publishes the APK to GitHub Releases.
  - *AC:* Pushing tag `v*` triggers the release workflow and uploads a downloadable APK artifact.

---

## 7. Two-Week Agile Sprint Schedule

### Sprint 0 — SDD Specs & Setup (Day 1)
- [x] Finalize `docs/spec-mvp.md` (this document).
- [x] Draft `docs/api-contract.yaml` (OpenAPI 3.0 + JSON block rules + Sync endpoint).
- [x] Draft `docs/architecture.md` (Android Clean Architecture, Node.js 3-layer structure, React component map, CI/CD workflows).
- [x] Initialize separate Git repos inside `docs/`, `api/`, `android/`, `web/` and create the unified GitHub Projects Kanban board.

### Sprint 1 — Local-First Android App + Node.js Auth & Notes API + CI (Days 2–7)
**Sprint Goal:** *Android works completely offline in Guest Mode with full rich-text formatting (H1–H3, Body, B/I/U) persisted in Room, AND the Node.js API passes automated tests for JWT Auth, Note CRUD, and LWW Sync—both protected by GitHub Actions CI.*

| Days | Focus | Key Deliverables |
| :--- | :--- | :--- |
| **Days 2–3** | Android Local Core + CI | Clean Architecture packages, Room schema (`NoteEntity` with JSON blocks, `syncStatus`, `deletedAt`), Note List screen (Compose), Android CI workflow. |
| **Days 4–5** | Android Rich-Text Editor | Domain mapper (`JSON Blocks <-> Compose AnnotatedString`), formatting toolbar (H1–H3, Body, Bold, Italic, Underline), thorough JUnit tests for span merging/splitting & serialization. |
| **Days 6–7** | Node.js API + API CI + Sprint 1 Review | Express 3-layer setup, SQLite schema, `POST /auth/register` & `/login` (bcrypt + JWT), `requireAuth` middleware, Zod block validator, Notes CRUD + `POST /notes/sync` (LWW), Supertest suite + API CI, **Sprint 1 Review & Retro**. |

### Sprint 2 — Android Cloud Sync + React.js Web Dashboard + CD & Case Study (Days 8–14)
**Sprint Goal:** *Android guest users can sign in with email to auto-upload and sync notes with the React.js Web Dashboard seamlessly, with automated APK releases and portfolio documentation.*

| Days | Focus | Key Deliverables |
| :--- | :--- | :--- |
| **Days 8–9** | Android Login & Sync Engine | Retrofit + OkHttp JWT Interceptor, "Sign in to Sync" Compose screen, first-login auto-upload & LWW sync repository, sync unit tests. |
| **Days 10–11** | React.js Web Dashboard | Vite + React setup, Email Login/Register page, Note List sidebar + search + create/delete, Web CI workflow. |
| **Day 12** | React Rich-Text Block Editor & E2E Sync | Web block editor supporting H1–H3, Body, Bold, Italic, Underline; full Android ↔ Web round-trip sync testing. |
| **Day 13** | Android Polish & CD Release | Compose UI tests, offline/error UX polish, GitHub Actions tag release workflow (`v0.1.0-mvp` → downloadable APK). |
| **Day 14** | Sprint 2 Review, Retro & Portfolio README | Screenshots/demo GIF, architecture diagram in `docs/README.md` & `android/README.md`, **Sprint 2 Retrospective**, groom Sprint 3 backlog (Checklists & Widgets). |

---

## 8. Agile Rituals & Definition of Done (DoD)

- **Daily 5-Minute Log:** Record yesterday / today / blockers in `docs/sprint-log.md`.
- **Small PRs:** One User Story (or sub-task) per branch (`feat/...`, `fix/...`, `docs/...`), linking the GitHub Issue with `Closes #<id>` so the Kanban card auto-moves to `Done`.
- **Sprint Review & Retrospective (End of Day 7 & Day 14):** Verify every completed story against its Acceptance Criteria, then write 3 bullets (*Went well / Challenges / Improve next sprint*).

### Definition of Done (Every Story)
- [ ] Matches `spec-mvp.md` and `api-contract.yaml`.
- [ ] Unit tests written for core logic (especially block/span mapping, Zod validation, and LWW sync).
- [ ] Repo CI workflow is green.
- [ ] No secrets committed (`.env` ignored).
- [ ] GitHub Projects Kanban card moved to **Done**.
