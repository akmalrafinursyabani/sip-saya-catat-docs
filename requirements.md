# Requirements Specification (SSOT) — Sip Saya Catat (MVP)

> **Status:** Approved v1.3 (SDD — Single Source of Truth)
> **Project Name:** Sip Saya Catat
> **Target Role Focus:** Android Developer Portfolio & Case Study
> **Methodology:** Agile (2 × 1-week sprints) + Spec-Driven Development (SDD) + CI/CD
> **Companion Docs:** [designs.md](./designs.md) | [tasks.md](./tasks.md) | [api-contract.yaml](./api-contract.yaml)

---

## 1. Product Vision & Core Flow

**Sip Saya Catat** is a **Local-First (Offline-First)** cross-platform note-taking application combining the structured note editor of **Evernote** with the visual organization of **Trello** (introduced in post-MVP sprints).

### User Journey
1. **Guest / Local-First Mode (Android):** Users open the Android app and immediately create, format, search, and delete notes stored locally in **Room**—no account required.
2. **Optional Email Login to Sync:** When users want cross-device sync or Web Dashboard access, they register/log in with **Email + Password (JWT)**.
3. **Automatic First-Login Merge:** Existing local guest notes automatically upload and merge into the user's cloud account using **client-generated UUIDs** and **Last-Write-Wins (LWW)** based on `updatedAt`.
4. **Web Dashboard (React.js):** Authenticated users log in with their email to view, create, edit, and delete the exact same formatted notes in the browser, synced seamlessly back to Android.

### Engineering & Case Study Goals
- **Spec-Driven Development (SDD):** Keep `requirements.md` (WHAT), `designs.md` (HOW), `api-contract.yaml` (CONTRACT), and `tasks.md` (NEXT) aligned before writing code.
- **Offline-First Android Craftsmanship:** Clean Architecture / MVVM, Jetpack Compose + Material 3, Room local persistence, Moshi + Retrofit + OkHttp JWT Interceptor, reactive `StateFlow`, and automated unit/UI tests.
- **Agile Execution & CI/CD:** 1-week sprints tracked on one unified cross-repo GitHub Projects Kanban board with automated GitHub Actions quality gates in every repository.

---

## 2. Repository Ecosystem

Each platform lives in its own Git repository inside the local `sip-saya-catat/` parent folder:

- **Kanban Board (Unified):** [Sip Saya Catat GitHub Project](https://github.com/users/akmalrafinursyabani/projects/1)
- **Docs (SDD Hub):** [akmalrafinursyabani/sip-saya-catat-docs](https://github.com/akmalrafinursyabani/sip-saya-catat-docs)
- **Android App:** [akmalrafinursyabani/sip-saya-catat-android](https://github.com/akmalrafinursyabani/sip-saya-catat-android) *(Package: `id.arafindev.sipsayacatat`)*
- **Backend API:** [akmalrafinursyabani/sip-saya-catat-api](https://github.com/akmalrafinursyabani/sip-saya-catat-api) *(Dev Port: `1411`)*
- **Web Dashboard:** [akmalrafinursyabani/sip-saya-catat-web](https://github.com/akmalrafinursyabani/sip-saya-catat-web)

---

## 3. Scope & Feature Boundaries (MoSCoW)

### Must Have — MVP (Sprints 1 & 2 / 2 Weeks)
- **Local-First Android Notes (Guest Mode):** Full Note CRUD stored locally in Room with client-generated UUID v4 IDs and soft-delete tombstones (`deletedAt`).
- **Rich-Text Editor Utilities:**
  - **Block Types:** Heading 1 (`h1`), Heading 2 (`h2`), Heading 3 (`h3`), Body (`body`), Bullet List (`bullet_list` via `"- "`), Numbered List (`numbered_list` via `"1. "`), and Alphabetical List (`alpha_list` via `"a. "`) with toolbar toggles and Enter continuation/exit.
  - **Inline Text Styles:** Bold (`bold`), Italic (`italic`), Underline (`underline`) — combinable (e.g., bold + italic + underline).
- **Structured JSON Block Format:** Single canonical representation defined in `api-contract.yaml`, shared across Android, Node.js API, and React.js.
- **Email + Password Authentication (JWT):** Register & Login endpoints in Node.js (`bcrypt` + `jsonwebtoken`), optional Login screen in Android to enable sync, and Login screen in React Web Dashboard.
- **Cross-Device Sync Engine:** Dedicated `POST /api/v1/notes/sync` endpoint using **Last-Write-Wins (`updatedAt`)** + automatic upload of local guest notes upon first login.
- **Web Dashboard (React.js + Tailwind CSS):** Beginner-friendly Vite + React app with Email Login, reactive Note List sidebar, and Rich-Text Block Editor.
- **Accessible Soft Green Design System & EN/ID Localization:** WCAG 2.1 AA contrast & typography + full **English (`en`)** and **Bahasa Indonesia (`id`)** support across Android and Web.
- **CI/CD Pipelines (GitHub Actions):** PR checks (lint, unit tests, builds) per repo + tagged Android APK release artifact.

### Should / Could Have — Post-MVP Backlog (Sprint 3+)
- **Sprint 3 (Evernote Depth):** 7-day Gmail-style **Trash / Bin & Restore** (reusing existing `deletedAt` tombstones with zero schema migration), Checklist blocks (`type: "checklist"`, `checked: boolean`), note pinning/tags/folders, background periodic sync (`WorkManager`), refresh tokens / password reset.
- **Sprint 4 (Trello + Android Widgets):** Kanban Board view (*To Do / In Progress / Done* linking notes as cards) and Android Home Screen Widget (**Jetpack Glance**).

### Won't Have in MVP (Explicit Non-Goals)
- Real-time collaborative editing (WebSockets / CRDT).
- Email OTP / SMTP verification service.
- Image, file, or audio attachments.
- Push notifications or Google Play Store production publishing.

---

## 4. Design System, Accessibility (A11y) & Localization (EN / ID)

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

### Voice, Tone & Localization (EN / Bahasa Indonesia)
All user-facing messages follow a **Notion-like style** — warm, clear, professional, and helpful without technical jargon, always disambiguating **Local** vs. **Cloud** states:

| Scenario | English (`en`) | Bahasa Indonesia (`id`) | Clickable Action |
| :--- | :--- | :--- | :--- |
| **Missing on device (signed in)** | "This note doesn't exist on this device yet." | "Catatan ini belum ada di perangkat ini." | **Sync notes across this account** / **Sinkronkan catatan di akun ini** |
| **Missing on device (guest)** | "This note isn't saved on this device." | "Catatan ini belum tersimpan di perangkat ini." | **Sign in to sync your account** / **Masuk untuk sinkronisasi akun** |
| **Missing everywhere** | "We couldn't find this note — it may have been deleted on another device." | "Catatan tidak ditemukan — mungkin sudah dihapus di perangkat lain." | **Back to all notes** / **Kembali ke semua catatan** |
| **Offline save (Android)** | "Saved on this device — we'll sync it once you're back online." | "Tersimpan di perangkat ini — akan disinkronkan saat kamu online lagi." | — |
| **Sync success** | "All caught up! Your notes are synced across devices." | "Semua sudah rapi! Catatanmu tersinkronisasi di semua perangkat." | — |
| **Session expired** | "Your session took a little break. Sign in again to keep your notes synced." | "Sesimu sedang istirahat sebentar. Masuk lagi ya biar catatan tetap sinkron." | **Sign in** / **Masuk** |
| **Wrong email / password** | "Incorrect email or password. Please try again." | "Email atau password salah. Silahkan coba lagi." | *(None — compact danger banner)* |
| **Slow / unreachable connection** | "It took a little too long to reach your cloud space. Give it a moment and tap Try again — your notes on this device are completely safe." | "Koneksi ke ruang cloud-mu terasa terlalu lama merespons. Tunggu sebentar lalu ketuk Coba lagi — catatan di perangkat ini tetap aman." | **Try again** / **Coba lagi** |
| **Sign-in / Sign-out feedback** | Snackbar (`"Signed in as [email]!"` / `"You've signed out safely."`) + Home greeting (`"Welcome, [email]!"`) | Snackbar (`"Berhasil masuk sebagai [email]!"` / `"Kamu sudah berhasil keluar."`) + sapaan Home (`"Selamat datang, [email]!"`) | — |

---

## 5. Epics, User Stories & Acceptance Criteria

### Epic 1: Sprint 0 — Spec, Contracts & Agile Setup
- **US-01 (SDD Specs):** As a developer, I have approved `requirements.md`, `designs.md`, `api-contract.yaml`, and `tasks.md` before writing code.
  - *AC:* JSON block schema, auth endpoints, sync contract, A11y/i18n rules, and technical designs are documented and pushed.
- **US-02 (Repos & Kanban Board):** As a developer, I have 4 clean Git repos linked to one unified GitHub Projects Kanban board.
  - *AC:* Auto-add workflows active for all 4 repos; Sprint 1 issues created with Conventional Commits enabled.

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
  - *AC:* `requireAuth` middleware enforces valid Bearer JWT (`401` if missing/invalid); users can only access their own `userId` notes; Zod rejects unknown block types or styles with `400` in warm Notion-style error envelopes.
- **US-08 (Last-Write-Wins Sync Endpoint):** As a sync client, I can push local changes and pull remote changes in one request via `POST /api/v1/notes/sync`.
  - *AC:* Server merges notes using `updatedAt` (Last-Write-Wins), preserves `deletedAt` tombstones, and returns `serverTime` + all notes updated since `lastSyncedAt`.

### Epic 4: Android Cloud Sync & Optional Email Login
- **US-09 (Android Optional Email Login):** As an Android guest user, I can optionally open "Sign in to Sync" to register or log in with my email and password.
  - *AC:* JWT token is stored in DataStore; OkHttp `AuthInterceptor` attaches `Authorization: Bearer <token>`; Sign Out always asks for confirmation (outlined danger button), warns if unsynced notes exist (`Sync & sign out` / `Sign out anyway` / `Cancel`), and clears `SYNCED` notes from Room so switching accounts never leaks cloud notes on a shared device.
- **US-10 (First-Login Auto-Upload & Two-Way Sync):** As an Android user who just logged in, my existing local guest notes automatically upload to my account and sync with any cloud notes.
  - *AC:* Local notes marked `LOCAL_ONLY` / `PENDING_SYNC` are pushed via `POST /api/v1/notes/sync` (using millisecond UTC timestamps); newer cloud edits and soft-delete tombstones update Room reactively; offline edits queue locally and sync when back online; users can trigger manual sync from Home, Editor, or Settings.

### Epic 5: Web Dashboard — React.js
- **US-11 (Web Email Login):** As a web user, I can register or log in with my email and password to access my synced notes.
  - *AC:* Authenticated session persists JWT, protects dashboard routes, and supports logout.
- **US-12 (Web Note List & CRUD):** As a web user, I can view all synced notes sorted by `updatedAt`, search by title, create a note, and delete a note.
  - *AC:* Reactive React state updates sidebar & editor immediately without page reloads; uses the Soft Green Tailwind A11y theme and supports EN & ID language switching.
- **US-13 (Web Block Rich-Text Editor):** As a web user, I can view and edit notes with Heading 1–3, Body, Bold, Italic, and Underline.
  - *AC:* Notes formatted on Android render identically on Web, and edits saved on Web re-open on Android with all headings and inline styles intact.

### Epic 6: Quality & CI/CD
- **US-14 (Per-Repo Automated CI):** Every Pull Request automatically runs quality gates.
  - *AC:* `api/` runs ESLint + Prisma migrate + API tests; `android/` runs ktlint + JUnit tests + `./gradlew assembleDebug`; `web/` runs ESLint + `npm run build`.
- **US-15 (Android Release CD Artifact):** Tagging a release (`v0.1.0-mvp`) in `sip-saya-catat-android` automatically builds and publishes the APK to GitHub Releases.
  - *AC:* Pushing tag `v*` triggers the release workflow and uploads a downloadable APK artifact.

---

## 6. Definition of Done (DoD)
Every User Story is complete only when:
- [ ] Behavior matches `requirements.md`, `designs.md`, and `api-contract.yaml`.
- [ ] Unit/integration tests cover business logic (block/span mapping, Zod validation, LWW sync).
- [ ] A11y contrast/touch targets and EN/ID string resources are verified.
- [ ] Repository GitHub Actions CI workflow is green.
- [ ] PR is linked with `Closes #<issue>` and the Kanban card moves to **Done**.
