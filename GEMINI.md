# SHAVU — Workspace & Brand Rules

Always-on instructions for Gemini and Antigravity sessions working in this repository (`DR-71/shavu`).

## Brand Name & Identity

- **Platform Name:** Always refer to the platform as **SHAVU** (styled in all caps: `SHAVU`), never `Atlas`.
- **Monogram & Aesthetic:** Single-letter mark `S` (`#FAF8F5` warm limestone on `#1E3A2F` deep cypress green), matching a calm, Bauhaus-minimalist editorial design system.
- **Repository:** `DR-71/shavu` (note: an earlier prototyping checkout may still sit locally under the directory path `atlas`, while the product, repository, UI, documentation, and communications are exclusively **SHAVU**).
- **Live URL:** https://shavu-ashy-ten.vercel.app

## Core Positioning

- **Buyer-First & Inventory-Neutral:** SHAVU is a buyer-first, inventory-neutral Israel relocation and home platform for American and Anglo newcomers/buyers with an optional Licensed Buyer Desk — never a developer and never representing sellers against buyers.
- **Life-First Guidance:** Start with everyday lifestyle, community fit, and weekly rhythm before budgets or property listings.
- **Broadly Inclusive:** Never assume a user's level of religious observance, family structure, or timeline; represent secular, traditional, Modern Orthodox, and Haredi/Yeshivish communities transparently.
- **Ethical & Transparent Standards:**
  - Strict **₪0 legal referral fee** policy (Israel Bar Association Law Sec. 58 compliant).
  - Universal Transparency Audit on every property (partner feeds and off-platform BYO entries alike), highlighting recorded Tabu deed m² vs. advertised m² discrepancies and warning against binding *Zichron Devarim* agreements prior to legal review.
  - **Zero Commission Interference:** Preexisting brokerage relationships are honored 100%; outside agents can join via a free Scoped Guest Seat (redacted from private Bank/AML files) with ₪0 fee split demanded.
  - **Zero Unsolicited Outreach:** Deal Rooms start in Private Workspace mode, and specialists are only contacted when the user explicitly initiates outreach.

## Codebase Conventions (`index.html`)

- **Persistence:** Keep `STORAGE_KEY = "shavu_il_v6_account"`. Inside `loadSavedSession()`, preserve **only** the legacy `localStorage` fallback reads (`atlas_il_v6_account` and `atlas_il_v4_account`) so existing user sessions migrate seamlessly; do not introduce any new `Atlas` branding anywhere.
- **Identifiers & Selectors:** Maintain `window.__shavuLive`, `#btn-about-shavu`, `.comp-shavu-col`, `.msg-row.shavu`, `role: "shavu"`, `queueShavuReply`, `renderAboutShavuPage`, `shavu_*_consult.ics`, and `shavu_israel_pilot_trip.ics`.
- **Single-File Architecture:** This app is a self-contained static application in `index.html` deployed via `vercel.json` (`cleanUrls: true`). Preserve unrelated inline assets and embedded photography payloads when making edits.
