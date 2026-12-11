---
title: HealthBridge reTerminal Dashboard Architecture
tags:
  - healthbridge
  - cloudflare
  - reterminal
  - architecture
created: 2026-11-11
---
# HealthBridge reTerminal Dashboard

## Purpose

This note records the working path from Cronometer and Android Health Connect on the phone to the Seeed reTerminal E1002 display. It is the handoff map for future dashboard and HealthBridge app changes.

The dashboard is a static page hosted on Cloudflare Pages. It reads the latest JSON snapshot from the existing Cloudflare Worker. HealthBridge combines a one-time Cronometer Daily Nutrition CSV import with ongoing Health Connect reads. The Worker API, KV key, dashboard JSON field names, and approximately six-hour upload schedule remain the integration contract.

## Architecture

```mermaid
flowchart LR
    A[Android HealthBridge app<br/>Health Connect + imported Cronometer CSV] -->|POST /upload<br/>about every 6 hours and after import| B[Cloudflare Worker<br/>healthbridge-api]
    B -->|write key latest| C[(Workers KV<br/>HEALTH_DATA)]
    C -->|GET /latest<br/>JSON snapshot| D[Browser page<br/>index.html on Pages]
    D -->|Pages URL configured as Web Content| E[SenseCraft Seeedash / HMI]
    E -->|deploys display content| F[reTerminal E1002<br/>800 × 480 ePaper]
    D -. polls API every 5 minutes .-> B
```

### Components and addresses

| Component | Current name/address | Role |
|---|---|---|
| Android app | HealthBridge on the phone | Reads nutrition, weight, and body-fat records from Health Connect; stores imported Cronometer daily totals privately on the phone; merges nutrition by date and uploads the JSON snapshot after import and on its approximately six-hour schedule. |
| API Worker | `healthbridge-api` at `https://healthbridge-api.chakradharsai5.workers.dev` | Accepts uploads at `/upload`; serves the latest snapshot at `/latest`. |
| KV binding | `HEALTH_DATA` | Stores the JSON snapshot under key `latest`. |
| Dashboard | Cloudflare Pages project `healthbridge-dashboard` at `https://healthbridge-dashboard.pages.dev` | Serves `index.html`. It contains the dashboard layout and JavaScript that fetches `/latest` and redraws the page. |
| Display platform | SenseCraft Seeedash (formerly SenseCraft HMI) | Uses the Pages URL as the dashboard's Web Content source and deploys it to the paired display. |
| Display | Seeed reTerminal E1002 | 800 × 480 full-color ePaper panel. |

## Data flow

1. The Android app reads nutrition, weight, and body-fat records from Health Connect. The Worker reads recent nutrition for the rolling windows and the latest weight/body-fat measurements from Health Connect.
2. For older nutrition history, the user selects a Cronometer **Daily Nutrition** CSV in HealthBridge. The app extracts each populated date's calories, protein, carbohydrates, fat, and fibre and saves those totals in app-private storage on the phone.
3. Before upload, the Worker merges the imported daily totals with the Health Connect nutrition totals. If both sources have data for the same date, Health Connect takes precedence for that date to avoid double-counting.
4. The Worker calculates the existing seven-day and 30-day averages from the merged daily totals, while retaining the latest weight/body-fat values from Health Connect.
5. The app sends the unchanged JSON contract to `https://healthbridge-api.chakradharsai5.workers.dev/upload`. The existing Worker stores it in KV binding `HEALTH_DATA`, key `latest`.
6. The dashboard fetches `/latest` on page load and about every five minutes. SenseCraft Seeedash serves the Pages URL to the E1002.

The five-minute refresh is the web page's polling interval. It does not change how often the phone uploads new data. Importing a CSV queues an immediate one-time upload; the existing periodic upload continues approximately every six hours. The on-screen phone-sync time comes from `updatedAt`.

## Cronometer history import

### Expected CSV

Export **Daily Nutrition** from the Cronometer website. HealthBridge reads these columns (header names must match):

- `Date` (`YYYY-MM-DD`)
- `Energy (kcal)`
- `Protein (g)`
- `Carbs (g)`
- `Fat (g)`
- `Fiber (g)`

Blank daily rows are skipped. A partial row for today is not added to the snapshot because the dashboard averages represent completed days. Micronutrient columns may be present and are ignored. The app stores the selected CSV's populated daily totals in private app storage; it does not need access to Cronometer's private database or files.

### Import steps

1. Export the desired range as **Daily Nutrition** CSV from Cronometer's website. For recovery or a phone change, export the full history to preserve all desired dates.
2. Copy the CSV to the phone (for example, its Downloads folder).
3. Install/open HealthBridge, tap **Import Cronometer Daily Nutrition CSV**, and select the file.
4. Confirm the status reports the imported day count and says the dashboard sync was queued. Refresh the dashboard after the upload completes.
5. Keep Health Connect permissions enabled for ongoing nutrition and latest body measurements. The six-hour sync remains the source for future records.

Re-importing replaces HealthBridge's saved CSV history; it does not append to it. Use a full-range export when refreshing the backup. Health Connect wins for dates present in both sources. Weight and body-fat fields still come from Health Connect only.

At the first import documented here, the CSV contained 119 populated daily totals from 2026-07-30 through 2026-12-08. Empty days in the export are not counted as nutrition records. This is a point-in-time import summary; later exports can cover a different period.

## Fields used by the dashboard

### Averages

- `daysWithRecords7`, `calories7`, `protein7`, `carbs7`, `fat7`, `fibre7`
- `daysWithRecords30`, `calories30`, `protein30`, `carbs30`, `fat30`, `fibre30`

The averages are labeled as per recorded day in the UI.

### Latest measurements

- `latestWeightKg`, `weightTime`, `weightSource`
- `latestBodyFatPercent`, `bodyFatTime`, `bodyFatSource`

The page displays the latest weight and body-fat values and their measurement dates.

### Charts and sync

- `dailyNutrition`: date-indexed entries with `date`, `calories`, `protein`, `carbs`, `fat`, and `fibre`; includes imported historical CSV days plus available Health Connect days, with Health Connect preferred on overlaps.
- `nutritionRecordCount`: count of Health Connect nutrition records read for the current rolling window; imported CSV days are represented in `dailyNutrition` and do not increase this record count.
- `updatedAt`: phone-upload/snapshot time shown in the sync status
- `timezone`: used when formatting measurement and sync dates

## Repository and deployment files

This task's local output folder contains the single-page source and the deployment ZIP:

- `outputs/index.html` — page structure, styling, API URL, rendering and polling logic
- `outputs/healthbridge-dashboard.zip` — ZIP package for Cloudflare Pages Direct Upload; `index.html` is at the ZIP root
- `outputs/README.md` — concise deployment and SenseCraft setup notes

The Pages project uses Direct Upload (no Git connection). To publish an update:

1. Edit `outputs/index.html`.
2. Recreate `outputs/healthbridge-dashboard.zip` with `index.html` at the archive root.
3. In Cloudflare, open **Workers & Pages → healthbridge-dashboard → Create deployment**.
4. Upload the ZIP and choose **Deploy site**.
5. The public Pages URL remains `https://healthbridge-dashboard.pages.dev`.
6. Refresh the Pages URL and then refresh/update the E1002 through SenseCraft if its display has not yet picked up the new page.

For a visual-only change, redeploying the Pages static site is normally sufficient. Do not edit the Android app, Worker code, or KV data for styling, typography, spacing, or chart changes.

## Change map

| If the requested change is… | Change here |
|---|---|
| Font size, colors, card spacing, responsive layout, ePaper layout | CSS in `outputs/index.html` inside `<style>`. |
| Nutrition value labels/formatting or metric row layout | `setRow()` in `outputs/index.html` and the `.nutrition`, `.nut`, and `.period` CSS rules. |
| Calorie/protein bars, axis labels, date labels, chart colors | `chart()` in `outputs/index.html` and the `.chart`, `.bar`, `.gridline`, and `.chart-label` CSS rules. |
| Display of latest measurements or measurement dates | The measurement markup and `load()` in `outputs/index.html`; values come from the fields listed above. |
| Refresh interval or API endpoint | `API` constant and `setInterval(load, 300000)` in `outputs/index.html`. The interval is milliseconds (300000 = 5 minutes). |
| New or missing fields, upload cadence, calculations, or storage key | First inspect the Android uploader (including CSV/Health Connect merge) and the existing `healthbridge-api` Worker/KV contract. Coordinate changes across producers and consumers; the dashboard alone cannot create fields absent from `/latest`. |
| Where the page appears on the E1002 | SenseCraft Seeedash Web Content/page configuration and device deployment. This is separate from the Pages HTML deployment. |

## Operational notes

- Keep the dashboard URL in SenseCraft pointed at the **Pages URL**, not at the JSON API URL.
- Keep the data API URL in the HTML pointed at the Worker `/latest` endpoint.
- If the page shell loads but data does not, check that `/latest` is reachable and that the Worker allows browser requests from the Pages origin (CORS). The displayed error state is intentionally generic.
- If values appear old, compare the displayed phone-sync time (`updatedAt`) with the app's last upload; a five-minute page poll cannot produce newer data until the phone uploads again.
- If an import status says the upload was queued but the dashboard has not changed, check that Health Connect permissions remain granted and that the next Worker upload succeeded; queued is not the same as confirmed by the API.
- Cloudflare Pages serves the static dashboard. Health values are fetched from the Worker when the page runs; they are not hardcoded into `index.html`.
- Do not put Cloudflare credentials, API tokens, or a copied health snapshot in this Obsidian note.

## Current display design

The dashboard is tailored to a landscape 800 × 480 screen: seven-day and 30-day nutrition averages, latest measurements with dates, daily calorie and protein charts, sync state, and a five-minute browser refresh. The current visual direction uses high-contrast ePaper-friendly colors, larger key values, a single nutrition metric row, and visible vertical chart scales.
