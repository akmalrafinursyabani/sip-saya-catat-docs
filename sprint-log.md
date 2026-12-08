# Sprint Log — Sip Saya Catat

Lightweight Agile daily check-ins, Sprint Reviews, and Retrospectives.

---

## Sprint 0 — SDD Specifications & Agile Setup (Day 1)
- **Completed:**
  - Approved `spec-mvp.md` (Local-First Android + Optional Email JWT Sync, Soft Green WCAG 2.1 AA design tokens, EN/ID localization, 2-week Sprint plan).
  - Approved `api-contract.yaml` (OpenAPI 3.0.3 on Port `1411`, JSON Blocks/Spans, Notion-style error envelopes, Last-Write-Wins `/notes/sync`).
  - Approved `architecture.md` (Android Clean Architecture + Room/StateFlow, Node.js 3-layer Express + Prisma, React + Tailwind CSS, per-repo GitHub Actions CI/CD).
  - Created unified GitHub Projects Kanban board ([Projects #1](https://github.com/users/akmalrafinursyabani/projects/1)) with cross-repo Auto-add workflows.
  - Connected all 4 repositories (`docs`, `api`, `android`, `web`).

---

## Sprint 1 Issue Backlog (Ready to Create on GitHub)

Create these issues in their respective repos — your Kanban Auto-add workflows will pull them into the board automatically. Move them to **Ready**!

### In `sip-saya-catat-android`
1. **`[US-03] Rename package to id.akmal.sipsayacatat, Soft Green M3 A11y theme & EN/ID strings`**
   - Refactor `com.example.myapplication` → `id.akmal.sipsayacatat`.
   - Add Soft Green WCAG 2.1 AA Material 3 palette (`#2D6A4F`, `#D8F3DC`, `#1B4332`) & scalable `sp` typography.
   - Add `values/strings.xml` (EN) & `values-in/strings.xml` (ID) with warm Notion-style copy.
2. **`[US-03] Set up Room local database & reactive Note List screen (StateFlow)`**
   - Add Room + KSP + Kotlinx Serialization dependencies.
   - Implement `NoteEntity` (`id` UUID v4, `title`, `blocksJson`, timestamps, `deletedAt`, `syncStatus`), `NoteDao`, `NoteRepository`.
   - Build reactive Compose Note List screen (search, empty/loading states, EN/ID switcher, FAB).
3. **`[US-04/US-05] Implement pure-Kotlin Rich-Text Block/Span engine & JUnit tests`**
   - Build `BlockSpanMapper` (`List<TextSpan> <-> AnnotatedString`) and `SpanStyleEditor` (toggle `bold`/`italic`/`underline`, split/merge spans).
   - Write comprehensive JVM unit tests covering headings (`h1–h3`, `body`), combined styles, and edge cases.
4. **`[US-04/US-05] Build Compose Note Editor & 48dp A11y formatting toolbar`**
   - Editable title + block list + bottom formatting toolbar (`H1`, `H2`, `H3`, `Body`, `B`, `I`, `U`) with `48dp` touch targets and accessibility semantics.
   - Auto-save changes reactively to Room.
5. **`[US-14] Add Android GitHub Actions CI workflow`**
   - Run ktlint, `./gradlew testDebugUnitTest`, and `./gradlew assembleDebug` on every PR and push to `main`/`master`.

### In `sip-saya-catat-api`
6. **`[US-06] Bootstrap Express (Port 1411), Prisma SQLite & Email/Password JWT Auth`**
   - 3-layer ESM structure (`routes` → `controllers` → `services`), `GET /api/v1/health`, Prisma `User` & `Note` schema.
   - Implement `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `GET /api/v1/auth/me` with `bcrypt` + `jsonwebtoken` + `requireAuth` middleware.
7. **`[US-07] Implement protected Notes CRUD, Zod block validation & Notion-style error handler`**
   - Implement `GET/POST/PUT/DELETE /api/v1/notes` (soft-delete `deletedAt`, user-scoped queries).
   - Validate `Block` (`h1–h3`, `body`) & `TextSpan` (`bold`, `italic`, `underline`) strictly via Zod against `api-contract.yaml`.
8. **`[US-08] Implement POST /api/v1/notes/sync (Last-Write-Wins) & Supertest suite`**
   - Implement atomic Last-Write-Wins merge (`updatedAt` comparison, `serverUpdatedAt` delta pull, `deletedAt` tombstones).
   - Write Supertest tests covering Auth, Notes CRUD, Zod validation, and first-login sync scenarios.
9. **`[US-14] Add API GitHub Actions CI workflow`**
   - Run ESLint, Prisma generate/migrate test DB, and automated API tests on every PR and push to `main`.
