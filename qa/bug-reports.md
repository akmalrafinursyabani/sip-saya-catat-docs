# Bug Reports & Regression Traceability — Sip Saya Catat

> Real defects discovered during Sprint 1–2 real-device testing, documented using industry-standard QA Bug Reports with **Severity**, **Priority**, **Root Cause**, and **Linked Regression Tests**.

### Severity & Priority Reference
- **Severity (Technical Impact):** `Critical` (data loss / core flow unusable) · `High` (major feature broken) · `Medium` (degraded UX, workaround exists) · `Low` (minor cosmetic)
- **Priority (Business Urgency):** `P0` (Blocker — fix immediately) · `P1` (High — fix before release) · `P2` (Medium — fix in current sprint) · `P3` (Low — backlog)

---

## BUG-001 — Android Sync Always Fails with `400 VALIDATION_ERROR` on First Login
- **Status:** Fixed & Verified
- **Environment:** Android physical device (Debug build) + Express API `v0.1.0` (`POST /api/v1/notes/sync`)
- **Severity:** `Critical` | **Priority:** `P0`
- **Steps to Reproduce:**
  1. Launch Android app in Guest Mode and create 1 local note.
  2. Open **Settings → Sign in to sync** and log in with a valid account.
  3. Observe the automatic first-login sync request.
- **Actual Result:** Sync fails immediately with a validation error banner; API returns `400 VALIDATION_ERROR` (`lastSyncedAt must be a valid ISO-8601 UTC timestamp or null`).
- **Expected Result:** First-login sync sends `"lastSyncedAt": null` and `"deletedAt": null` and succeeds with `200 OK`, uploading the guest note.
- **Root Cause:** Moshi omits `null` JSON fields by default unless `.serializeNulls()` / `MoshiConverterFactory.create(moshi).withNullSerialization()` is enabled, causing required nullable fields in Zod's `syncNotesSchema` to be missing on the wire.
- **Fix & Regression Test:** Enabled `.withNullSerialization()` in `NetworkClientFactory.kt` (`PR #19`) + added wire-JSON regression test in `AuthInterceptorAndMoshiTest.kt`.

---

## BUG-002 — Synced Notes Remain Stuck as `PENDING_SYNC` and Linger Across Accounts After Sign-Out
- **Status:** Fixed & Verified
- **Environment:** Android physical device + Express API (`POST /api/v1/notes/sync`)
- **Severity:** `Critical` | **Priority:** `P0`
- **Steps to Reproduce:**
  1. Sign in as `email2@example.com`, create a note, and tap **Sync & sign out**.
  2. Sign in as `email1@example.com`.
  3. Observe the Home note list.
- **Actual Result:** `email2`'s note stayed marked `PENDING_SYNC` even after server confirmation and remained visible locally under `email1`'s account.
- **Expected Result:** Synced note transitions cleanly to `SYNCED`, and signing out clears `SYNCED` Room cache so `email1` only sees `email1`'s notes.
- **Root Cause:** Android's `Instant.now()` emitted 6-digit microseconds (`...123456Z`) while Node.js returned 3-digit milliseconds (`...123Z`), so the local timestamp appeared strictly newer than the server timestamp and skipped reconciliation.
- **Fix & Regression Test:** Truncated Android timestamps with `ChronoUnit.MILLIS`, reconciled against `pushedUpdatedAtById`, and cleared `SYNCED` notes on sign-out (`PR #19`) + added regression tests in `NoteSyncRepositoryTest.kt`.

---

## BUG-003 — Web Keyboard Shortcuts (`Ctrl+B` / `Ctrl+I` / `Ctrl+U`) Immediately Untoggle on Key Release
- **Status:** Fixed & Verified (`sip-saya-catat-web` commit `735d89a`, PR #4)
- **Environment:** Microsoft Edge + Windows 11 + 0.1.0
- **Severity:** Critical | **Priority:** P2
- **Steps to Reproduce:**
  1. Login into the website app
  2. Create a new or use existing note
  3. Use shortcut key, such as Ctrl+B, when typing words
  4. Type "Hi World!" with Ctrl+B, Ctrl+I, or Ctrl+U to use the text styling
- **Actual Result:** Word can still be customize, but need to hold the button or block the word first to change the styling
- **Expected Result:** Toggle the styling and release when user finished with the choosen styling
- **Root Cause:** Didn't hold the state/value to determine if the key shortcut still active/toggled on
- **Fix & Regression Test:** See if the key up's code hold the state until the user press the same key to disable the styling in one note session. Reset all key up shortcut whenever the user choose or create a new note

---

## BUG-004 — Pasting 5 Long Paragraphs on Web Causes Overlapping Lines
- **Status:** Fixed & Verified (`sip-saya-catat-web` commit `a4bf921`, PR #4)
- **Environment:** Microsoft Edge + Windows 11 + 0.1.0
- **Severity:** High | **Priority:** P1
- **Steps to Reproduce:**
  1. Login into the website app
  2. Create a new or use existing note
  3. Paste a long paragraph (use 5 paragraph on lipsum.com to generate long text)
- **Actual Result:** The text between break and paragraph collided each other, making the note unreadable
- **Expected Result:** Clean paste paragraph containing it's break and new paragraph respectively
- **Root Cause:** The line height doesn't work properly
- **Fix & Regression Test:** Rich text switching into normal block first, then apply the system guideline's paragraph styling

---

## BUG-005 — Deleting a Note Happened Immediately Without Confirmation Guard
- **Status:** Fixed & Verified (`sip-saya-catat-android` PR #20 + `sip-saya-catat-web` PR #5)
- **Environment:** Microsoft Edge + Windows 11 + 0.1.0
- **Severity:** High | **Priority:** P1
- **Steps to Reproduce:**
  1. Login into the website app
  2. Create a new or select existing note
  3. Click the trash icon
- **Actual Result:** Note disappeared instantly without warning and undo command
- **Expected Result:** Delete confirmation to prevent misclick
- **Root Cause:** UX principle state that every destructive action should be guard, at least once, to prevent user's panic/confusion
- **Fix & Regression Test:** Apply confirmation dialog with 2s delete button to be available
