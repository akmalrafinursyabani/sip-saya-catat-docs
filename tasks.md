# Tasks & Sprint Tracker — Sip Saya Catat (MVP)

> **Live Progress File (SDD — NEXT)**
> **Kanban Board:** [Sip Saya Catat GitHub Project](https://github.com/users/akmalrafinursyabani/projects/1)
> **Companion Docs:** [requirements.md](./requirements.md) | [designs.md](./designs.md) | [api-contract.yaml](./api-contract.yaml)

### Working Agreements
- **Branching:** One issue (or sub-task) per branch (`feat/...`, `fix/...`, `docs/...`, `ci/...`).
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `ci:`).
- **Kanban Sync:** Reference `Closes #<issue-number>` in every PR description so merging closes the issue and moves the card to **Done**.

---

## Sprint 0 — SDD Specifications & Agile Setup (Day 1) — COMPLETE

- [x] Define product vision, MoSCoW scope, Soft Green WCAG AA palette, EN/ID UX copy, and User Stories ([requirements.md](./requirements.md))
- [x] Finalize OpenAPI 3.0.3 contract on Port `1411` with JSON blocks & LWW Sync ([api-contract.yaml](./api-contract.yaml))
- [x] Finalize technical design: Room DAO, Moshi + RoboPOJOGenerator, Express 3-layer + Prisma, React + Tailwind, CI/CD ([designs.md](./designs.md))
- [x] Initialize & connect all 4 repositories (`docs`, `api`, `android`, `web`)
- [x] Set up unified GitHub Projects Kanban board with cross-repo Auto-add workflows (`is:issue,pr is:open`)
- [x] Create and populate all 9 Sprint 1 issues on GitHub

---

## Sprint 1 — Local-First Android Core + Node.js API + CI (Days 2–7)

**Sprint Goal:** *Android works completely offline in Guest Mode with full rich-text formatting (H1–H3, Body, Bold, Italic, Underline) persisted in Room, AND the Node.js API passes automated tests for JWT Auth, Notes CRUD, and LWW Sync — both protected by GitHub Actions CI.*

### Android (`sip-saya-catat-android`)
- [x] **T1.1 — [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/1) `[US-03]` Package rename, Soft Green M3 A11y theme & EN/ID strings** *(Merged via [PR #6](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/6))*
  - [x] Rename `namespace` and `applicationId` from `com.example.myapplication` → `id.arafindev.sipsayacatat`
  - [x] Implement Soft Green WCAG 2.1 AA Material 3 palette & Plus Jakarta Sans scalable `sp` typography in `ui/theme/`
  - [x] Add `res/values/strings.xml` (EN), `res/values-in/strings.xml` (ID) & `res/xml/locales_config.xml` with warm Notion-style copy
  - [x] Clean up `.gitignore` (`desktop.ini`, `.idea/.name`) & pass `./gradlew testDebugUnitTest assembleDebug`
- [x] **T1.2 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/2) `[US-03]` Room DB, Moshi TypeConverter & reactive Note List screen** *(Merged via [PR #8](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/8))*
  - [x] Add Room `2.8.5` + KSP `2.3.15` + Moshi `1.15.2` (`moshi-kotlin`, `moshi-kotlin-codegen`) + Navigation Compose + AppCompat dependencies
  - [x] Implement KMP-ready `domain/` + `NoteEntity`, `BlocksTypeConverter` (Moshi), `NoteDao`, `AppDatabase`, `NoteRepositoryImpl`
  - [x] Implement reactive `NoteListViewModel` (`StateFlow`) & `NoteListScreen` (search, empty/loading states, EN/ID switcher, `48dp` FAB, 4 Compose `@Preview`s) + unit tests
- [x] **T1.3 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/3) `[US-04/US-05]` Pure-Kotlin Rich-Text Block/Span engine & JUnit tests** *(Merged via [PR #9](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/9))*
  - [x] Implement domain models (`Note`, `Block`, `BlockType`, `TextSpan`, `InlineStyle`)
  - [x] Implement `BlockSpanMapper` (`List<TextSpan> <-> AnnotatedString`) & `SpanStyleEditor` (split/toggle/merge/diff spans)
  - [x] Write JVM JUnit tests covering headings (`h1–h3`, `body`), combined B/I/U styles, empty blocks, and Moshi JSON round-trips
- [x] **T1.4 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/4) `[US-04/US-05]` Compose Note Editor & 48dp A11y formatting toolbar** *(Merged via [PR #10](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/10))*
  - [x] Build `NoteEditorScreen`, `NoteEditorViewModel` (reactive state + 600ms debounced auto-save + flush on Back), `FriendlyStateBanner` & Navigation Compose wiring
  - [x] Build sticky `FormattingToolbar` (`H1`, `H2`, `H3`, `Body`, `B`, `I`, `U`) with `48dp` touch targets, `imePadding`, `contentDescription`, active state semantics, Compose `@Preview`s & `NoteEditorViewModelTest`
- [x] **T1.4b — [#11](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/11) `[US-03]` Note List UX Polish: locale dates, Latest/Oldest filter, highlighted search snippets & Bottom Nav Settings** *(Merged via [PR #12](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/12))*
  - [x] Locale-aware dates (EN: `December, 12 2026` / ID: `12 Desember 2026`)
  - [x] Latest / Oldest (`Terbaru` / `Terlama`) reactive sort filter chips
  - [x] Full-text title + body search with Soft Green highlighted matches & contextual ellipses (`… such as [fried] egg …`)
  - [x] 2-tab Bottom Navigation Bar (`Notes` + `Settings`) with EN/ID switcher & DataStore-persisted Theme (`System` / `Light` / `Dark`) + `@Preview`s & unit tests
- [ ] **T1.4c — [#13](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/13) Editor Polish: compact paragraph spacing, reopen cursor fix & Google Docs-style Bullet (`- `) / Numbered (`1. `) auto-lists** *(In Review — [PR #14](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/14))*
  - [x] Remove Compose `ParagraphStyle` double-break gap & fix cursor position when reopening saved notes
  - [x] Support `bullet_list` (`"- "` → indented `•`) and `numbered_list` (`"1. "` → indented `1. → 2. → 3.`) with Enter continuation/exit & Backspace exit
  - [x] Fit all 7 formatting toolbar buttons cleanly on `360dp` screens + unit tests
- [x] **T1.5 — [#5](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/5) `[US-14]` Android GitHub Actions CI workflow** *(Merged via [PR #7](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/7))*
  - [x] Add `.github/workflows/ci.yml` (JDK 25, Gradle cache, `ktlint`, `testDebugUnitTest`, `lintDebug`, `assembleDebug`, APK artifact) & `.editorconfig`

### Backend API (`sip-saya-catat-api`)
- [ ] **T1.6 — [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/1) `[US-06]` Express (Port 1411), Prisma SQLite & Email/Password JWT Auth** *(Day 6)*
  - [ ] Bootstrap ESM Node.js 3-layer layout (`routes` → `controllers` → `services`), `GET /api/v1/health`, `.env.example` (`PORT=1411`)
  - [ ] Define Prisma `User` & `Note` schema + initial SQLite migration
  - [ ] Implement `POST /auth/register`, `POST /auth/login`, `GET /auth/me` with `bcrypt`, `jsonwebtoken`, and `requireAuth` middleware
- [ ] **T1.7 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/2) `[US-07]` Protected Notes CRUD, Zod validation & Notion-style errors** *(Day 6)*
  - [ ] Implement Zod schemas mirroring `api-contract.yaml` + `error.middleware.js` with warm Notion-style messages
  - [ ] Implement user-scoped `GET/POST/PUT/DELETE /api/v1/notes` (with `search`, `updatedAfter`, `includeDeleted`, soft-delete `deletedAt`)
- [ ] **T1.8 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/3) `[US-08]` Last-Write-Wins Sync endpoint & Supertest suite** *(Day 7)*
  - [ ] Implement `POST /api/v1/notes/sync` (LWW `updatedAt` merge + `serverUpdatedAt` delta pull + tombstones)
  - [ ] Write Supertest integration tests (`auth.test.js`, `notes.test.js`, `sync.test.js`)
- [ ] **T1.9 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/4) `[US-14]` API GitHub Actions CI workflow** *(Day 7)*
  - [ ] Add `.github/workflows/ci.yml` (Node 20, ESLint, Prisma generate/migrate test DB, `npm test`)

### Sprint 1 Review & Retrospective *(End of Day 7)*
- [ ] Verify Sprint 1 Acceptance Criteria & record retrospective notes below

---

## Sprint 2 — Android Cloud Sync + React.js Web Dashboard + CD & Case Study (Days 8–14)

**Sprint Goal:** *Android guest users can sign in with email to auto-upload and sync notes seamlessly with the React.js Web Dashboard, with automated APK release delivery and portfolio case study documentation.*

*(Issues to be created on GitHub at the start of Sprint 2)*

- [ ] **T2.1 `[US-09]` Android Retrofit + OkHttp JWT AuthInterceptor + Moshi DTOs (RoboPOJOGenerator) & Optional "Sign in to Sync" screen** *(Days 8–9)*
- [ ] **T2.2 `[US-10]` Android First-Login Auto-Upload & Two-Way LWW Sync Engine + Local/Cloud Notion-style banners + unit tests** *(Days 8–9)*
- [ ] **T2.3 `[US-11/US-12]` React.js (Vite + Tailwind Soft Green A11y) Email Auth, reactive Sidebar Note List, EN/ID toggle & Web CI** *(Days 10–11)*
- [ ] **T2.4 `[US-13]` React.js Rich-Text Block Editor (`blockHelpers.js`, `44px` A11y toolbar) & E2E Android ↔ Web round-trip sync verification** *(Day 12)*
- [ ] **T2.5 `[US-15]` Android Compose UI tests, UX polish & GitHub Actions `release.yml` (`v0.1.0-mvp` → downloadable APK)** *(Day 13)*
- [ ] **T2.6 Sprint 2 Review, Retrospective, Portfolio Demo GIF/Screenshots & Case Study READMEs** *(Day 14)*

---

## Retrospective Log

### Sprint 0 Retrospective (Day 1)
- **Went well:** Locked down SDD contracts (`requirements.md`, `designs.md`, `api-contract.yaml`, `tasks.md`), separated 4 clean repos, and configured unified GitHub Projects Kanban automation before writing a line of code.
- **Next focus:** Keep PRs small (1 issue per branch) and verify green CI early in Sprint 1.
