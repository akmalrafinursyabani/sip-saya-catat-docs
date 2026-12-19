# Tasks & Sprint Tracker — Sip Saya Catat (MVP `v0.1.0-mvp`)

> **Live Progress File (SDD — NEXT)**
> **Status:** **MVP `v0.1.0-mvp` SHIPPED** · **Sprint 3 (QA Automation & Product Polish) IN PROGRESS**
> **Kanban Board:** [Sip Saya Catat GitHub Project](https://github.com/users/akmalrafinursyabani/projects/1)
> **Companion Docs:** [requirements.md](./requirements.md) | [designs.md](./designs.md) | [api-contract.yaml](./api-contract.yaml) | [QA Test Plan](./qa/test-plan.md)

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
- [x] **T1.2 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/2) `[US-03]` Room DB, Moshi TypeConverter & reactive Note List screen** *(Merged via [PR #8](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/8))*
- [x] **T1.3 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/3) `[US-04/US-05]` Pure-Kotlin Rich-Text Block/Span engine & JUnit tests** *(Merged via [PR #9](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/9))*
- [x] **T1.4 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/4) `[US-04/US-05]` Compose Note Editor & 48dp A11y formatting toolbar** *(Merged via [PR #10](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/10))*
- [x] **T1.4b — [#11](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/11) `[US-03]` Note List UX Polish: locale dates, Latest/Oldest filter, highlighted search snippets & Bottom Nav Settings** *(Merged via [PR #12](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/12))*
- [x] **T1.4c — [#13](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/13) Editor Polish: compact paragraph spacing, reopen cursor fix, Google Docs-style Lists (`•`, `1.`, `a.`) & IME/Recomposition Performance** *(Merged via [PR #14](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/14))*
- [x] **T1.5 — [#5](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/5) `[US-14]` Android GitHub Actions CI workflow** *(Merged via [PR #7](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/7))*

### Backend API (`sip-saya-catat-api`)
- [x] **T1.6 — [#1](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/1) `[US-06]` Express (Port 1411), Prisma SQLite & Email/Password JWT Auth** *(Merged via [PR #5](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/5) — built hands-on in Coach Mode)*
- [x] **T1.7 — [#2](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/2) `[US-07]` Protected Notes CRUD, Zod validation & Notion-style errors** *(Merged via [PR #6](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/6))*
- [x] **T1.8 — [#3](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/3) `[US-08]` Last-Write-Wins Sync endpoint & Supertest suite** *(Merged via [PR #7](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/7))*
- [x] **T1.9 — [#4](https://github.com/akmalrafinursyabani/sip-saya-catat-api/issues/4) `[US-14]` API GitHub Actions CI workflow** *(Merged via [PR #8](https://github.com/akmalrafinursyabani/sip-saya-catat-api/pull/8))*

### Sprint 1 Review & Retrospective — COMPLETE
- [x] Verify Sprint 1 Acceptance Criteria (Android `master` & API `main` both green in CI, 0 open Sprint 1 PRs/issues) & record retrospective notes below

---

## Sprint 2 — Android Cloud Sync + React.js Web Dashboard + CD & Case Study (Days 8–14) — COMPLETE

**Sprint Goal:** *Android guest users can sign in with email to auto-upload and sync notes seamlessly with the React.js Web Dashboard, with automated APK release delivery and portfolio case study documentation.*

- [x] **T2.1 — [android#15](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/15) `[US-09]` Android Retrofit + OkHttp JWT AuthInterceptor + Moshi DTOs & Optional "Sign in to Sync" screen** *(Merged via [PR #18](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/18))*
- [x] **T2.2 — [android#16](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/16) `[US-10]` Android First-Login Auto-Upload, Two-Way LWW Sync Engine, Safe Sign-Out Guard & Local/Cloud Banners** *(Merged via [PR #19](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/19))*
- [x] **T2.3 — [web#1](https://github.com/akmalrafinursyabani/sip-saya-catat-web/issues/1) `[US-11/US-12]` React.js (Vite + Tailwind Soft Green A11y) Email Auth, reactive Sidebar Note List, EN/ID toggle & Web CI** *(Merged via [PR #3](https://github.com/akmalrafinursyabani/sip-saya-catat-web/pull/3))*
- [x] **T2.4 — [web#2](https://github.com/akmalrafinursyabani/sip-saya-catat-web/issues/2) `[US-13]` React.js Unified Rich-Text Block Editor (`blockHelpers.js`, `44px` A11y toolbar, `Ctrl+B/I/U`, `Shift+Arrow` cross-block selection, Mobile Master-Detail) & Android ↔ Web round-trip sync verification** *(Merged via [PR #4](https://github.com/akmalrafinursyabani/sip-saya-catat-web/pull/4) & [PR #5](https://github.com/akmalrafinursyabani/sip-saya-catat-web/pull/5))*
- [x] **T2.5 — [android#17](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/17) `[US-15]` Android 2s Animated Delete Confirmation Dialog (Editor + NoteList), danger Trash icons, targeted ViewModel & Compose UI regression tests & `.github/workflows/release.yml` (`v0.1.0-mvp` → downloadable APK)** *(Merged via [PR #20](https://github.com/akmalrafinursyabani/sip-saya-catat-android/pull/20) & released as [`v0.1.0-mvp`](https://github.com/akmalrafinursyabani/sip-saya-catat-android/releases/tag/v0.1.0-mvp))*
- [x] **T2.6 — [docs#1](https://github.com/akmalrafinursyabani/sip-saya-catat-docs/issues/1) Sprint 2 Review, Retrospective & Portfolio Case Study READMEs across all 4 repos**

---

## Sprint 3 — QA Automation & Product Polish — IN PROGRESS

**Sprint Goal:** *Establish full-pyramid QA Engineering discipline (Test Plan, Test Case Matrix, Bug Reports & Playwright Web E2E POM in GitHub Actions CI) alongside Android foreground delta auto-sync & expanded Compose UI journey tests.*

- [x] **T3.1 — [docs#3](https://github.com/akmalrafinursyabani/sip-saya-catat-docs/issues/3) QA Artifacts Pack: Test Plan (`qa/test-plan.md`), Test Case Matrix (`qa/test-cases.md`) & Real Bug Reports (`qa/bug-reports.md`)** *(Completed hands-on in Coach Mode)*
- [ ] **T3.2 — [web#6](https://github.com/akmalrafinursyabani/sip-saya-catat-web/issues/6) Playwright Web E2E Automation Suite (Page Object Model, Desktop + Mobile `390×844` Viewports & CI HTML Report)** *(Coach Mode)*
- [ ] **T3.3 — [android#21](https://github.com/akmalrafinursyabani/sip-saya-catat-android/issues/21) Android Foreground Delta Auto-Sync + 5s `"See new note"` Snackbar & Expanded Compose UI Journey Tests**

---

## Sprint 4+ — Post-MVP Backlog (Deliberately Parked to Keep Sprints Focused)

- [ ] **7-Day Soft-Delete Trash / Bin** (Gmail-style Trash view with 7-day auto-purge and 1-tap Restore across Android, API, and Web)
- [ ] **Visual Organization (Trello-Inspired Boards, Columns & Color Tags)**
- [ ] **Postman + Newman API Collection / Appium-Maestro Black-Box Mobile E2E** *(optional QA expansion)*
- [ ] **Kotlin Multiplatform (KMP) Shared Domain Module** (sharing `domain/model` & `domain/richtext` across Android and iOS/Desktop)
- [ ] **Production Cloud Deployment** (PostgreSQL + managed Node.js API hosting + HTTPS release build flavor + release keystore signing)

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

### Sprint 2 Retrospective (Days 8–14) — MVP `v0.1.0-mvp` Shipped!
- **Went well:**
  - Achieved true **end-to-end Android ↔ Express API ↔ React Web** sync with zero schema drift (`api-contract.yaml` stayed valid throughout Sprint 2).
  - Real-device USB phone + mobile browser testing surfaced 5 high-impact production edge cases and drove clean engineering fixes backed by regression tests:
    1. **Moshi Null Serialization:** Moshi dropped `null` fields by default (`lastSyncedAt: null`, `deletedAt: null`), triggering `400 VALIDATION_ERROR` → fixed with `MoshiConverterFactory.create(moshi).withNullSerialization()` + wire-JSON unit test.
    2. **Microsecond vs. Millisecond LWW Drift:** JVM `Instant.now()` produced 6-digit microseconds while Node.js ISO strings returned 3-digit milliseconds, causing synced notes to appear newer locally and linger after sign-out → fixed with `ChronoUnit.MILLIS` truncation + snapshot reconciliation + multi-account Room cleanup on sign-out.
    3. **Keyboard Shortcut `keyup` Race on Web:** Releasing `Ctrl+B/I/U` re-read the unstyled cursor and wiped toggled typing styles → fixed by tracking actual selection movement in `selectionRef`.
    4. **Unified Single-Surface Web Editor & Normal Block Flow:** Migrating from per-block `contentEditable` islands to one unified `contentEditable` surface enabled native `Shift+ArrowUp/Down` and mouse drag across paragraphs, and switching from `flex-col` to `block` flow fixed long pasted paragraph overlap.
    5. **Cross-Platform Destructive Action Guard:** Shipped a 2-second left-to-right animated danger fill confirmation dialog with danger-tinted Trash icons across both Android (Home + Editor) and Web (Sidebar + Editor), protected by targeted JVM + Compose UI regression tests.
  - Kept strict MVP scope discipline — parked nice-to-have ideas (7-Day Trash, real-time SSE/polling snackbars, Web visual redesign) cleanly into Sprint 3 instead of derailing the release.
  - Automated CI/CD across all 3 code repos (**102 automated tests total**: 58 Android JVM + Compose UI tests, 17 API integration tests, 27 Web unit tests) plus automated tag-driven APK release delivery (`v0.1.0-mvp`).
- **Next milestone (Sprint 3):** Tackle 7-Day Trash/Bin, real-time sync notifications, and production cloud deployment.
