# System Architecture & CI/CD Blueprint — Sip Saya Catat (MVP)

> **Status:** Approved v1.0 (Sprint 0 — Spec-Driven Development)
> **Companion Docs:** `spec-mvp.md` (Product & Sprint Plan) | `api-contract.yaml` (OpenAPI 3.0.3 Contract)
> **Dev API Port:** `1411` (`http://localhost:1411/api/v1` | Android Emulator: `http://10.0.2.2:1411/api/v1`)

---

## 1. High-Level System Overview

**Sip Saya Catat** follows a **Local-First Android + Cloud Sync** architecture across four independent Git repositories unified by one SDD contract (`api-contract.yaml`) and one profile-level GitHub Projects Kanban board.

```mermaid
flowchart LR
    subgraph Android["sip-saya-catat-android (Kotlin + Compose + Material 3)"]
        UI["Compose Material 3 UI\n(Note List, Rich-Text Editor, Optional Login)"]
        VM["ViewModels + Domain\n(BlockSpanMapper, SyncUseCase)"]
        ROOM[("Room SQLite\nSingle Source of Truth\n(Guest + Synced Notes)")]
        NET["Retrofit + OkHttp\n(JWT AuthInterceptor)"]
        UI --> VM
        VM --> ROOM
        VM --> NET
    end

    subgraph Web["sip-saya-catat-web (React.js + Vite + Tailwind CSS)"]
        WUI["React Components\n(Login, Sidebar, Block Editor)"]
        WAPI["Fetch API Client\n(Bearer JWT)"]
        WUI --> WAPI
    end

    subgraph API["sip-saya-catat-api (Node.js + Express — Port 1411)"]
        MW["Middleware\n(CORS, requireAuth JWT, Zod Validator)"]
        SVC["Controllers & Services\n(Auth, Notes CRUD, LWW Sync)"]
        PRISMA["Prisma ORM"]
        DB[("SQLite DB\n(Users + Notes JSON Blocks)")]
        MW --> SVC --> PRISMA --> DB
    end

    NET -- "Optional Sync (HTTP + JWT)\n10.0.2.2:1411/api/v1" --> MW
    WAPI -- "HTTPS/HTTP + JWT\nlocalhost:1411/api/v1" --> MW
```

### Key Architectural Invariants (Guardrails)
1. **Contract-First:** Every JSON field in Room, Retrofit, Zod, Prisma, and React matches `docs/api-contract.yaml`.
2. **Android Local-First:** Room is *always* the UI's Single Source of Truth. Users never wait on the network to write a note, and Guest Mode requires zero login.
3. **Soft Deletes Everywhere:** Notes are never hard-deleted on `DELETE`; `deletedAt` tombstones propagate deletions safely across devices.
4. **Warm UX Copy:** Error envelopes carry both machine-readable `code`s and Notion-like `message` + optional `action` hints so UI states are friendly and actionable.

---

## 2. Android Architecture (`sip-saya-catat-android`)

### Baseline & Planned Package Rename
- **Current Gradle Baseline (inspected from `android/`):** AGP `9.5.3`, Kotlin `2.2.10`, Compose BOM `2026.02.01`, Material 3, `minSdk = 30`, `compileSdk = 37`, `targetSdk = 37`.
- **Planned Sprint 1 Rename:** Refactor default `com.example.myapplication` → **`id.akmal.sipsayacatat`** (namespace + `applicationId`).

### Dependencies to Add (Sprint 1 & Sprint 2)
| Purpose | Library | Notes |
| :--- | :--- | :--- |
| **Local DB** | Room (`room-runtime`, `room-ktx`, `room-compiler` via KSP) | Offline-first storage for Guest & Synced notes |
| **Serialization** | `kotlinx-serialization-json` | Native Kotlin 2.x JSON serialization for `blocks[]` & Retrofit |
| **Networking** | Retrofit 2 + OkHttp 4 + Kotlinx Serialization converter | Added in Sprint 2 for Auth & Sync |
| **Navigation** | Navigation Compose (`navigation-compose`) | Note List ↔ Note Editor ↔ Sign In to Sync |
| **Session Storage** | Jetpack DataStore (`datastore-preferences`) | Stores JWT token, user email, `lastSyncedAt` |
| **DI** | Hilt (KSP) *or* Koin *(fallback if Hilt lags behind AGP 9.5)* | Keeps ViewModels & Repositories cleanly testable |
| **Testing** | JUnit 4, `kotlinx-coroutines-test`, MockK, Turbine, Compose UI Test | Fast JVM unit tests in CI |

### Clean Architecture / MVVM Package Structure
```text
app/src/main/java/id/akmal/sipsayacatat/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── NoteDao.kt
│   │   ├── NoteEntity.kt           # Room table (id, title, blocksJson, timestamps, syncStatus)
│   │   └── SessionPreferences.kt   # DataStore (jwtToken, userEmail, lastSyncedAt)
│   ├── remote/
│   │   ├── ApiService.kt           # Retrofit interface matching api-contract.yaml
│   │   ├── AuthInterceptor.kt      # Attaches Authorization: Bearer <token>
│   │   └── dto/                    # AuthDto, NoteDto, SyncDto, ErrorResponseDto
│   └── repository/
│       ├── NoteRepositoryImpl.kt   # Local-first CRUD (writes Room immediately)
│       ├── AuthRepositoryImpl.kt   # Register / Login / Logout
│       └── SyncRepositoryImpl.kt   # First-login auto-upload + LWW sync
├── domain/
│   ├── model/
│   │   ├── Note.kt                 # Domain Note, Block, BlockType, TextSpan, InlineStyle
│   │   ├── SyncStatus.kt           # LOCAL_ONLY, PENDING_SYNC, SYNCED
│   │   └── UiMessage.kt            # Notion-style user messages & clickable actions
│   ├── richtext/
│   │   ├── BlockSpanMapper.kt      # Pure Kotlin: List<TextSpan> <-> AnnotatedString
│   │   └── SpanStyleEditor.kt      # Pure Kotlin: toggle Bold/Italic/Underline on range & merge spans
│   └── repository/
│       ├── NoteRepository.kt
│       ├── AuthRepository.kt
│       └── SyncRepository.kt
├── ui/
│   ├── theme/                      # Soft Green Material 3 ColorScheme (WCAG AA), A11y Typography (sp)
│   ├── notes/
│   │   ├── NoteListScreen.kt       # Reactive StateFlow list, search, sync pill, EN/ID switch, FAB
│   │   └── NoteListViewModel.kt    # Unidirectional Data Flow (StateFlow<NoteListUiState>)
│   ├── editor/
│   │   ├── NoteEditorScreen.kt     # Reactive block editor + 48dp A11y formatting toolbar
│   │   ├── FormattingToolbar.kt    # H1–H3, Body + B, I, U toggle chips (contentDescription + selected semantics)
│   │   └── NoteEditorViewModel.kt  # StateFlow<NoteEditorUiState> + debounced auto-save
│   ├── auth/
│   │   ├── SyncLoginScreen.kt      # Optional "Sign in with email to sync" screen
│   │   └── SyncLoginViewModel.kt
│   └── components/
│       └── FriendlyStateBanner.kt  # Renders localized Notion-like errors with clickable action button
└── MainActivity.kt

app/src/main/res/
├── values/strings.xml              # English (default) — zero hardcoded UI strings in Compose
└── values-in/strings.xml           # Bahasa Indonesia localization
```

### Room Entity Schema (`notes` table)
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `TEXT PRIMARY KEY` | Client-generated UUID v4 (`UUID.randomUUID().toString()`) |
| `title` | `TEXT NOT NULL` | Max 200 chars |
| `blocksJson` | `TEXT NOT NULL` | JSON array of `Block` objects (`h1/h2/h3/body` + `spans[]`) |
| `createdAt` | `TEXT NOT NULL` | ISO-8601 UTC string |
| `updatedAt` | `TEXT NOT NULL` | ISO-8601 UTC string (used for LWW sync) |
| `deletedAt` | `TEXT NULL` | `null` when active; ISO-8601 UTC tombstone when deleted |
| `syncStatus` | `TEXT NOT NULL` | `LOCAL_ONLY` (guest) \| `PENDING_SYNC` (dirty) \| `SYNCED` |

### Rich-Text Engine Design (`domain/richtext/`)
Keeping formatting logic in **pure Kotlin** (separate from Compose UI widgets) makes it 100% unit-testable with plain JUnit:
- **Typography Mapping (Material 3):**
  - `h1` → `MaterialTheme.typography.headlineLarge`
  - `h2` → `MaterialTheme.typography.headlineMedium`
  - `h3` → `MaterialTheme.typography.headlineSmall`
  - `body` → `MaterialTheme.typography.bodyLarge`
- **Inline Style Mapping (`BlockSpanMapper`):**
  - `bold` → `FontWeight.Bold`
  - `italic` → `FontStyle.Italic`
  - `underline` → `TextDecoration.Underline`
- **Normalization Guardrail (`SpanStyleEditor`):** After any edit or style toggle on a text range `[start, end)`, split spans at selection boundaries, toggle the style, remove zero-length spans (unless the block is empty, in which case keep `[{ text: "", styles: [] }]`), and merge adjacent spans with identical style sets.

### Reactive State, A11y & Localization on Android
- **Unidirectional Data Flow (UDF):** Room emits `Flow<List<NoteEntity>>` → `NoteRepository` maps to domain `Flow<List<Note>>` → `ViewModel` exposes immutable `StateFlow<UiState>` → Compose collects via `collectAsStateWithLifecycle()`. Local edits, deletes, and sync updates reflect immediately across screens.
- **Soft Green Material 3 & A11y:** Define WCAG 2.1 AA Soft Green tokens (`#2D6A4F` primary, `#D8F3DC` primaryContainer, `#1B4332` onPrimaryContainer) in `ui/theme/Color.kt`; enforce `sp` typography, `48dp` minimum touch targets, `semantics { heading() }` on H1–H3 previews, and explicit `contentDescription` / toggle state on every toolbar button.
- **EN & Bahasa Indonesia (`strings.xml`):** Store all copy in `values/strings.xml` (EN) and `values-in/strings.xml` (ID), supporting system locale automatically plus an in-app language switcher via `AppCompatDelegate.setApplicationLocales`. Map API `error.code` & `error.action.type` to localized string resources so errors always match the user's chosen language.

### Local-First & First-Login Sync Flow
1. **Guest Mode:** Every local edit saves to Room with `syncStatus = LOCAL_ONLY`.
2. **User Taps "Sign in to Sync":** Calls `POST /auth/login` (or `/auth/register`) → saves JWT + email in DataStore.
3. **Auto-Upload on First Login:** `SyncRepository` grabs all notes where `syncStatus IN (LOCAL_ONLY, PENDING_SYNC)`, calls `POST /api/v1/notes/sync` with `lastSyncedAt = null` and `changes = localNotes`.
4. **Apply Server Response:** Upserts all returned `notes` into Room with `syncStatus = SYNCED` (respecting `deletedAt` tombstones) and saves `serverTime` as `lastSyncedAt`.
5. **Local vs. Cloud Missing Note UX:** If opening a note ID not found in Room:
   - Signed in → `"This note doesn't exist on this device yet."` + clickable **[Sync notes across this account]**.
   - Guest → `"This note isn't saved on this device."` + clickable **[Sign in to sync your account]**.

---

## 3. Backend API Architecture (`sip-saya-catat-api`)

- **Repo:** [akmalrafinursyabani/sip-saya-catat-api](https://github.com/akmalrafinursyabani/sip-saya-catat-api)
- **Runtime & Language:** Node.js 20+ (Plain JavaScript, ESM `"type": "module"`)
- **Port:** **`1411`** (`PORT=1411` in `.env`)
- **Core Packages:** `express`, `cors`, `dotenv`, `zod`, `bcrypt`, `jsonwebtoken`, `@prisma/client` + `prisma` (SQLite)
- **Dev & Test Packages:** `vitest` (or `jest`), `supertest`, `eslint`

### Beginner-Friendly 3-Layer Folder Structure
```text
api/
├── .github/workflows/ci.yml
├── prisma/
│   ├── schema.prisma               # User & Note tables (SQLite)
│   └── migrations/
├── src/
│   ├── app.js                      # Express app setup (exported for Supertest without starting server)
│   ├── server.js                   # Starts HTTP server on PORT (default 1411)
│   ├── config/
│   │   ├── env.js                  # Validates PORT, JWT_SECRET, DATABASE_URL
│   │   └── prisma.js               # Shared PrismaClient instance
│   ├── middlewares/
│   │   ├── auth.middleware.js      # Verifies Bearer JWT → attaches req.user
│   │   ├── validate.middleware.js  # Runs Zod schemas → formats Notion-style 400 errors
│   │   └── error.middleware.js     # Central error handler → standard ErrorResponse JSON
│   ├── validators/
│   │   ├── auth.schema.js          # Register & Login Zod rules
│   │   └── note.schema.js          # Block (h1-h3/body), TextSpan (b/i/u), Note CRUD, Sync Zod rules
│   ├── routes/
│   │   ├── health.routes.js
│   │   ├── auth.routes.js
│   │   └── notes.routes.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── notes.controller.js
│   │   └── sync.controller.js
│   └── services/
│       ├── auth.service.js         # bcrypt hashing + JWT signing
│       ├── notes.service.js        # User-scoped CRUD + soft delete
│       └── sync.service.js         # Atomic Last-Write-Wins merge logic
├── tests/
│   ├── auth.test.js                # Register, Login, 409 conflict, 401 invalid credentials
│   ├── notes.test.js               # Protected CRUD, Zod block validation, soft delete
│   └── sync.test.js                # First-login merge, LWW winner/loser, tombstones
├── .env.example                    # PORT=1411, DATABASE_URL="file:./dev.db", JWT_SECRET=...
└── package.json
```

### Prisma Schema Preview (`prisma/schema.prisma`)
```prisma
datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String
  createdAt    DateTime @default(now())
  notes        Note[]
}

model Note {
  id              String    @id // Client UUID v4 or server-generated UUID v4
  userId          String
  user            User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  title           String
  blocksJson      String    // Validated JSON string of Block[] matching api-contract.yaml
  createdAt       DateTime
  updatedAt       DateTime  // Client/edit timestamp used for Last-Write-Wins
  deletedAt       DateTime? // Null when active; tombstone timestamp when soft-deleted
  serverUpdatedAt DateTime  @updatedAt // Used for delta pulls (serverUpdatedAt > lastSyncedAt)

  @@index([userId, updatedAt])
  @@index([userId, serverUpdatedAt])
}
```

> **Why `serverUpdatedAt` alongside `updatedAt`?**
> `updatedAt` tracks *when the user edited the note* (used to pick the Last-Write-Wins winner even if a phone was offline for hours). `serverUpdatedAt` tracks *when the server received the change* so other devices reliably receive offline edits on their next incremental sync (`serverUpdatedAt > lastSyncedAt`).

---

## 4. Web Dashboard Architecture (`sip-saya-catat-web`)

- **Repo:** [akmalrafinursyabani/sip-saya-catat-web](https://github.com/akmalrafinursyabani/sip-saya-catat-web)
- **Stack:** React.js (Vite, Plain JavaScript ESM) + **Tailwind CSS**
- **API Base URL:** `VITE_API_URL=http://localhost:1411/api/v1`

### Beginner-Friendly Component Structure
```text
web/
├── .github/workflows/ci.yml
├── src/
│   ├── api/
│   │   ├── client.js               # fetch wrapper attaching Bearer JWT & parsing ErrorResponse
│   │   ├── auth.api.js             # register, login, getMe
│   │   └── notes.api.js            # listNotes, createNote, updateNote, deleteNote
│   ├── context/
│   │   ├── AuthContext.jsx         # Reactive user & JWT session state (login, logout)
│   │   ├── LocaleContext.jsx       # Reactive EN / ID language state + t(key) helper (localStorage)
│   │   └── NotesContext.jsx        # Reactive notes list, active note, search, & save/sync status
│   ├── i18n/
│   │   ├── en.js                   # English Notion-style UI & error copy
│   │   └── id.js                   # Bahasa Indonesia Notion-style UI & error copy
│   ├── utils/
│   │   └── blockHelpers.js         # Pure JS helpers mirroring Android's Block/Span rules
│   ├── pages/
│   │   ├── AuthPage.jsx            # Clean Soft-Green Notion-like Sign In / Create Account card
│   │   └── DashboardPage.jsx       # Semantic <aside> Sidebar + <main> Note Editor layout
│   ├── components/
│   │   ├── SidebarNoteList.jsx     # Search bar, "+ New Note", reactive note list, EN/ID toggle, Sync
│   │   ├── NoteEditor.jsx          # Editable title + list of BlockRow items + Save status badge
│   │   ├── FormattingToolbar.jsx   # 44px A11y buttons (aria-pressed, focus-visible) for H1–H3/Body/B/I/U
│   │   ├── BlockRow.jsx            # Renders & edits one block's styled spans cleanly
│   │   └── FriendlyBanner.jsx      # Localized Notion-like inline error/empty message + clickable action
│   ├── App.jsx                     # Switches AuthPage vs DashboardPage
│   └── main.jsx
├── .env.example                    # VITE_API_URL=http://localhost:1411/api/v1
└── package.json
```

### Reactive State, Soft Green Tailwind Theme, A11y & i18n on Web
- **Reactive State:** `NotesContext` + `AuthContext` + `LocaleContext` keep note list, active editor, search query, sync indicator, and language reactive with instant UI updates (optimistic UI feedback + debounced ~800ms auto-save).
- **Soft Green Tailwind Theme & A11y:** Configure custom semantic color tokens in Tailwind (`brand-primary: #2D6A4F`, `brand-soft: #D8F3DC`, `brand-deep: #1B4332`, `surface: #FAFCFA`) meeting WCAG 2.1 AA contrast; use `rem` font sizes (`>= 1rem` body), `min-h-[44px] min-w-[44px]` toolbar buttons, semantic `<aside>`/`<main>`/`<h1>–<h3>`, `aria-pressed` on active B/I/U toggles, and clear `focus-visible:ring-2` keyboard outlines.
- **EN / ID Localization:** All UI strings and API error-code mappings live in `src/i18n/en.js` and `src/i18n/id.js`—switching `EN | ID` in the header updates every screen instantaneously without reloading.

### Keeping the React Block Editor Beginner-Friendly
- Render each `Block` as a clean visual row styled with Tailwind (`text-3xl font-bold` for `h1`, `text-2xl font-semibold` for `h2`, `text-xl font-medium` for `h3`, `text-base` for `body`).
- Track the active block + selected text range (`selectionStart` / `selectionEnd`) to toggle `bold`, `italic`, and `underline` spans using pure JS functions in `blockHelpers.js` (same split/toggle/merge algorithm as Android's `SpanStyleEditor.kt`!).
- Auto-save with a short debounce (~800ms) plus an explicit "Saved" / "Saving..." status indicator in the top bar.

---

## 5. CI/CD Pipeline Blueprint (GitHub Actions)

Because each platform has its own repository, every CI/CD workflow stays short, fast, and easy to debug.

| Repository | Workflow File | Trigger | Automated Steps |
| :--- | :--- | :--- | :--- |
| **`sip-saya-catat-api`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 20 → `npm ci` → `npm run lint` → `npx prisma generate` → `npx prisma migrate deploy` (test SQLite) → `npm test` |
| **`sip-saya-catat-android`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup JDK 17 → Gradle cache → ktlint check → `./gradlew testDebugUnitTest` → `./gradlew assembleDebug` → upload debug APK artifact |
| **`sip-saya-catat-android`** | `.github/workflows/release.yml` | Push tag `v*` (e.g., `v0.1.0-mvp`) | Setup JDK 17 → run unit tests → `./gradlew assembleDebug` *(or signed release APK once keystore secrets are added)* → create GitHub Release with downloadable APK |
| **`sip-saya-catat-web`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 20 → `npm ci` → `npm run lint` → `npm run build` |

---

## 6. Agile Git & Sprint 1 Readiness Checklist

### Branching & Commit Convention (All 4 Repos)
- **Protected `main` branch:** Never push broken features directly; work on short-lived branches (`feat/room-note-crud`, `feat/rich-text-toolbar`, `ci/android-workflow`).
- **Conventional Commits:** `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `ci:`.
- **Kanban Auto-Close:** Include `Closes #<issue-number>` in every PR description so merging automatically updates the unified GitHub Projects Kanban board.

### Sprint 0 → Sprint 1 Exit Criteria
- [x] `docs/spec-mvp.md` approved
- [x] `docs/api-contract.yaml` approved (Port `1411`, Notion-style error copy, LWW Sync)
- [x] `docs/architecture.md` approved (this document)
- [x] Initialize Git inside each subfolder (`docs/`, `api/`, `android/`, `web/`) and connect remotes
- [x] Create Sprint 1 issues (`US-03` through `US-08`, plus `US-14` CI setup) on the unified GitHub Projects Kanban board
