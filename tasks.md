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
- [ ] **T1.1 — [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/1) `[US-03]` Package rename, Soft Green M3 A11y theme & EN/ID strings** *(Days 2–3)*
  - [ ] Rename `namespace` and `applicationId` from `com.example.myapplication` → `id.arafindev.sipsayacatat`
  - [ ] Implement Soft Green WCAG 2.1 AA Material 3 palette & scalable `sp` typography in `ui/theme/`
  - [ ] Add `res/values/strings.xml` (EN) & `res/values-in/strings.xml` (ID) with warm Notion-style copy
  - [ ] Clean up `.gitignore` (`desktop.ini`, `.idea/.name`)
- [ ] **T1.2 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/2) `[US-03]` Room DB, Moshi TypeConverter & reactive Note List screen** *(Days 2–3)*
  - [ ] Add Room + KSP + Moshi (`moshi-kotlin`, `moshi-kotlin-codegen`) + Navigation Compose dependencies
  - [ ] Implement `NoteEntity`, `BlocksTypeConverter` (Moshi), `NoteDao`, `AppDatabase`, `NoteRepositoryImpl`
  - [ ] Implement reactive `NoteListViewModel` (`StateFlow<NoteListUiState>`) & `NoteListScreen` (search, empty/loading states, EN/ID switcher, `48dp` FAB)
- [ ] **T1.3 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/3) `[US-04/US-05]` Pure-Kotlin Rich-Text Block/Span engine & JUnit tests** *(Days 4–5)*
  - [ ] Implement domain models (`Note`, `Block`, `BlockType`, `TextSpan`, `InlineStyle`)
  - [ ] Implement `BlockSpanMapper` (`List<TextSpan> <-> AnnotatedString`) & `SpanStyleEditor` (split/toggle/merge spans)
  - [ ] Write JVM JUnit tests covering headings (`h1–h3`, `body`), combined B/I/U styles, empty blocks, and Moshi JSON round-trips
- [ ] **T1.4 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/4) `[US-04/US-05]` Compose Note Editor & 48dp A11y formatting toolbar** *(Days 4–5)*
  - [ ] Build `NoteEditorScreen` + `NoteEditorViewModel` (reactive state + debounced auto-save to Room)
  - [ ] Build `FormattingToolbar` (`H1`, `H2`, `H3`, `Body`, `B`, `I`, `U`) with `48dp` touch targets, `contentDescription`, and active state semantics
- [ ] **T1.5 — [#5](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/5) `[US-14]` Android GitHub Actions CI workflow** *(Day 5)*
  - [ ] Add `.github/workflows/ci.yml` (JDK 17, Gradle cache, ktlint, `testDebugUnitTest`, `assembleDebug`, APK artifact)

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
