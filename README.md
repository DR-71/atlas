# SHAVU — Guided Israel Relocation & Home Platform

**SHAVU** is a buyer-first, inventory-neutral platform helping American and Anglo Jews discover where in Israel fits their life, plan a grounded Pilot Trip, run transparent property checks, and coordinate their own deal team inside a calm, private CRM Deal Room.

> **SHAVU is inventory-neutral — never a developer and never representing sellers against you.** Exploring neighborhoods, planning a Pilot Trip, auditing off-platform homes, and opening a private Deal Room are 100% free with zero obligation and zero spam.

**Live Platform:** [shavu-ashy-ten.vercel.app](https://shavu-ashy-ten.vercel.app)

---

## Core Principles

- **Life First, Listings Second:** Interactive neighborhood discovery starts with household needs, daily rhythm, commute/work setup, and community preferences — without assumptions about religious observance or budget.
- **Universal Transparency Audit:** Every home — partner feeds or client-entered off-platform properties — undergoes the same recorded Tabu deed m² vs. marketed m² audit, Ethics Reg. 7 source citation, and warning against binding *Zichron Devarim* agreements before legal review.
- **Optional Licensed Buyer Desk & Zero Commission Interference:** Choose SHAVU's optional Licensed Buyer Desk (separate written *Hazmana Bichtav*, ₪0 upfront) or bring your own trusted advisors via a **Free Scoped Guest Seat** with ₪0 fee split demanded and private Bank/AML folders redacted.
- **Bar Sec. 58 Legal Ethics:** Buyer's counsel and independent *Shamai* appraisers owe 100% fiduciary loyalty to the buyer, with ₪0 legal referral kickbacks.

## User Journey

1. **SHAVU Guide** — Life-first conversational guide matching users to Israeli neighborhoods based on everyday lifestyle and community rhythm.
2. **Step 1 · Neighborhoods** — Community profiles, transparent religious/secular demographic mix, clinics, schools, and interactive street maps.
3. **Step 2 · Rent vs. Buy** — Horizon math modeling *Mas Rechisha* brackets (Oleh, Citizen, Foreign Buyer), *Arnona* relief, Bank of Israel LTV rules, and multi-currency FX (`USD`, `CAD`, `GBP`, `AUD`, `ZAR`, `ILS`).
4. **Step 3 · Inspect Properties** — Partner sale/rental feeds plus mid-journey Bring-Your-Own (BYO) property entry, floorplans, walkthroughs, and Tabu permit audits.
5. **Step 4 · Your Team** — Assemble independent Anglo-friendly specialists, SHAVU's optional Licensed Buyer Desk, or invite preexisting advisors with zero unsolicited outreach.
6. **Step 5 · Deal Room & Pilot Trip Planner** — Private CRM workspace uniting shortlisted homes, milestone trackers, role-scoped document vaults, Pilot Trip itinerary & `.ics` exports, settle-in checklists, and specialist threads.

## Project Structure (`DR-71/shavu`)

- `index.html` — Self-contained single-file web application (HTML, architectural CSS design system, neighborhood/listing models, conversational guide, calculators, Pilot Trip Planner, and CRM Deal Room).
- `vercel.json` — Static hosting configuration (`cleanUrls: true`) for Vercel deployment.
- `GEMINI.md` — Always-on workspace rules ensuring **SHAVU** branding and codebase conventions are respected in Antigravity/Gemini sessions.

## Deployment & History

- Deployed as a static site on Vercel at [https://shavu-ashy-ten.vercel.app](https://shavu-ashy-ten.vercel.app) directly from `index.html` and `vercel.json`.
- *Note:* During early prototyping, the platform used the working name *Atlas*. `index.html` preserves a read-only `localStorage` fallback for `atlas_il_v6_account` / `atlas_il_v4_account` solely to migrate existing local browser sessions cleanly to `shavu_il_v6_account`.
