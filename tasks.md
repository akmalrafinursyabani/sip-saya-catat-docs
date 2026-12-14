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

## Sprint 1 — Local-First Android Core + Node.js API + CI (Days 2–7) — COMPLETE

**Sprint Goal:** *Android works completely offline in Guest Mode with full rich-text formatting (H1–H3, Body, Lists, Bold, Italic, Underline) persisted in Room, AND the Node.js API passes automated tests for JWT Auth, Notes CRUD, and LWW Sync — both protected by GitHub Actions CI.*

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
- [x] **T1.4c — [#13](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/13) Editor Polish: compact paragraph spacing, reopen cursor fix, Google Docs-style Lists (`•`, `1.`, `a.`) & IME/Recomposition Performance** *(Merged via [PR #14](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/14))*
  - [x] Remove Compose `ParagraphStyle` double-break gap & fix cursor position when reopening saved notes
  - [x] Support `bullet_list` (`"- "` → `•`), `numbered_list` (`"1. "` → `1. → 2.`), and `alpha_list` (`"a. "` → `a. → b.`) with Enter continuation/exit, Backspace exit, H1↔Body empty-line cursor sizing, and toolbar buttons
  - [x] Preserve IME composition, isolate Compose recomposition scopes, and optimize `DocumentEditor` for lag-free real-device typing
- [x] **T1.5 — [#5](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/5) `[US-14]` Android GitHub Actions CI workflow** *(Merged via [PR #7](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/7))*
  - [x] Add `.github/workflows/ci.yml` (JDK 25, Gradle cache, `ktlint`, `testDebugUnitTest`, `lintDebug`, `assembleDebug`, APK artifact) & `.editorconfig`

### Backend API (`sip-saya-catat-api`)
- [x] **T1.6 — [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/1) `[US-06]` Express (Port 1411), Prisma SQLite & Email/Password JWT Auth** *(Merged via [PR #5](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/5) — built hands-on in Coach Mode)*
  - [x] Bootstrap ESM Node.js 3-layer layout (`routes` → `controllers` → `services`), `GET /api/v1/health`, `.env.example` (`PORT=1411`)
  - [x] Define Prisma `User` & `Note` schema + initial SQLite migration
  - [x] Implement `POST /auth/register`, `POST /auth/login`, `GET /auth/me` with `bcrypt`, `jsonwebtoken`, and `requireAuth` middleware
- [x] **T1.7 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/2) `[US-07]` Protected Notes CRUD, Zod validation & Notion-style errors** *(Merged via [PR #6](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/6))*
  - [x] Implement Zod v4 schemas mirroring `api-contract.yaml` + `error.middleware.js` with warm Notion-style messages
  - [x] Implement user-scoped `GET/POST/PUT/DELETE /api/v1/notes` (with `search`, `updatedAfter`, `includeDeleted`, soft-delete `deletedAt`)
- [x] **T1.8 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/3) `[US-08]` Last-Write-Wins Sync endpoint & Supertest suite** *(Merged via [PR #7](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/7))*
  - [x] Implement `POST /api/v1/notes/sync` (atomic LWW `updatedAt` merge + `serverUpdatedAt` delta pull + tombstones + cross-user protection)
  - [x] Write Vitest + Supertest integration suite (`auth.test.js`, `notes.test.js`, `sync.test.js` — 17 passing tests on isolated `prisma/test.db`)
- [x] **T1.9 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/4) `[US-14]` API GitHub Actions CI workflow** *(Merged via [PR #8](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/8))*
  - [x] Add `eslint.config.js` (ESLint 10 flat config) & `.github/workflows/ci.yml` (Node 22 LTS, `npm ci`, `npm run lint`, `npx prisma generate`, `npm test` — green in 26s)

### Sprint 1 Review & Retrospective — COMPLETE
- [x] Verify Sprint 1 Acceptance Criteria (Android `master` & API `main` both green in CI, 0 open Sprint 1 PRs/issues) & record retrospective notes below

---

## Sprint 2 — Android Cloud Sync + React.js Web Dashboard + CD & Case Study (Days 8–14) — IN PROGRESS

**Sprint Goal:** *Android guest users can sign in with email to auto-upload and sync notes seamlessly with the React.js Web Dashboard, with automated APK release delivery and portfolio case study documentation.*

- [x] **T2.1 — [android#15](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/15) `[US-09]` Android Retrofit + OkHttp JWT AuthInterceptor + Moshi DTOs & Optional "Sign in to Sync" screen** *(Merged via [PR #18](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/18))*
- [x] **T2.2 — [android#16](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/16) `[US-10]` Android First-Login Auto-Upload, Two-Way LWW Sync Engine, Safe Sign-Out Guard & Local/Cloud Banners** *(Merged via [PR #19](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/19))*
- [ ] **T2.3 — [web#1](https://github.com/akmalrafinursyabani/sip-saya-catat-web/issues/1) `[US-11/US-12]` React.js (Vite + Tailwind Soft Green A11y) Email Auth, reactive Sidebar Note List, EN/ID toggle & Web CI** *(Days 10–11)*
- [ ] **T2.4 — [web#2](https://github.com/akmalrafinursyabani/sip-saya-catat-web/issues/2) `[US-13]` React.js Rich-Text Block Editor (`blockHelpers.js`, `44px` A11y toolbar) & E2E Android ↔ Web round-trip sync verification** *(Day 12)*
- [ ] **T2.5 — [android#17](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/17) `[US-15]` Android Delete Confirmation Dialog, Compose UI regression tests & GitHub Actions `release.yml` (`v0.1.0-mvp` → downloadable APK)** *(Day 13)*
- [ ] **T2.6 — [docs#1](https://github.com/akmalrafinursyabani/sip-saya-catat-docs/issues/1) Sprint 2 Review, Retrospective, Portfolio Demo Screenshots & Case Study READMEs** *(Day 14)*

---

## Retrospective Log

### Sprint 0 Retrospective (Day 1)
- **Went well:** Locked down SDD contracts (`requirements.md`, `designs.md`, `api-contract.yaml`, `tasks.md`), separated 4 clean repos, and configured unified GitHub Projects Kanban automation before writing a line of code.
- **Next focus:** Keep PRs small (1 issue per branch) and verify green CI early in Sprint 1.

### Sprint 1 Retrospective (Days 2–7)
- **Went well:**
  - Shipped all 9 Sprint 1 issues + 2 real-device Android UX polish PRs (`#11`, `#13`) with 1-issue-per-PR discipline and green GitHub Actions CI on both `android` (`master`) and `api` (`main`).
  - Real-device testing caught subtle Compose `BasicTextField` bugs (IME composition resets causing lag, `ParagraphStyle` double-newline gaps, reopen cursor placement) that unit tests alone wouldn't have surfaced.
  - Hands-on Coach Mode on `T1.6` solidified Node.js ESM imports, Prisma Client, `bcrypt`, JWT middleware, and Express 5 error envelopes; ESLint 10 + Vitest/Supertest CI caught a duplicate import and a hardcoded date bug before merge.
- **What to improve in Sprint 2:**
  - Always use relative timestamps (`Date.now() + offset`) instead of fixed calendar dates in automated tests.
  - Add targeted regression tests for destructive UX flows (starting with the Android Delete Confirmation Dialog in `T2.5`).
  - Keep SDD `api-contract.yaml` as the exact contract when generating Android Moshi DTOs (`T2.1`) and Web API helpers (`T2.3`).
