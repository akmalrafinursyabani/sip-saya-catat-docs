# Sip Saya Catat — SDD Hub & Engineering Case Study

**Sip Saya Catat** is a **Local-First (Offline-First)** cross-platform note-taking application combining Evernote-style rich-text editing with Trello-style visual organization (planned for post-MVP sprints).

Built using **Spec-Driven Development (SDD)**, **Agile (1-week sprints)**, and **CI/CD** across independent repositories.

---

## Specification Documents (Single Source of Truth)

| Document | Purpose |
| :--- | :--- |
| **[spec-mvp.md](./spec-mvp.md)** | Product vision, MoSCoW scope, Soft Green WCAG 2.1 AA palette, EN/ID UX copy, User Stories (US-01 to US-15), and 2-Week Sprint Plan |
| **[api-contract.yaml](./api-contract.yaml)** | OpenAPI 3.0.3 REST contract (Port `1411`), Structured JSON Block schema (`h1–h3`, `body`, `bold`, `italic`, `underline`), JWT Auth, and Last-Write-Wins Sync |
| **[architecture.md](./architecture.md)** | Android Clean Architecture + Room/StateFlow, Node.js 3-layer Express + Prisma, React.js + Tailwind CSS, A11y & i18n guardrails, and GitHub Actions CI/CD blueprint |

---

## Repositories & Agile Board

- **Kanban Board (All 4 Repos):** [Sip Saya Catat GitHub Project](https://github.com/users/akmalrafinursyabani/projects/1)
- **Docs (SDD Hub):** [akmalrafinursyabani/sip-saya-catat-docs](https://github.com/akmalrafinursyabani/sip-saya-catat-docs)
- **Backend API (Node.js + Express + Prisma):** [akmalrafinursyabani/sip-saya-catat-api](https://github.com/akmalrafinursyabani/sip-saya-catat-api)
- **Web Dashboard (React.js + Vite + Tailwind CSS):** [akmalrafinursyabani/sip-saya-catat-web](https://github.com/akmalrafinursyabani/sip-saya-catat-web)
- **Android App (Kotlin + Jetpack Compose + Material 3):** [akmalrafinursyabani/sip-saya-catat-android](https://github.com/akmalrafinursyabani/sip-saya-catat-android) *(Primary Portfolio Showcase)*

---

## Core Design Highlights
- **Local-First Android:** Works offline in Guest Mode immediately via Room; optional Email + Password login (JWT) automatically uploads & merges local notes via Last-Write-Wins (`updatedAt`).
- **Structured JSON Blocks:** Single canonical block + inline span model shared cleanly across Compose (`AnnotatedString`), Express + Zod + Prisma, and React.
- **Accessible Soft Green Design System:** WCAG 2.1 AA contrast tokens (`#2D6A4F` / `#D8F3DC` / `#1B4332`), scalable typography, and `48dp`/`44px` touch targets.
- **Bilingual (EN / Bahasa Indonesia):** Native Android `strings.xml` / `values-in/strings.xml` and React i18n dictionaries with warm, Notion-like UX copy.
