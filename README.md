<div align="center">

# 🌡️ HeatShift

**Find the coolest feasible window for your outdoor task — before the heat does.**

[![Live demo](https://img.shields.io/badge/live_demo-open_HeatShift-0f766e?style=for-the-badge)](https://main.d1a9mw8kyiiu4m.amplifyapp.com/)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=0b1b2b)
![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-zero_dependencies-FF9900?logo=awslambda&logoColor=white)
![AWS Amplify](https://img.shields.io/badge/AWS_Amplify-hosting-FF9900?logo=awsamplify&logoColor=white)
![Backend tests](https://img.shields.io/badge/backend_tests-20-0f766e)
![Frontend tests](https://img.shields.io/badge/frontend_tests-38-0f766e)
![Track](https://img.shields.io/badge/Environmental_Hacks-Heat_%26_Water-b45309)
![Data](https://img.shields.io/badge/weather_data-Open--Meteo_CC_BY_4.0-5a6b7c)

<img src="docs/screenshots/homepage.png" alt="HeatShift homepage: hero, live weather overview, location picker, task planner, and recommendation workspace" width="100%" />

<sub><strong>Homepage (<code>/</code>)</strong> — hero, live weather overview, location picker, task planner, and the recommendation workspace. Captured locally at 1600×1000; file: <code>docs/screenshots/homepage.png</code>.</sub>

</div>

> [!NOTE]
> **Screenshots.** The product images in this README are locally captured screenshots stored in `docs/screenshots/` (1600×1000 desktop viewport at 2× density, unless noted). More screens are in [Website UI & screenshots](#screenshots).

**HeatShift** answers one narrow question really well: *given the hours I actually have, when is the least hot time to do this outdoor task?* Pick a place, a task length, and an available window; HeatShift compares every feasible start hour by hourly **apparent (“feels-like”) temperature**, then shows the coolest contiguous block next to the one you planned.

Built for delivery riders, construction and municipal crews, students, sports teams, gardeners, and event volunteers — anyone whose schedule has some flexibility but whose heat exposure is real.

**Design choices:** no auth wall or demo login — the planner is the landing page; English-only copy with locale-aware dates; deterministic ranking with the full hourly window returned for inspection; share links generated only on demand; unit and theme preferences stored locally; a responsive single-column layout on phones.

<a id="overview"></a>
## 🧭 At a glance

| | |
|---|---|
| **Live app** | [main.d1a9mw8kyiiu4m.amplifyapp.com](https://main.d1a9mw8kyiiu4m.amplifyapp.com/) |
| **Event** | Environmental Hacks 2026 — Bharat Builds Tour by WeMakeDevs, with AWS · **Heat & Water** track |
| **Core question** | *“Given my available hours today, when is the least hot time to do this?”* |
| **Engine** | Deterministic ranking by average hourly feels-like temperature — no AI/LLM |
| **Stack** | React 19 + Vite 8 · API Gateway + zero-dependency Node Lambda · Amplify Hosting |
| **Data** | Open-Meteo forecast + OpenStreetMap Nominatim place names · **no database** |
| **Storage** | Two `localStorage` keys only: `heatshift.tempUnit`, `heatshift.theme` |
| **Privacy** | No accounts, cookies, or analytics; the API is stateless |

**Jump to:** [Product](#product) · [UI](#screenshots) · [Architecture](#architecture) · [Setup](#setup) · [Testing](#testing) · [Deployment](#deployment) · [Repo notes](#notes)

---

<a id="brand"></a>
## 🎨 Brand & visual identity

The interface is a calm forecast dashboard: white cards on a cool grey canvas, one teal accent for recommendations and focus, amber for heat and warnings, and blue for cool cues. Colors are CSS custom properties in `frontend/src/index.css`; dark values apply under `[data-theme='dark']`.

| Token | Role | Light | Dark |
|---|---|---|---|
| `--bg` | Page background | `#f4f6f8` | `#0d141c` |
| `--card` | Cards and surfaces | `#ffffff` | `#1a2530` |
| `--ink` | Body text | `#26313e` | `#c9d4de` |
| `--ink-strong` | Headings and emphasis | `#0e1c2c` | `#eef4f9` |
| `--muted` | Secondary text | `#5a6b7c` | `#92a3b3` |
| `--accent` | Teal accent, selection, focus | 🟩 `#0f766e` | 🟩 `#34c0b4` |
| `--heat` | Heat, warnings, “hot” cues | 🟧 `#b45309` | 🟧 `#e08a2e` |
| `--cool` | Daily low, cool cues | 🟦 `#1d4ed8` | 🟦 `#8ab4ff` |
| `--line` | Borders and dividers | `#e4e9ee` | `#2a3947` |

| Identity element | Implementation |
|---|---|
| **Typography** | `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`; no webfonts; 1.5 body line-height; tight display headings |
| **Shape language** | 16px cards, 12px controls, 999px pill chips; 1px borders; subtle shadows |
| **Logo / favicon** | A teal sun with rays above two horizontal heat lines — `frontend/public/favicon.svg`; the wordmark sets “Heat” in ink and “Shift” in teal |
| **Theme** | Light by default, system-aware dark mode with a topbar toggle; `theme-color` is `#0f766e` light / `#0d141c` dark |
| **Chart language** | Solid teal feels-like line, dashed ink air-temperature line, amber dashed planned band, teal selected band |
| **Surface feel** | Rounded, quiet, weather-report calm — no background gradients or decorative illustration |

---

<a id="product"></a>
## 🌤️ Product overview

> Heat warnings tell you *it is hot*. HeatShift tells you *when it is least hot inside the hours you actually have*.

The planner is built around a single screen and a single decision. There is no sign-up, no onboarding wizard, no saved dashboard, and no server-side profile. You describe the constraint; the app ranks the options.

### The core workflow

1. **Pick a place** — preset cities (Delhi, Mumbai, Bengaluru), Open-Meteo city search, or **Use my location** (browser geolocation, then OpenStreetMap Nominatim for a place name; it falls back to coordinates if the lookup fails).
2. **Pick a task** — Walking, Cycling, Outdoor exercise, Delivery work, Gardening, or Custom. Presets suggest a typical duration; you can edit it from **1 to 6 hours**.
3. **Define the window** — Today or Tomorrow, a From/Until range (00:00–24:00), and your **usual start time** inside it.
4. **Optionally prioritize rain** — rank by lowest maximum rain probability first, then by feels-like temperature. It only changes the ranking when the forecast has meaningful variation.
5. **Run “Find a cooler time”** — the API returns the planned block, the coolest block, the delta, and a trimmed hourly forecast.
6. **Inspect and take it** — select any of the top-ranked windows, explore the hourly SVG chart, switch °C/°F, copy the plan as text, or copy a share link that reloads the same plan.

### What the app includes

| Capability | Detail |
|---|---|
| **Location input** | 3 presets, Open-Meteo geocoding search (5 results), and device geolocation with reverse-geocoded labels |
| **Activity presets** | Walking 1 h, Cycling 1 h, Outdoor exercise 2 h, Delivery work 4 h, Gardening 2 h, Custom (no suggested length) |
| **Window planner** | Today/Tomorrow, start/end hours, task duration, usual planned start; invalid combinations block submission |
| **Recommendation** | Coolest contiguous block by average apparent temperature, compared with the planned block |
| **Top windows** | The frontend re-ranks the returned hours and shows the best 3 feasible windows |
| **Hot-window warning** | If even the best window averages ≥ 35 °C feels-like, the app warns that every feasible window is hot |
| **Rain-aware mode** | Optional; uses the maximum precipitation probability across each window and only activates when rain values vary meaningfully |
| **Hourly chart** | Custom SVG with feels-like and air-temperature lines, planned/selected bands, hover tooltip, keyboard inspection, and a pinned detail panel |
| **Weather overview** | Current modeled conditions plus daily high/low, fetched separately from Open-Meteo |
| **Units & theme** | °C/°F conversion everywhere, persisted; light/dark theme, persisted, with a system-aware default |
| **Sharing** | “Copy plan” produces a text summary; “Copy link” encodes the plan and reloads it with validation and fallback notices |
| **Resilience** | Labelled sample data when the API is unreachable; geocode timeout; storage and clipboard fallbacks |
| **Attribution** | Open-Meteo and OpenStreetMap credit in the footer; `source` and `generatedAt` in every successful API response |

### How the recommendation engine works

The engine is deterministic. It does not use an LLM, an ML model, or a black-box score.

| # | Stage | Code | What happens |
|---|---|---|---|
| 1 | **Build the local window** | `frontend/src/plannerTime.js` | Converts the selected day and hours into naive local ISO hours (`YYYY-MM-DDTHH:00`); `24:00` becomes next-day `00:00` |
| 2 | **Call the API** | `frontend/src/api.js` | Sends `lat`, `lon`, `duration`, `start`, `end`, `chosen`, and optional `name` to `GET /recommend` |
| 3 | **Validate** | `backend/handler.js`, `backend/lib/recommend.js` | Checks coordinates, duration, time format, window ordering, chosen slot, and forecast coverage |
| 4 | **Fetch the forecast** | `backend/lib/openmeteo.js` | Requests temperature, humidity, apparent temperature, precipitation probability, weather code, and wind; `timezone=auto`; `forecast_days=2` |
| 5 | **Score the blocks** | `backend/lib/recommend.js` | Builds every contiguous block of the task duration, averages each block’s apparent temperature, picks the lowest, and compares it with the planned block |
| 6 | **Re-rank for display** | `frontend/src/rankWindows.js` | Rebuilds candidates from the trimmed forecast to show the top 3; applies the optional rain-first ordering |
| 7 | **Render and share** | `frontend/src/components/ResultCard.jsx`, `frontend/src/components/HourChart.jsx`, `frontend/src/share.js` | Shows the delta, blocks, ranked options, chart bands, text plan, and share URL |

Blocks use exclusive end times: **10:00–12:00** means the 10:00 and 11:00 forecast hours. Ties go to the earlier start. `chosen` is optional — without it, the first feasible slot becomes the planned block. `deltaC` is the planned average minus the suggested average, rounded to one decimal; block averages are rounded in the response too.

> [!NOTE]
> **Recorded example — Delhi, 9 Oct 2026** (`fixtures/` + `frontend/src/sampleData.js`)
>
> - Available window: **10:00–17:00** · task: **2 hours** · usual start: **13:00**
> - Planned block: **13:00–15:00** → **35.2 °C** average feels-like
> - Suggested block: **10:00–12:00** → **31.4 °C** average feels-like
> - Difference: **3.8 °C cooler**
>
> These values are covered by the backend and frontend test suites.

### Validation rules

| Check | Rule | On failure |
|---|---|---|
| Latitude / longitude | `lat` ∈ [-90, 90], `lon` ∈ [-180, 180], finite numbers | `400` |
| Duration | Integer from **1 to 6** | `400` |
| Hour format | Strict `YYYY-MM-DDTHH:00` string | `400` |
| Window order | `end` must be after `start` | `400` |
| Task fits | Available window must be at least `duration` hours long | `400` |
| Planned start | Optional `chosen` must fit entirely inside the window | `400` |
| Forecast coverage | Every requested hour must exist in the upstream hourly series | `400` |
| Upstream failure | Open-Meteo network error, non-OK response, or invalid JSON | `502` |
| Unexpected failure | Anything else | `500` + server-side log |

The handler also accepts HTTP API v2 events via `rawQueryString`, returns JSON with `content-type: application/json; charset=utf-8`, and truncates optional place names to 80 characters.

### Edge cases handled

| Situation | Behavior |
|---|---|
| **Midnight end time** | `isoHour(date, 24)` rolls to the next day’s `00:00` without relying on lenient date parsing |
| **Minimum / maximum task** | 1 h picks the single coolest hour; 6 h can leave exactly one candidate in a 7-hour window |
| **Temperatures tied** | The earliest block wins; the same tie-break exists on both server and client |
| **Cross-midnight API window** | The backend handles naive local hours across midnight (the UI itself caps ends at 24:00) |
| **Missing feels-like values** | The client skips windows with incomplete apparent-temperature data instead of scoring them as zero |
| **Missing rain data** | Rain-first mode stays off unless at least two windows have distinct rounded rain values; missing-rain windows rank last when it is on |
| **Malformed share link** | Each invalid field falls back to a safe default and produces a human-readable notice instead of a crash |
| **API unreachable** | The error panel offers **Show labelled sample data**; sample results cannot be copied or shared |
| **Geolocation denied / timed out** | A specific message tells the user to pick a city instead |
| **Reverse geocode failure** | The selected location keeps a coordinate-based fallback label |
| **Storage blocked** | Theme and unit fall back to defaults without throwing |
| **Clipboard blocked** | A hidden textarea + `execCommand('copy')` fallback is attempted before reporting failure |
| **New planner run** | The previous request is aborted so a stale result cannot replace the newer one |

### Privacy, auditability & safety

**Privacy by subtraction.** There are no accounts, cookies, trackers, or analytics. The browser stores exactly two preferences: temperature unit and theme. There is no database and the API is stateless. Device coordinates are read only after **Use my location**; they are sent to the HeatShift API, Open-Meteo, and Nominatim to build the forecast and a place name. Nothing is stored server-side. Share URLs are generated only when **Copy link** is pressed, and the app strips the share query from the address bar after loading a valid shared plan.

**Security headers** are applied by Amplify from `frontend/public/customHttp.yml` and were present on the deployed response:

| Control | Value |
|---|---|
| Content-Security-Policy | Scripts self-only; `connect-src` allowlists the API, Open-Meteo forecast/geocoding, and Nominatim; `object-src 'none'`; `frame-ancestors 'none'` |
| Strict-Transport-Security | `max-age=31536000; includeSubDomains` |
| X-Frame-Options | `DENY` |
| X-Content-Type-Options | `nosniff` |
| Referrer-Policy | `strict-origin-when-cross-origin` |
| Permissions-Policy | `geolocation=(self)` |
| API access | CORS restricted to the deployed site origin and localhost; stage throttling 10 req/s with burst 20 |
| Lambda posture | Basic-execution role, no environment variables, 7-day log retention (documented live configuration) |
| Dependencies | Zero backend runtime dependencies |

CORS, throttling, IAM, and log-retention details are recorded in the in-app audit panel as live configuration at the **10 Oct 2026** review; the deployed response headers were verified directly.

The footer exposes three in-app audit panels — **OWASP Top 10**, **DPDP Act 2023**, and **WCAG 2.2 AA** — with the checks performed on **10 Oct 2026**, identified gaps, and recommended fixes (`frontend/src/compliance.js`). These are audit snapshots, not certifications. Documented gaps include no web application firewall (WAF) in front of the API and no assistive-technology session for WCAG.

**Auditability by default:** every successful response carries `source` and `generatedAt`; the footer names the data sources; unexpected server errors are logged; the backend has a live smoke script; and the repo contains unit tests plus an axe-core accessibility scan.

### Known limitations

> [!WARNING]
> - **“Today” is not clipped to the current hour.** A full-day window can rank an hour that has already passed. The planner respects the window you enter.
> - **“Today/Tomorrow” uses the visitor’s clock**, while forecast hours are in the location’s timezone. Cross-timezone use can land on a different date; keep device and location timezones aligned for best results.
> - **DST is not modeled.** Hours are naive local wall-clock values; spring-forward/fall-back days in searched cities can contain missing or repeated hours.
> - **No server-side forecast cache.** Every planner run performs a live Open-Meteo request.
> - **Nominatim calls are user-triggered and cached**, but there is no queue-based rate limiter.
> - **Forecast data is modeled, not measured at the work site.** HeatShift is a planning aid, not medical advice, a heat-safety certification, or a sensor.

---

<a id="screenshots"></a>
## 🖼️ Website UI & screenshots

The header image is the homepage/dashboard. The remaining key states are below; all images live in `docs/screenshots/` and the paths are relative to this README.

| Slot | File | What it shows |
|---|---|---|
| Homepage / dashboard | `docs/screenshots/homepage.png` | The page at `/` with the hero, weather overview, location picker, planner, and empty result state |
| Recommendation result | `docs/screenshots/result.png` | A completed plan: headline, delta, planned vs selected blocks, top-3 windows |
| Hourly inspection | `docs/screenshots/chart-detail.png` | The chart with a pinned hour detail, feels-like/air lines, and planned/selected bands |
| Location & weather | `docs/screenshots/location-weather.png` | Side-by-side composition of the location card and the current conditions + daily high/low card |
| Dark mode + audit | `docs/screenshots/dark-compliance.png` | Dark theme with one compliance panel open in the footer |

### Recommendation result

![HeatShift recommendation result with planned and selected blocks, delta, and top-ranked windows](docs/screenshots/result.png)

<sub><strong>Result card</strong> — the planned window, the selected window, the °C/°F delta, the top-ranked feasible windows, and the start of the hourly chart.</sub>

### Hourly inspection

![HeatShift hourly chart with a pinned hour detail, feels-like and air-temperature lines, and window bands](docs/screenshots/chart-detail.png)

<sub><strong>Hourly forecast</strong> — the planned and selected bands, toggleable air-temperature line, hover tooltip, and pinned detail panel.</sub>

### Location & weather overview

![HeatShift location picker, city search, and current weather overview card](docs/screenshots/location-weather.png)

<sub><strong>Location and overview</strong> — a side-by-side capture of the location card (presets, search, device location) and the current modeled conditions with daily high/low.</sub>

### Dark mode + audit panel

![HeatShift dark theme with an open compliance panel in the footer](docs/screenshots/dark-compliance.png)

<sub><strong>Dark mode and auditability</strong> — dark theme and an open OWASP Top 10 panel from the footer audit set.</sub>

> [!TIP]
> Desktop captures use a **1600×1000 viewport at 2× pixel density**; the chart and audit shots are detail crops, and the location image is a side-by-side composition of the two cards. To refresh, use light mode for everything except the dark shot and overwrite the matching file. Keep descriptive alt text if you rehost an image.

---

<a id="architecture"></a>
## 🏗️ Architecture & tech stack

```
Browser — React 19 SPA
│
├─ GET /recommend?lat=…&lon=…&duration=…&start=…&end=…&chosen=…
│     │
│     ▼
│  Amazon API Gateway (HTTP API)
│     │  CORS · stage throttling
│     ▼
│  AWS Lambda — heatshift-recommend (Node ≥ 20, ESM, zero deps)
│     ├─ lib/openmeteo.js  → Open-Meteo Forecast API (timezone=auto, 2 days)
│     └─ lib/recommend.js  → validate · trim hours · score blocks · delta
│     │
│     ▼
│  JSON: forecast[] + originalBlock + suggestedBlock + deltaC + source + generatedAt
│
├─ current + daily forecast ──► Open-Meteo Forecast API (overview card)
└─ reverse geocode ────────────► OpenStreetMap Nominatim (user-triggered)
```

There is **no database**, no server-side session, and no background job. The only persistence is two browser preferences. The frontend has **no client-side router**; it mounts at `/` and uses query parameters only for share links, then removes a valid share query after boot.

### Routes and data surfaces

| Surface | Route / URL | Notes |
|---|---|---|
| Frontend | `/` | Single-page app; state lives in React, not the URL |
| Recommendation API | `GET /recommend` | API Gateway → Lambda; full contract below |
| Open-Meteo forecast | `https://api.open-meteo.com/v1/forecast` | Called by the Lambda and directly by the browser for the overview |
| Open-Meteo geocoding | `https://geocoding-api.open-meteo.com/v1/search` | Browser-side city search, 5 results |
| Nominatim | `https://nominatim.openstreetmap.org/reverse` | Browser-side reverse geocoding, cached and user-triggered |
| Static hosting | Amplify Hosting | `frontend/public/customHttp.yml` supplies CSP and security headers |

<a id="api"></a>
### API contract

`GET /recommend?lat={number}&lon={number}&duration={1..6}&start={ISO hour}&end={ISO hour}&chosen={ISO hour, optional}&name={string, optional}`

| Parameter | Required | Rule |
|---|---|---|
| `lat` | yes | Finite number, -90 to 90 |
| `lon` | yes | Finite number, -180 to 180 |
| `duration` | yes | Integer 1–6 |
| `start` | yes | Naive local ISO hour `YYYY-MM-DDTHH:00` |
| `end` | yes | Naive local ISO hour, after `start` |
| `chosen` | no | Planned start; must fit inside the window with the task duration |
| `name` | no | Display label, truncated to 80 characters |

**Response shape (abridged):**

```json
{
  "location": { "name": "Delhi", "lat": 28.6139, "lon": 77.209 },
  "timezone": "Asia/Kolkata",
  "forecast": [
    {
      "time": "2026-10-09T10:00",
      "temp": 27.0,
      "apparentTemp": 29.9,
      "humidity": 69,
      "precipProb": 22,
      "windSpeed": 8.7,
      "weatherCode": 0
    }
  ],
  "originalBlock": { "start": "2026-10-09T13:00", "end": "2026-10-09T15:00", "avgApparent": 35.2 },
  "suggestedBlock": { "start": "2026-10-09T10:00", "end": "2026-10-09T12:00", "avgApparent": 31.4 },
  "deltaC": 3.8,
  "source": "Open-Meteo.com (CC BY 4.0)",
  "generatedAt": "2026-10-09T07:35:00.000Z"
}
```

**Error shape:** `{ "error": true, "reason": "…" }` with HTTP `400` (invalid input), `502` (Open-Meteo failure), or `500` (unexpected).

**Try it live:**

```bash
TODAY=$(TZ=Asia/Kolkata date +%F)
curl "https://q3k29evt1i.execute-api.ap-south-1.amazonaws.com/recommend?lat=28.6139&lon=77.209&duration=2&start=${TODAY}T10:00&end=${TODAY}T17:00&chosen=${TODAY}T13:00&name=Delhi"
```

Use a date within Open-Meteo’s two-day window for the location’s timezone. The frontend’s deployed API fallback is the same host; `VITE_API_BASE_URL` can override it at build time.

### Tech stack

| Layer | Technology | Evidence / notes |
|---|---|---|
| **UI** | React 19.2 (`react`, `react-dom`) with JSX in plain JavaScript | `frontend/package.json` |
| **Build / dev** | Vite 8.3 + `@vitejs/plugin-react` 6.1 | `frontend/vite.config.js` |
| **Styling** | Hand-written CSS with custom properties; no CSS framework | `frontend/src/index.css`, `frontend/src/App.css` |
| **Charts** | Custom SVG geometry and React state; no charting library | `frontend/src/components/HourChart.jsx`, `frontend/src/chartGeometry.js` |
| **State** | React hooks + two contexts (unit, theme); no state library | `frontend/src/units.js`, `frontend/src/theme.js` |
| **API** | Amazon API Gateway HTTP API | `GET /recommend` |
| **Compute** | AWS Lambda, Node ≥ 20, ESM, zero runtime dependencies | `backend/handler.js`, `backend/package.json` |
| **Weather** | Open-Meteo forecast API (keyless, CC BY 4.0) | `backend/lib/openmeteo.js`, `frontend/src/overview.js` |
| **Place names** | OpenStreetMap Nominatim + Open-Meteo geocoding (keyless) | `frontend/src/reverseGeocode.js`, `frontend/src/components/LocationPicker.jsx` |
| **Hosting / headers** | AWS Amplify Hosting + `customHttp.yml` | `frontend/public/customHttp.yml` |
| **Tests** | Node `node:test`; axe-core 4.14 + jsdom for SSR accessibility scans | `backend/test`, `frontend/test`, `frontend/scripts/a11y-scan.mjs` |
| **Lint** | oxlint with React hooks and export rules | `frontend/.oxlintrc.json` |
| **Types** | Plain JavaScript/JSX; `@types/react` and `@types/react-dom` aid editor hints, but there is no TypeScript config or typecheck script | `frontend/package.json` |
| **CI / IaC** | None in the repository; deployment is manual | — |
| **Data store** | None; stateless Lambda + browser `localStorage` | — |

### Repository layout

```text
heatshift/
├── backend/
│   ├── handler.js                 # Lambda entry: parse, validate, fetch, respond
│   ├── lib/openmeteo.js           # Open-Meteo URL, fetch, normalize, errors
│   ├── lib/recommend.js           # window parsing, candidate scoring, validation
│   ├── scripts/smoke.js           # live Open-Meteo probe through the handler
│   ├── test/                      # handler + recommendation tests
│   └── package.json               # ESM, zero dependencies, Node >= 20
├── frontend/
│   ├── index.html                 # Vite HTML entry + metadata
│   ├── vite.config.js             # React plugin
│   ├── .oxlintrc.json             # React hooks/export lint rules
│   ├── public/
│   │   ├── customHttp.yml         # CSP, HSTS, frame/nosniff/referrer/permissions
│   │   ├── favicon.svg            # teal sun + heat-line brand mark
│   │   └── theme-init.js          # pre-hydration theme, no flash
│   ├── scripts/a11y-scan.mjs      # axe-core over 6 server-rendered states
│   ├── src/
│   │   ├── App.jsx                # page composition and orchestration
│   │   ├── components/            # picker, form, result, chart, overview, badges
│   │   ├── api.js                 # API client and error mapping
│   │   ├── plannerTime.js         # naive local ISO hour helpers
│   │   ├── rankWindows.js         # client top-3 and rain-first ranking
│   │   ├── share.js               # plan text, share query, validation notices
│   │   ├── units.js / theme.js    # persisted preferences and contexts
│   │   ├── overview.js            # direct Open-Meteo current/daily client
│   │   ├── reverseGeocode.js      # Nominatim client + cache + labels
│   │   ├── sampleData.js          # labelled fallback forecast
│   │   ├── activities.js / presets.js / weatherCodes.js
│   │   ├── chartGeometry.js
│   │   ├── App.css / index.css
│   │   └── main.jsx
│   ├── test/                      # ranking, share, planner time, theme
│   └── package.json
├── docs/
│   └── screenshots/               # README captures: homepage, result, chart, location, dark
├── fixtures/                      # recorded Open-Meteo responses
│   ├── openmeteo-forecast-delhi-2026-10-09.json
│   └── openmeteo-geocoding-delhi-2026-10-09.json
└── README.md
```

---

<a id="setup"></a>
## 🚀 Getting started

### Prerequisites

- **Node 20+** (the backend declares `engines.node >= 20`; use the same for the frontend)
- npm
- Network access for live forecasts and place names — **no API keys are required**

```bash
git clone https://github.com/anirudhsgh7/heatshift.git
cd heatshift
```

### Backend (zero dependencies)

```bash
cd backend
npm test          # 20 tests: handler contract, validation, ranking, edge cases
npm run smoke     # live Open-Meteo request through the Lambda handler
```

There is no backend dev server and no `npm install` step — the runtime has zero dependencies. The smoke script builds a date in `Asia/Kolkata`, plans a 2-hour Delhi task, prints the full JSON response, and exits non-zero on failure.

### Frontend

```bash
cd frontend
npm install
npm run dev       # http://localhost:5173
```

| Script | What it does |
|---|---|
| `npm run dev` | Vite dev server with HMR |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | oxlint with React hooks and export rules |
| `npm run test` | Node test runner: ranking, share round-trip, planner time, theme |
| `npm run a11y` | axe-core scan over 6 server-rendered states (color contrast excluded — jsdom cannot compute layout) |

> [!NOTE]
> There is **no typecheck script** — the project is plain JavaScript, not TypeScript. There is also no component test runner beyond the SSR accessibility scan.

### Configuration

The only frontend environment variable is optional and build-time:

```bash
# frontend/.env.local
VITE_API_BASE_URL=https://your-api-id.execute-api.region.amazonaws.com
```

If unset, the build falls back to `https://q3k29evt1i.execute-api.ap-south-1.amazonaws.com` (`frontend/src/api.js`). This value is **not a secret**. If you point the app at a different API host, also add that host to `connect-src` in `frontend/public/customHttp.yml` and redeploy.

The backend has **no environment variables** and no secrets. Local `.env` files are ignored by the repository.

### Sample data and end-to-end checks

- When the API is unreachable, the error panel offers **Show labelled sample data**. The sample is a recorded Delhi forecast in `frontend/src/sampleData.js`; sharing is disabled for it.
- Backend tests read the recorded forecast fixture in `fixtures/openmeteo-forecast-delhi-2026-10-09.json`; the smoke script uses live data.
- A quick API verification is the `curl` command in [API contract](#api). A quick UI verification:

| # | Action | Expected |
|---|---|---|
| 1 | Open `/` | Planner, weather overview, location chips, and empty result state render |
| 2 | Choose Delhi → Today → 10:00–17:00 → 2 h → usual 13:00 | Form is valid and the submit button is enabled |
| 3 | Submit **Find a cooler time** | Result card shows planned and suggested blocks, delta, top-3 options, and chart |
| 4 | Select another ranked window | Headline, delta, selected block, and chart band update |
| 5 | Toggle °C/°F and light/dark | All temperatures convert; both preferences survive reload |
| 6 | **Copy link**, open it in a new tab | Same plan loads, validation notices appear if needed, address bar is cleaned |
| 7 | Search a city; use device location | Selection and weather overview update; geolocation asks permission first |
| 8 | Block the API or go offline, then submit | Error appears with the labelled sample-data option |

---

<a id="testing"></a>
## 🧪 Testing & verification

| Command | Location | Coverage |
|---|---|---|
| `npm test` | `backend/` | **20 tests**: response contract, required/malformed params, coordinate ranges, window and chosen-slot validation, upstream HTTP/network/invalid-JSON failures, raw-query events, optional name, ranking, ties, 1 h/6 h, midnight, addHours |
| `npm run smoke` | `backend/` | Live Open-Meteo fetch through the real handler; prints status and JSON |
| `npm run test` | `frontend/` | **38 tests**: ranking and rain mode, share round-trip and fallbacks, planner-time mapping, theme persistence/fallbacks |
| `npm run lint` | `frontend/` | oxlint React hooks and export rules |
| `npm run a11y` | `frontend/` | axe-core over 6 SSR states: app light, app dark, result card, compliance panel, task form, weather overview |
| `npm run build` | `frontend/` | Production bundle; copies `customHttp.yml` into `dist/` |
| `npm run preview` | `frontend/` | Serves the production build for a final smoke check |

**Accessibility caveats:** the automated scan excludes `color-contrast` because jsdom cannot compute layout styles, and no assistive-technology session is included. Both gaps are also disclosed in the in-app WCAG panel. Run a browser-based axe/Lighthouse pass and a screen-reader pass before claiming full WCAG 2.2 AA conformance.

**No CI is configured.** Tests are local commands; run them before deploying.

---

<a id="deployment"></a>
## 📦 Deployment

This is the manual hackathon deployment path documented by the project:

1. **Build the frontend**
   ```bash
   cd frontend
   npm run build
   ```
2. **Upload the site** — zip the **contents** of `dist/` (not the folder), including the generated `dist/customHttp.yml`, then use Amplify `CreateDeployment` / `StartDeployment`.
3. **Package the backend** — zip `backend/` and keep `backend/package.json` at the zip root so the Lambda runs as ESM. Upload to an S3 staging bucket and call `Lambda UpdateFunctionCode`.
4. **Wire the API** — API Gateway HTTP API, `GET /recommend`, CORS restricted to the site origin (and localhost for development), stage throttling in place.
5. **Rebuild after API changes** — the frontend API base is embedded at build time; if the API host changes, update `VITE_API_BASE_URL` and the CSP allowlist, then redeploy both.

**Live endpoints**

- App: [https://main.d1a9mw8kyiiu4m.amplifyapp.com/](https://main.d1a9mw8kyiiu4m.amplifyapp.com/)
- API: `https://q3k29evt1i.execute-api.ap-south-1.amazonaws.com/recommend`

There is no CI/CD pipeline, infrastructure-as-code, WAF, or database in this repository — those are scope choices for the hackathon build.

---

<a id="notes"></a>
## 📝 Repo notes

### Intentionally not included

| Not in the repo | Why |
|---|---|
| Accounts, login, sessions | No personal data or saved plans needed |
| Database / user records | The API is stateless; share links carry the plan |
| Cookies, analytics, trackers | Privacy by design |
| AI / LLM / ML pipeline | The ranking is deterministic and easy to audit |
| Client-side router | One screen, one job |
| CSS or UI framework | A small hand-written design system |
| Charting library | The SVG chart is purpose-built |
| TypeScript / typecheck step | Plain JavaScript keeps the hackathon build lean |
| CI, IaC, WAF | Manual deployment; throttling and account limits cover the demo profile |
| Server-side forecast cache | Every run is a live forecast request |

### Build context

Built for **Environmental Hacks 2026** (Bharat Builds Tour by WeMakeDevs, with AWS) — **Heat & Water** track, during **8–11 October 2026**. AI coding tools used: **opencode** and the **AWS Agent Toolkit** (MCP server + skills) for AWS interactions.

### Data & attribution

- Weather data by [**Open-Meteo.com**](https://open-meteo.com/) (CC BY 4.0), based on multiple national weather services. No API key required.
- Reverse place names by [**OpenStreetMap Nominatim**](https://nominatim.openstreetmap.org/) (© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL). Requests are user-triggered, cached, and sent only to resolve a label.
- The app also calls Open-Meteo geocoding directly for city search.

### Honest framing

All impact numbers (task-hours shifted to cooler windows, average forecast deltas) are **planning estimates**. HeatShift is a forecast-based scheduling aid; it is not medical advice, not a heat-safety certification, and not a sensor at the work site. If you work in heat, follow official heat guidance for your region.

---

<p align="center">
  <sub>HeatShift · Environmental Hacks 2026 · <a href="https://main.d1a9mw8kyiiu4m.amplifyapp.com/">Live app</a> · Weather by Open-Meteo (CC BY 4.0) · Place names © OpenStreetMap contributors (ODbL)</sub>
</p>
