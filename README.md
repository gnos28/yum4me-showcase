<p align="center">
  <img src="assets/logo.png" alt="yum4me logo" width="120">
</p>

<h1 align="center">yum4me</h1>

<p align="center">
  <b>A nutrition tracker for people who want precise data, with an AI coach that reads your own history.</b><br>
  Web, PWA and Android · 14 languages
</p>

<p align="center">
  <a href="https://yum4.me">Web app</a> ·
  <a href="https://play.google.com/store/apps/details?id=me.dev4.nutrition">Google Play</a>
</p>

> **This is a showcase repository.** yum4me is a real product in production, and its source code is **private**. This repo only contains the description below and a few screenshots. There is no source code to clone, and no open-source license is granted.

---

## Screenshots

*All screenshots use demo data.*

![yum4me desktop workspace: charts, daily meals and the Yumi assistant side by side](assets/desktop-workspace.jpg)

<table>
  <tr>
    <td><img src="assets/mobile-journal.jpg" alt="Daily journal, meal by meal, with glycemic load per meal"></td>
    <td><img src="assets/mobile-photo-analysis.jpg" alt="Meal analysis from a photo, barcode or QR code"></td>
    <td><img src="assets/mobile-yumi-chat.jpg" alt="Yumi advising a dish from a photo of a restaurant menu board"></td>
    <td><img src="assets/mobile-charts.jpg" alt="Charts over one month: calories, weight, glycemic load, FODMAPs"></td>
  </tr>
  <tr>
    <td align="center">Daily journal</td>
    <td align="center">Photo / barcode capture</td>
    <td align="center">Yumi, the AI coach</td>
    <td align="center">Trends</td>
  </tr>
</table>

## Key features

- **Fast meal logging.** Describe a meal with a photo, your voice, text or a barcode scan (Open Food Facts). AI fills in the entry, and the user reviews it before saving.
- **33 nutrition indicators.** Macros, fibre types, minerals, vitamins, fatty acids and more, with default targets based on ANSES / EFSA references that users can adjust. It also covers glycemic load, food families, NOVA score and FODMAP markers.
- **Yumi, an AI coach that uses tools.** Yumi queries the user's own meals, targets and digestive history through a set of server-side tools. It can propose actions (log a meal, adjust a target, start an elimination test) as one-click cards, and **nothing is saved without the user's confirmation**.
- **Digestive and mood tracking.** Bloating, stools and nausea are logged next to meals, with correlation analysis and 7-day elimination / reintroduction protocols.
- **Charts and reports.** Customisable charts from 7 days to all history, weight tracking, and PDF or CSV exports.
- **Health Connect on Android (optional).** Steps, activity, weight and more can be read in the app and set next to what was eaten.
- **One product, several surfaces.** Responsive web, installable PWA and a native Android app, in 14 languages, plus a multi-panel workspace on large screens.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W["Web app / PWA<br/>React + Vite"]
    A["Android app<br/>Capacitor + Health Connect plugin"]
  end

  W & A -->|"REST + Server-Sent Events"| API

  subgraph Backend["Backend (Node.js + Express, TypeScript)"]
    API["API routes"]
    UC["Use cases"]
    DOM["Pure domain logic<br/>nutrition, targets, routing, guardrails"]
    API --> UC --> DOM
    UC --> Coach["Yumi orchestration<br/>routing, tools, memory, budget"]
  end

  UC --> DB[("MariaDB")]
  Coach --> LLM["LLM providers<br/>Gemini + OpenAI-compatible"]
  UC --> OFF["Food catalogs<br/>CIQUAL, Open Food Facts"]
  UC --> Pay["Billing<br/>Stripe, RevenueCat / Google Play"]
```

## Tech stack

Checked against the project's `package.json` files and source tree.

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19, TypeScript 5.9 (strict), Vite 7, Sass Modules, Chart.js, dnd-kit, i18next, jsPDF, ZXing (barcode scanning) |
| **Web / PWA** | vite-plugin-pwa (Workbox), landing and legal pages pre-rendered at build time in 14 languages |
| **Android** | Capacitor 8 with a custom Health Connect plugin (Kotlin), speech recognition, local notifications, RevenueCat |
| **Backend** | Node.js 22, Express 4, TypeScript, Zod, JWT, `sharp` for image processing |
| **Database** | MariaDB (`mysql2`), schema created and migrated automatically at startup |
| **AI** | Google Gemini and OpenAI-compatible models, with function calling |
| **Payments** | Stripe (web), Google Play Billing through RevenueCat (Android) |
| **Tests** | Vitest and Testing Library, Playwright (front); Jest (back) |
| **Delivery** | Docker (multi-stage builds, Nginx for the front) |

## Interesting technical choices

### 1. Routing each AI request to the right model, at the right cost
- **Problem.** Most coach messages are simple ("thanks", "what is glycemic load?"), but some need the user's full history and heavier reasoning. Sending everything to the biggest model is slow and expensive.
- **Solution.** Yumi routes each message in two steps. Cheap deterministic rules catch greetings, small talk (in 14 languages) and known request types first. For free-form questions, a lightweight classifier scores the complexity. The result picks the model, the reasoning depth, how much context to send and whether tools are enabled. Stable prompt prefixes are kept cacheable.
- **Trade-off.** A routing mistake costs either answer quality or money. Thresholds are configurable at runtime, a timeout falls back to a safe default route, and a built-in evaluation bench lets changes be compared before and after.

### 2. An AI budget that is invisible to the user
- **Problem.** AI calls cost real money per user, but showing prices or credit counters makes the product feel like a meter.
- **Solution.** Every AI call is checked on the server against a per-plan budget, using the actual cost logged per call. Near the limit the coach degrades gracefully (cheaper model, less context) before blocking. The Free plan shows only a percentage remaining.
- **Trade-off.** Users cannot see exactly why an answer got lighter. The product accepts that in return for a simpler experience, and gives admins cost-per-flow and margin dashboards.

### 3. A coach that proposes, and never writes on its own
- **Problem.** An LLM that edits health data directly is risky, because one hallucinated food or target changes the user's records.
- **Solution.** Yumi can only call read tools on the user's data and "propose" tools that return validated action cards (log a meal, adjust targets, start an elimination test). Each card is checked against the real food database and bounds, then waits for a click. A deterministic filter also removes suggestions that conflict with the user's stored restrictions.
- **Trade-off.** One extra tap per action, and some model outputs are dropped by validation. That is deliberate.

### 4. Real-time sync and resilience on bad networks
- **Problem.** The same account is used on a phone and on a desktop. Meal analysis by AI can take seconds, and mobile connections drop.
- **Solution.** The server streams change events over Server-Sent Events, with cursors to detect missed events, heartbeats, and automatic reconnection with backoff. AI analysis of a meal runs through a persisted queue in the client and an asynchronous worker on the server, with retries when the network returns.
- **Trade-off.** SSE is one-way and the event hub is in memory, so it fits a single backend instance. It was chosen over WebSockets for its simplicity, and it can be reworked if the service needs to scale out.

## Project status

- **Live.** The web app is online at [yum4.me](https://yum4.me), and the Android app is published on [Google Play](https://play.google.com/store/apps/details?id=me.dev4.nutrition).
- **Actively developed.** New versions ship regularly, and a free tier and paid plans exist.
- **Solo project.** Designed, built, deployed and supported by one developer, from the first mockup to production.

## Built by

Built by **Julien Vigneron**, French freelance developer. → [dev4.me](https://dev4.me)

---

© Julien Vigneron. All rights reserved. The source code of yum4me is private.
