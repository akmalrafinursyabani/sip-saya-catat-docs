# Test Case Matrix — Sip Saya Catat

> **Traceability Hub:** Every automated test in Android (`JUnit`/`Compose`), API (`Supertest`), and Web (`Vitest`/`Playwright`) maps back to a Test Case ID (`TC-XXX`) in this matrix.

---

## 1. Authentication & Session Management

| ID | Type | Title | Precondition | Steps | Expected Result | Layer | Automated? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-001** | Positive | Register new user with valid email & 8-char password | Fresh email not in DB | 1. Switch to **Create account** tab.<br>2. Enter valid email & 8+ char password.<br>3. Submit form. | Account created (`201`), JWT stored, user lands on Dashboard with `Welcome, <email>!` greeting & toast. | API + Web E2E | API Yes / E2E Planned (`T3.2`) |
| **TC-002** | Negative | Login with wrong password shows concise danger banner | Existing registered account | 1. Enter valid email & wrong password.<br>2. Click **Sign in**. | `401`, compact danger banner displays *"Incorrect email or password. Please try again."* (or ID equivalent) with **no Retry button**; user stays on Auth screen. | Android + API + Web E2E | Unit/API Yes / E2E Planned (`T3.2`) |
| **TC-003** | Boundary | Register with 7-char password vs. 8-char password | On **Create account** tab | 1. Enter valid email + `7`-char password → Submit.<br>2. Change password to `8` chars → Submit. | `7` chars shows inline validation error & blocks submit; `8` chars succeeds. | Android + API + Web E2E | Unit/API Yes / E2E Planned (`T3.2`) |
| **TC-004** | Positive | Sign out always prompts confirmation and clears session | Signed in on Dashboard | 1. Click outlined danger **Sign out**.<br>2. Click **Cancel** first.<br>3. Click **Sign out** again → Confirm. | Step 2 keeps user signed in. Step 3 clears token/session, returns to Auth screen, and shows sign-out toast. | Android + Web E2E | Planned (`T3.2`) |

---

## 2. Notes CRUD, Search & Localization

| ID | Type | Title | Precondition | Steps | Expected Result | Layer | Automated? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-005** | Positive | Create note, edit title/body, reload persists data | Signed in on Web Dashboard | 1. Click **+ New note**.<br>2. Type title & body.<br>3. Wait for *"Saved to your account"*.<br>4. Reload browser page. | Note remains in sidebar and editor displays the exact saved title & body after reload. | Web E2E | Planned (`T3.2`) |
| **TC-006** | Boundary | Note title at 200 chars vs. 201 chars | Note open in Editor | 1. Paste `200`-char title → auto-save.<br>2. Attempt to type 201st char (or send `201`-char title to API). | `200` chars saves cleanly (`200 OK`); UI clamps at `200` chars and API rejects `201` chars with `400 VALIDATION_ERROR`. | API + Web | API Yes |
| **TC-007** | Positive | Instant EN ↔ Bahasa Indonesia toggle updates UI & date format | On Dashboard with >= 1 note | 1. Click **EN** → check note card date.<br>2. Click **ID** → check note card date & buttons. | EN displays `Month, D YYYY` (e.g., `December, 12 2026`); ID displays `D Bulan YYYY` (e.g., `12 Desember 2026`) and Indonesian labels instantly without reload. | Android + Web | Unit Yes / E2E Planned (`T3.2`) |
| **TC-008** | Security | User B cannot read, update, or delete User A's note (IDOR) | User A created note `N1`; User B has valid JWT | 1. As User B, call `GET`, `PUT`, and `DELETE /api/v1/notes/N1`. | API returns `404 NOT_FOUND` (`SYNC_ACCOUNT`), never leaks note content, and User A's note remains intact. | API Integration | Yes (`notes.test.js`) |

---

## 3. Rich-Text Block Editor 

| ID | Type | Title | Precondition | Steps | Expected Result | Layer | Automated? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-009** | Positive | Use the formatting text tool of Bold, Italic, Underline | `Signed in on Website` | 1. Click New Note or choose existing note<br>2. Write "My Note is Awesome, right?", highlight "Note" with Bold, "Awesome" with underline, and "right" with italic.    | "Only 'Note' is Bold, 'Awesome' is Underlined, 'right' is Italic | Web E2E | Planned (`T3.2`) |
| **TC-010** | Regression | Text Styling Works with Toggling the Shortcut Respectively | `Signed in on Website` | Press & release Ctrl+B with no text selected → toolbar B stays lit → type "Hello" (bold) → press Ctrl+B again → type " world" | While the formatting enabled, the words change styling until the choosen formatting is disabled | Web E2E | Planned (`T3.2`) |
| **TC-011** | Positive | Markdown for listing style when using shortcut word (`-`, `a.`, `1.`) | Signed in on Both Platform | 1. Create or choose existing note<br>2. Use auto-list prefix by typing the word, such as "- " for bullet list, "1. " for number list, and "a. " for text list.<br> | Note's text comes with auto-list format with a left indent ~2-4px | Android + Web E2E | Unit Yes / E2E Planned (`T3.2`) |
| **TC-012** | Regression |   Pasting 5 long paragraphs renders cleanly without overlapping lines (BUG-004) | Signed in on Web | 1. Create or select existing note<br>2. Paste long paragraph (use 5 paragraphs from lipsum.com) | Paragraph pasted correctly without breaking the line between sentences | Web E2E | Planned (`T3.2`) |

---

## 4. 2-Second Delete Confirmation Guard

| ID | Type | Title | Precondition | Steps | Expected Result | Layer | Automated? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-013** | Negative |     Click the delete button on < 2-second before the button enabled (BUG-005) | Existing note is chosen | Click the trash icon, then click the Delete Note button in < 2 second | Platform blocked the action and stays disabled until > 2.0 second | Android + Web E2E | Android Yes / E2E Planned (`T3.2`) |
| **TC-014** | Boundary |  Lock Delete Note button until >= 2.0 second meet | Existing note is chosen | 1. Click the trash icon<br>2. Wait until > 2.0 second passed<br>3. Click the Delete Note button | Note deleted after waiting for > 2.0s and Delete Note button is clicked | Android + Web E2E | Android Yes / E2E Planned (`T3.2`) |
| **TC-015** | Positive | Show confirmation after waiting > 2.0s and click the Delete Note button | Existing note is chosen | 1. Click the trash icon<br>2. Wait until > 2.0 second passed<br>3. Click the Delete Note button<br> | A toast shown with message: "Note deleted" | Android + Web E2E | Android Yes / E2E Planned (`T3.2`) |
| **TC-016** | UX / Escape | Cancel Button, Esc key, and Android Back is available to safely dismiss dialogue | Existing note is chosen and delete dialog has shown |  Use the Cancel button to dismiss the dialogue<br>1. Web: Press `Esc` key<br>2. Android: Use `Back` button | Giving user clear and flexibility to dismiss the dialogue (Note to improve: Should be assert-type (success/fail) writing | Android + Web E2E | Android Yes / E2E Planned (`T3.2`) |

---

## 5. Cross-Platform Sync & Mobile Responsive UX

| ID | Type | Title | Precondition | Steps | Expected Result | Layer | Automated? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-017** | Regression |  First-login auto-upload & multi-account sign-out privacy (BUG-001 and (BUG-002) | Note List Screen  | 1. Create a local, unsynced with email, note<br>2. Register or login into a registered email<br>3. Sync all note from local to corresponding account<br>4. Sign out, then use different account | Notes always shown for corresponding user | Android + API | Yes (`NoteSyncRepositoryTest`) |
| **TC-018** | Positive |  Mobile viewport (390x844) flow enhancement: Master-Detail navigation: List -> Editor -> Back | Note List Screen | 1. Use browser on phone or change the resolution into mobile resolution<br>2. Create a new or existing note<br>3. Use the icon back or using Back button to go back to the Note List Screen  | Show a mobile-dedicated page  note editor   | Web E2E | Planned (`T3.2`) |
