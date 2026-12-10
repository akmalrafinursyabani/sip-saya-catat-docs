# Technical Design Specification — Sip Saya Catat (MVP)

> **Status:** Approved v1.1 (SDD — Technical Blueprint)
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
| **Networking** | Retrofit 2 + OkHttp 4 + `converter-moshi` | Added in Sprint 2 for Auth & Sync |
| **Navigation** | Navigation Compose (`navigation-compose`) | Note List ↔ Note Editor ↔ Sign In to Sync |
| **Session Storage** | Jetpack DataStore (`datastore-preferences`) | Stores JWT token, user email, `lastSyncedAt` |
| **DI** | Hilt (KSP) *or* Koin *(fallback if Hilt lags behind AGP 9.5)* | Cleanly injects ViewModels, DAOs, Moshi, and Repositories |
| **Testing** | JUnit 4, `kotlinx-coroutines-test`, MockK, Turbine, Compose UI Test | Fast JVM unit tests in CI |

### Clean Architecture / MVVM Package Structure
```text
app/src/main/java/id/arafindev/sipsayacatat/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── NoteDao.kt
│   │   ├── NoteEntity.kt           # Room table (id, title, blocksJson, timestamps, syncStatus)
│   │   ├── BlocksTypeConverter.kt  # Moshi TypeConverter: List<Block> <-> String
│   │   └── SessionPreferences.kt   # DataStore (jwtToken, userEmail, lastSyncedAt)
│   ├── remote/
│   │   ├── ApiService.kt           # Retrofit interface matching api-contract.yaml
│   │   ├── AuthInterceptor.kt      # Attaches Authorization: Bearer <token>
│   │   └── dto/                    # Moshi DTOs (generated via RoboPOJOGenerator + @Json)
│   └── repository/
│       ├── NoteRepositoryImpl.kt   # Local-first CRUD (writes Room immediately)
│       ├── AuthRepositoryImpl.kt   # Register / Login / Logout
│       └── SyncRepositoryImpl.kt   # First-login auto-upload + LWW sync
├── domain/
│   ├── model/
│   │   ├── Note.kt                 # Domain Note, Block, BlockType, TextSpan, InlineStyle
│   │   ├── SyncStatus.kt           # LOCAL_ONLY, PENDING_SYNC, SYNCED
│   │   └── UiMessage.kt            # Localized Notion-style user messages & clickable actions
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
│   │   ├── FormattingToolbar.kt    # H1–H3, Body + B, I, U toggle chips (A11y semantics)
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

    // Fetch unsynced local notes (used on first login auto-upload and incremental syncs)
    @Query("SELECT * FROM notes WHERE syncStatus IN ('LOCAL_ONLY', 'PENDING_SYNC')")
    suspend fun getPendingSyncNotes(): List<NoteEntity>
}
```

### Moshi + RoboPOJOGenerator Design Guardrails
- Use a single shared `Moshi` instance configured with `KotlinJsonAdapterFactory()` (and `@JsonClass(generateAdapter = true)` via KSP where generated) so release/R8 builds remain safe and fast.
- DTOs in `data/remote/dto/` use `@Json(name = "...")` (matching RoboPOJOGenerator's Moshi output) and map cleanly to domain models in `domain/model/` so UI/Domain layers never depend on network DTOs.
- Reuse the same `Moshi` instance inside `BlocksTypeConverter` to convert `List<Block>` ↔ `blocksJson` for Room.

### Rich-Text Engine (`domain/richtext/`)
- **Material 3 Typography Mapping:** `h1` → `headlineLarge`, `h2` → `headlineMedium`, `h3` → `headlineSmall`, `body` → `bodyLarge` (all in scalable `sp`).
- **Inline Style Mapping (`BlockSpanMapper`):** `bold` → `FontWeight.Bold`, `italic` → `FontStyle.Italic`, `underline` → `TextDecoration.Underline`.
- **Normalization (`SpanStyleEditor`):** Split spans at selection boundaries `[start, end)`, toggle target style, remove zero-length spans (keeping `[{ text: "", styles: [] }]` if empty), and merge adjacent spans with identical style sets. 100% pure Kotlin → fast JVM JUnit tests.

### Reactive State, A11y & Localization on Android
- **Unidirectional Data Flow (UDF):** Room `Flow<List<NoteEntity>>` → Repository `Flow<List<Note>>` → ViewModel `StateFlow<UiState>` → Compose `collectAsStateWithLifecycle()`.
- **A11y:** Soft Green WCAG AA tokens in `ui/theme/Color.kt`, `48dp` minimum touch targets, `semantics { heading() }`, explicit `contentDescription` + toggle state on toolbar chips.
- **i18n:** `values/strings.xml` (EN) + `values-in/strings.xml` (ID) with in-app toggle via `AppCompatDelegate.setApplicationLocales`. API `error.code` & `error.action.type` map to localized string resources.

### Local-First & First-Login Sync Flow
1. **Guest Mode:** Local edits save to Room with `syncStatus = LOCAL_ONLY`.
2. **Sign In to Sync:** `POST /auth/login` or `/auth/register` → save JWT + email in DataStore.
3. **Auto-Upload on First Login:** `SyncRepository` fetches `getPendingSyncNotes()` (`LOCAL_ONLY` + `PENDING_SYNC`) and calls `POST /api/v1/notes/sync` with `lastSyncedAt = null`.
4. **Apply Server Response:** `upsertNotes(serverNotes)` marked `SYNCED` (including `deletedAt` tombstones) and store `serverTime` as `lastSyncedAt`.

---

## 4. Backend API Technical Design (`sip-saya-catat-api`)

- **Runtime & Language:** Node.js 20+ (Plain JavaScript, ESM `"type": "module"`)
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
| **`sip-saya-catat-api`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 20 → `npm ci` → `npm run lint` → `npx prisma generate` → `npx prisma migrate deploy` (test SQLite) → `npm test` |
| **`sip-saya-catat-android`** | `.github/workflows/ci.yml` | PR & push to default branch | Setup JDK 17 → Gradle cache → ktlint check → `./gradlew testDebugUnitTest` → `./gradlew assembleDebug` → upload debug APK artifact |
| **`sip-saya-catat-android`** | `.github/workflows/release.yml` | Push tag `v*` (e.g., `v0.1.0-mvp`) | Setup JDK 17 → run unit tests → `./gradlew assembleDebug` *(or signed release APK)* → publish GitHub Release with APK |
| **`sip-saya-catat-web`** | `.github/workflows/ci.yml` | PR & push to `main` | Setup Node 20 → `npm ci` → `npm run lint` → `npm run build` |
