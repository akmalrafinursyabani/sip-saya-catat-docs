# Technical Design Specification — Sip Saya Catat (MVP)

> **Status:** Approved v1.2 (SDD — Technical Blueprint)
> **Companion Docs:** [requirements.md](./requirements.md) | [tasks.md](./tasks.md) | [api-contract.yaml](./api-contract.yaml)
> **Android Package:** `id.arafindev.sipsayacatat`
> **Dev API Port:** `1411` (`http://localhost:1411/api/v1` | Android Emulator: `http://10.0.2.2:1411/api/v1`)

---

## 1. High-Level System Overview

```mermaid
flowchart LR
    subgraph Android["sip-saya-catat-android (Kotlin + Compose + Material 3)"]
        UI["Compose Material 3 UI\n(Note List, Rich-Text Editor, Optional Login)"]
        VM["ViewModels + Domain\n(BlockSpanMapper, SyncUseCase)"]
        ROOM[("Room SQLite\nSingle Source of Truth\n(Guest + Synced Notes)")]
        NET["Retrofit + OkHttp + Moshi\n(JWT AuthInterceptor)"]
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
1. **Contract-First:** Every JSON field across Moshi DTOs, Room `blocksJson`, Express Zod schemas, Prisma, and React matches `api-contract.yaml` 1:1.
2. **Android Local-First:** Room is *always* the UI's Single Source of Truth. Users never wait on the network to write a note, and Guest Mode requires zero login.
3. **Soft Deletes Everywhere:** Notes use `deletedAt` tombstones (ISO-8601 UTC) so deletions propagate safely across devices.
4. **Conflict Resolution:** Sync uses **Last-Write-Wins (LWW)** comparing `updatedAt` (edit time) + `serverUpdatedAt` (delta pull cursor).

---

## 2. Canonical Structured JSON Block Format

Shared across Room (`blocksJson`), Moshi DTOs, Node.js Zod/Prisma, and React:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Sprint 1 Kickoff",
  "blocks": [
    {
      "id": "blk_1",
      "type": "h1",
      "spans": [{ "text": "Meeting Agenda", "styles": [] }]
    },
    {
      "id": "blk_2",
      "type": "body",
      "spans": [
        { "text": "Finalize the ", "styles": [] },
        { "text": "API contract", "styles": ["bold", "underline"] },
        { "text": " before ", "styles": [] },
        { "text": "Day 2", "styles": ["italic"] }
      ]
    }
  ],
  "createdAt": "2026-12-08T14:00:00.000Z",
  "updatedAt": "2026-12-08T14:15:00.000Z",
  "deletedAt": null
}
```

- **MVP `BlockType`:** `"h1" | "h2" | "h3" | "body" | "bullet_list" | "numbered_list" | "alpha_list"` *(extensible to `"checklist"` in Sprint 3)*
- **MVP `InlineStyle`:** `"bold" | "italic" | "underline"` *(combinable, unique array)*
- **Empty block invariant:** An empty block always contains `[{ "text": "", "styles": [] }]`.

---

## 3. Android Technical Design (`sip-saya-catat-android`)

- **Baseline:** AGP `9.5.3`, Kotlin `2.2.10`, Compose BOM `2026.02.01`, Material 3, `minSdk = 30`, `compileSdk = 37`, `targetSdk = 37`.
- **Package Name:** `id.arafindev.sipsayacatat` (refactored from `com.example.myapplication` in Issue #1).

### Dependencies
| Purpose | Library | Notes |
| :--- | :--- | :--- |
| **Local DB** | Room (`room-runtime`, `room-ktx`, `room-compiler` via KSP) | Offline-first storage for Guest & Synced notes |
| **JSON Serialization** | **Moshi** (`moshi`, `moshi-kotlin`, `moshi-kotlin-codegen` via KSP) | Supports Android Studio **RoboPOJOGenerator** DTOs (`@Json`) + Room `blocksJson` `TypeConverter` |
| **Networking** | Retrofit `2.11.0` + OkHttp `4.12.0` + `converter-moshi` + `logging-interceptor` | `MoshiConverterFactory.create(moshi).withNullSerialization()`, debug-only `Level.HEADERS` logging (`Authorization` redacted) |
| **Navigation** | Navigation Compose (`navigation-compose`) | Bottom Nav (`Notes`, `Settings`) + `NoteEditorScreen` + `SignInScreen` |
| **Session Storage** | Jetpack DataStore (`datastore-preferences`) | `AuthSessionStorage` (JWT, user profile, `lastSyncedAt` + non-blocking in-memory token cache for OkHttp) & `AppPreferences` (`ThemeMode`) |
| **DI** | Manual lazy DI (`MainActivity` + `ViewModelProvider.Factory`) | Lightweight, zero-overhead wiring fully compatible with AGP `9.5.3` + Kotlin `2.2.10` |
| **Testing** | JUnit 4, `kotlinx-coroutines-test`, OkHttp `MockWebServer`, Compose UI Test | Fast JVM unit tests in CI |

### Clean Architecture / MVVM Package Structure
```text
app/src/main/java/id/arafindev/sipsayacatat/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── AppPreferences.kt       # DataStore (ThemeMode)
│   │   ├── AuthSessionStorage.kt   # DataStore (JWT, user, lastSyncedAt) + AtomicReference token cache
│   │   ├── BlockJsonModels.kt      # Moshi BlockJson / TextSpanJson (@JsonClass + @param:Json)
│   │   ├── BlocksTypeConverter.kt  # Moshi TypeConverter: List<Block> <-> String
│   │   ├── MoshiProvider.kt        # Shared Moshi singleton
│   │   ├── NoteDao.kt
│   │   └── NoteEntity.kt           # Room table (id, title, blocksJson, timestamps, syncStatus)
│   ├── remote/
│   │   ├── ApiErrorMapper.kt       # Maps HTTP/IO exceptions & SDD ErrorResponse -> ApiFailure
│   │   ├── AppLogger.kt            # Debug-only Logcat logger (SipSayaCatat.*) + NoOp for JVM tests
│   │   ├── AuthInterceptor.kt      # Attaches Authorization: Bearer <token>
│   │   ├── NetworkClientFactory.kt # OkHttp + Retrofit (withNullSerialization, BuildConfig.API_BASE_URL)
│   │   ├── SipSayaCatatApi.kt      # Retrofit interface matching api-contract.yaml
│   │   └── dto/                    # AuthDtos.kt, NoteSyncDtos.kt, ErrorDtos.kt
│   └── repository/
│       ├── NoteRepositoryImpl.kt   # Local-first CRUD (millisecond UTC timestamps + sync callback)
│       ├── AuthRepositoryImpl.kt   # Register / Login / Me / Sign Out (clears SYNCED cache)
│       └── NoteSyncRepositoryImpl.kt # Mutex-guarded first-login upload + LWW delta sync
├── domain/
│   ├── model/
│   │   ├── ApiFailure.kt           # Semantic ApiErrorKind, RecoveryActionType, AppResult
│   │   ├── AuthSession.kt          # AuthUser, AuthSession
│   │   ├── Note.kt                 # Domain Note, Block, BlockType, TextSpan, InlineStyle
│   │   ├── NoteSortOrder.kt        # LATEST / OLDEST
│   │   ├── SyncStatus.kt           # LOCAL_ONLY, PENDING_SYNC, SYNCED
│   │   ├── SyncSummary.kt          # Sync cycle counts + serverTime cursor
│   │   └── ThemeMode.kt            # SYSTEM / LIGHT / DARK
│   ├── richtext/
│   │   ├── DocumentEditor.kt       # Pure Kotlin unified single-field document & list engine
│   │   └── SpanStyleEditor.kt      # Pure Kotlin: toggle Bold/Italic/Underline & merge spans
│   ├── search/
│   │   └── SearchHighlighter.kt    # Full-text match + contextual snippet ellipses
│   ├── util/
│   │   └── NoteDateFormatter.kt    # Locale-aware EN / ID date formatter
│   └── repository/
│       ├── NoteRepository.kt
│       ├── AuthRepository.kt
│       └── NoteSyncRepository.kt
├── ui/
│   ├── theme/                      # Soft Green Material 3 ColorScheme (WCAG AA), Plus Jakarta Sans (sp)
│   ├── notes/
│   │   ├── NoteListScreen.kt       # Reactive list, Welcome greeting, search, sort, Sync action, FAB
│   │   └── NoteListViewModel.kt    # Unidirectional Data Flow (StateFlow<NoteListUiState>)
│   ├── editor/
│   │   ├── BlockSpanMapper.kt      # Compose AnnotatedString mapper
│   │   ├── NoteEditorScreen.kt     # Unified single-field editor, Sync icon, 48dp formatting toolbar
│   │   ├── FormattingToolbar.kt    # H1–H3, Body, •/1./a., B/I/U chips (A11y semantics)
│   │   └── NoteEditorViewModel.kt  # StateFlow<NoteEditorUiState> + 600ms debounced auto-save
│   ├── auth/
│   │   ├── SignInScreen.kt         # Optional "Sign in to sync" / "Create account" screen
│   │   └── AuthViewModel.kt        # Validation, auth state, always-confirm Sign Out guard
│   ├── sync/
│   │   └── SyncViewModel.kt        # Auto-sync on login/resume/edits + manual sync state
│   ├── settings/
│   │   └── SettingsScreen.kt       # Theme, EN/ID language, Account & Cloud Sync card + Sign Out dialog
│   └── components/
│       ├── ApiErrorCopy.kt         # Maps ApiFailure -> jargon-free localized EN/ID copy
│       └── FriendlyStateBanner.kt  # Renders Notion-like banners with 48dp clickable action
└── MainActivity.kt

app/src/debug/                      # Debug-only cleartext network_security_config.xml (local dev)
app/src/main/res/
├── drawable/                       # Adaptive 24dp eye toggle & sync vector drawables
├── values/strings.xml              # English (default) — zero hardcoded UI strings in Compose
└── values-in/strings.xml           # Bahasa Indonesia localization
```

### Room Database & DAO Design

#### `NoteEntity` (`notes` table)
| Column | SQLite Type | Kotlin Type | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `TEXT PRIMARY KEY` | `String` | Client-generated UUID v4 (`UUID.randomUUID().toString()`) |
| `title` | `TEXT NOT NULL` | `String` | Max 200 chars |
| `blocksJson` | `TEXT NOT NULL` | `String` | JSON array of `Block` objects serialized via Moshi |
| `createdAt` | `TEXT NOT NULL` | `String` | ISO-8601 UTC string |
| `updatedAt` | `TEXT NOT NULL` | `String` | ISO-8601 UTC string (Last-Write-Wins comparison key) |
| `deletedAt` | `TEXT NULL` | `String?` | `null` when active; ISO-8601 UTC tombstone when deleted |
| `syncStatus` | `TEXT NOT NULL` | `SyncStatus` | `LOCAL_ONLY` (guest) \| `PENDING_SYNC` (dirty) \| `SYNCED` |

#### `NoteDao` Query Blueprint
```kotlin
@Dao
interface NoteDao {
    // Reactive stream of active notes (excluding soft-deleted tombstones)
    @Query("SELECT * FROM notes WHERE deletedAt IS NULL ORDER BY updatedAt DESC")
    fun observeActiveNotes(): Flow<List<NoteEntity>>

    // Reactive search by title
    @Query("SELECT * FROM notes WHERE deletedAt IS NULL AND title LIKE '%' || :query || '%' ORDER BY updatedAt DESC")
    fun searchActiveNotes(query: String): Flow<List<NoteEntity>>

    // Single note lookup (returns null if missing locally -> triggers Local vs Cloud UX prompt)
    @Query("SELECT * FROM notes WHERE id = :id AND deletedAt IS NULL LIMIT 1")
    suspend fun getNoteById(id: String): NoteEntity?

    // Insert or replace (used by local edits & incoming cloud sync)
    @Upsert
    suspend fun upsertNote(note: NoteEntity)

    @Upsert
    suspend fun upsertNotes(notes: List<NoteEntity>)

    // Soft-delete locally so sync propagates the tombstone to cloud & Web
    @Query("UPDATE notes SET deletedAt = :deletedAt, updatedAt = :deletedAt, syncStatus = :syncStatus WHERE id = :id")
    suspend fun softDeleteNote(id: String, deletedAt: String, syncStatus: SyncStatus)

    // Fetch unsynced local notes (incremental sync) and all notes (first-login initial upload)
    @Query("SELECT * FROM notes WHERE syncStatus IN ('LOCAL_ONLY', 'PENDING_SYNC')")
    suspend fun getPendingSyncNotes(): List<NoteEntity>

    @Query("SELECT * FROM notes")
    suspend fun getAllNotesIncludingDeleted(): List<NoteEntity>

    @Query("SELECT * FROM notes WHERE id IN (:ids)")
    suspend fun getNotesByIds(ids: List<String>): List<NoteEntity>

    // Multi-account sign-out guard & privacy cleanup
    @Query("SELECT COUNT(*) FROM notes WHERE syncStatus IN ('LOCAL_ONLY', 'PENDING_SYNC')")
    suspend fun countUnsyncedNotes(): Int

    @Query("DELETE FROM notes WHERE syncStatus = 'SYNCED'")
    suspend fun deleteSyncedNotes()
}
```

### Moshi, Networking & Timestamp Guardrails
- Use a single shared `Moshi` instance (`MoshiProvider`) with `KotlinJsonAdapterFactory()` and `@JsonClass(generateAdapter = true)` + `@param:Json(name = "...")` DTOs, reused across Room `BlocksTypeConverter` and Retrofit.
- **Null Serialization:** Retrofit MUST configure `MoshiConverterFactory.create(moshi).withNullSerialization()` so required nullable contract fields (`lastSyncedAt: null`, `deletedAt: null`) are sent explicitly to Zod.
- **Millisecond UTC Precision:** `NoteRepositoryImpl` truncates timestamps via `Instant.now().truncatedTo(ChronoUnit.MILLIS)` and `NoteSyncRepositoryImpl` compares against the pushed snapshot timestamp (`local.updatedAt != pushedTimestamp`) so Node.js `Date.toISOString()` millisecond rounding never triggers false in-flight edit conflicts.
- **Local Dev & Observability:** `BuildConfig.API_BASE_URL` defaults to `http://10.0.2.2:1411/api/v1/` and accepts a `local.properties` override (`http://127.0.0.1:1411/api/v1/` with `adb reverse tcp:1411 tcp:1411` for USB phone testing). Cleartext HTTP is enabled **only** in `src/debug/res/xml/network_security_config.xml`; Logcat diagnostics (`SipSayaCatat.Auth`, `SipSayaCatat.Network`, `SipSayaCatat.Sync`) emit only in `BuildConfig.DEBUG` with `Authorization` headers redacted.

### Rich-Text Engine (`domain/richtext/`)
- **Material 3 Typography Mapping:** `h1` → `headlineLarge`, `h2` → `headlineMedium`, `h3` → `headlineSmall`, `body` → `bodyLarge` (all in scalable `sp`).
- **Inline Style Mapping (`BlockSpanMapper`):** `bold` → `FontWeight.Bold`, `italic` → `FontStyle.Italic`, `underline` → `TextDecoration.Underline`.
- **Normalization (`SpanStyleEditor`):** Split spans at selection boundaries `[start, end)`, toggle target style, remove zero-length spans (keeping `[{ text: "", styles: [] }]` if empty), and merge adjacent spans with identical style sets. 100% pure Kotlin → fast JVM JUnit tests.

### Reactive State, A11y & Localization on Android
- **Unidirectional Data Flow (UDF):** Room `Flow<List<NoteEntity>>` → Repository `Flow<List<Note>>` → ViewModel `StateFlow<UiState>` → Compose `collectAsStateWithLifecycle()`.
- **A11y:** Soft Green WCAG AA tokens in `ui/theme/Color.kt`, `48dp` minimum touch targets, `semantics { heading() }`, explicit `contentDescription` + toggle state on toolbar chips.
- **i18n:** `values/strings.xml` (EN) + `values-in/strings.xml` (ID) with in-app toggle via `AppCompatDelegate.setApplicationLocales`. API `error.code` & `error.action.type` map to localized string resources.

### Local-First, First-Login Sync & Safe Sign-Out Flow
1. **Guest Mode:** Local edits save to Room with `syncStatus = LOCAL_ONLY`.
2. **Sign In to Sync:** `POST /auth/login` or `/auth/register` → save JWT + user profile in `AuthSessionStorage` (DataStore + in-memory cache).
3. **Auto-Upload on First Login:** `NoteSyncRepositoryImpl` (serialized via `Mutex`) pushes `getAllNotesIncludingDeleted()` with `lastSyncedAt = null` on first login (and `getPendingSyncNotes()` on subsequent incremental syncs).
4. **Apply Server Response:** Reconciles authoritative server notes (including `deletedAt` tombstones) into Room marked `SYNCED` while preserving genuinely newer in-flight local edits, then stores `serverTime` as `lastSyncedAt`.
5. **Safe Sign Out (Multi-Account Privacy):** Always prompts for confirmation via an outlined danger button; if `countUnsyncedNotes() > 0`, offers **`Sync & sign out`**, **`Sign out anyway`**, or **`Cancel`**. Upon sign-out, deletes `SYNCED` cloud cache rows (`deleteSyncedNotes()`) and clears the JWT so switching accounts never exposes another user's synced notes.

---

## 4. Backend API Technical Design (`sip-saya-catat-api`)

- **Runtime & Language:** Node.js **22 LTS** (Plain JavaScript, ESM `"type": "module"`)
- **Port:** **`1411`** (`PORT=1411` in `.env`)
- **Core Packages:** `express`, `cors`, `dotenv`, `zod`, `bcrypt`, `jsonwebtoken`, `@prisma/client`, `prisma` (SQLite)
- **Dev & Test Packages:** `vitest`, `supertest`, `eslint`

### 3-Layer Folder Structure
```text
api/
├── .github/workflows/ci.yml
├── prisma/
│   ├── schema.prisma               # User & Note tables (SQLite)
│   └── migrations/
├── src/
│   ├── app.js                      # Express app setup (exported for Supertest without binding port)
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
│   ├── auth.test.js
│   ├── notes.test.js
│   └── sync.test.js
├── .env.example                    # PORT=1411, DATABASE_URL="file:./dev.db", JWT_SECRET=...
└── package.json
```

### Prisma Schema (`prisma/schema.prisma`)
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
  serverUpdatedAt DateTime  @updatedAt // Delta cursor (serverUpdatedAt > lastSyncedAt)

  @@index([userId, updatedAt])
  @@index([userId, serverUpdatedAt])
}
```

---

## 5. Web Dashboard Technical Design (`sip-saya-catat-web`)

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
│   ├── App.jsx
│   └── main.jsx
├── .env.example                    # VITE_API_URL=http://localhost:1411/api/v1
└── package.json
```

### Reactive State, Soft Green Tailwind Theme & Block Editor Notes
- `NotesContext`, `AuthContext`, and `LocaleContext` drive instant reactive UI updates + debounced (~800ms) auto-save.
- Custom Tailwind Soft Green semantic tokens (`brand-primary: #2D6A4F`, `brand-soft: #D8F3DC`, `brand-deep: #1B4332`, `surface: #FAFCFA`) with `rem` typography, `min-h-[44px] min-w-[44px]` buttons, `aria-pressed`, and `focus-visible:ring-2`.
- `blockHelpers.js` implements the exact same split/toggle/merge span algorithm as Android's `SpanStyleEditor.kt`.

---

## 6. CI/CD Pipeline Blueprint (GitHub Actions)

| Repository | Workflow File | Trigger | Automated Steps |
| :--- | :--- | :--- | :--- |
| **`sip-saya-catat-api`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 22 → `npm ci` → `npm run lint` (ESLint 10) → `npx prisma generate` → `npm test` (Vitest + Supertest on auto-migrated `prisma/test.db`) |
| **`sip-saya-catat-android`** | `.github/workflows/ci.yml` | PR & push to `master` | Setup JDK 25 → Gradle cache → ktlint 1.5.0 → `./gradlew testDebugUnitTest lintDebug assembleDebug` → upload debug APK & reports |
| **`sip-saya-catat-android`** | `.github/workflows/release.yml` | Push tag `v*` (e.g., `v0.1.0-mvp`) | Setup JDK 25 → run unit tests → `./gradlew assembleDebug` *(or signed release APK)* → publish GitHub Release with APK |
| **`sip-saya-catat-web`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 22 → `npm ci` → `npm run lint` → `npm test` → `npm run build` |
