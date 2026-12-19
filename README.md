# PulseWatch — API Uptime & Latency Monitor (MERN)

**PulseWatch** is a lightweight, self-hosted API uptime and latency monitoring application built on the MERN stack (MongoDB, Express.js, React, Node.js). It enables developers and DevOps teams to register HTTP/HTTPS endpoints, run scheduled background health checks, trigger on-demand checks, and inspect 24-hour uptime percentages, latency trend charts, and granular check history logs.

---

## Features

- **Endpoint Registration & Lifecycle Management:** Create, edit, pause/resume (`isActive`), and delete HTTP/HTTPS monitors with configurable HTTP method (`GET` / `HEAD`), expected status code (`100–599`), check interval (`1`, `5`, or `15` minutes), and request timeout (`1000–15000ms`).
- **Live Health Dashboard:** Summary KPI bar (`Total`, `UP`, `DOWN`, `PENDING`), status filtering, 30-second auto-refresh toggle, manual refresh, and monitor status cards with latency and last-checked timestamps.
- **On-Demand & Scheduled Checks:**
  - Trigger immediate pings via **"Check Now"** on any monitor card or detail page.
  - Automated `node-cron` worker executes due checks every minute using `Promise.allSettled()` so individual failing endpoints never disrupt the loop.
- **Accurate Latency & Error Classification:** Measures integer response latency via `performance.now()` and classifies `UP` vs `DOWN` states across status mismatches, timeouts (`ECONNABORTED` / `ETIMEDOUT`), DNS failures (`ENOTFOUND`), connection refused (`ECONNREFUSED`), and TLS/SSL errors.
- **24-Hour Observability & History:** MongoDB aggregation computes 24-hour uptime percentage, average latency, and total check count, paired with a Recharts latency trend chart and a responsive check history table.
- **Cascade Deletion & TTL Retention:** Deleting a monitor cascades to remove its `CheckLog` records, and check logs carry a 7-day MongoDB TTL index (`expireAfterSeconds: 604800`).
- **Validation, Security & Audit Logging:** Strict Zod request validation, centralized fail-closed error handling, Helmet & CORS headers, and structured JSON audit logs for mutations and checks.

---

## Tech Stack

### Backend (`server/`)
- **Runtime & Framework:** Node.js (v18+), Express.js
- **Database & ODM:** MongoDB, Mongoose
- **HTTP Client & Scheduler:** Axios, `node-cron`
- **Validation & Security:** Zod, Helmet, CORS, Morgan, Dotenv
- **Testing:** Jest, Supertest, `mongodb-memory-server`, Nock

### Frontend (`client/`)
- **Framework & Build:** React 18, Vite, React Router DOM
- **Styling & Icons:** Tailwind CSS, Lucide React
- **HTTP & Visualization:** Axios, Recharts

---

## Architecture

### High-Level Request & Worker Flow

```text
React SPA (Vite + Tailwind + Recharts)
   │
   ▼  Axios REST Client (/api/*)
Express API (Helmet, CORS, Zod Validation, Error Middleware)
   │
   ├──► Controllers ──► MongoDB (Monitor & CheckLog Collections)
   │         │
   │         ▼ (On-demand POST /api/monitors/:id/check)
   └──► pingService (Axios + performance.now + Error Classifier)
             ▲
             │ (Every minute: * * * * *)
       node-cron Scheduler (Promise.allSettled over due active monitors)
```

### App / Server Separation
- `server/src/app.js` configures Express middleware, routes, and error handlers and exports the `app` instance directly without binding a port or starting cron jobs, enabling fast, isolated Supertest integration tests.
- `server/src/server.js` loads environment variables, connects to MongoDB, boots the HTTP server, initializes `scheduler.js`, and handles `SIGINT`/`SIGTERM` graceful shutdown.

### Project Structure

```text
.
├── server/
│   ├── src/
│   │   ├── config/db.js
│   │   ├── controllers/monitorController.js
│   │   ├── middleware/
│   │   │   ├── errorHandler.js
│   │   │   └── validate.js
│   │   ├── models/
│   │   │   ├── CheckLog.js
│   │   │   └── Monitor.js
│   │   ├── routes/monitorRoutes.js
│   │   ├── services/
│   │   │   ├── pingService.js
│   │   │   └── scheduler.js
│   │   ├── validators/monitorValidator.js
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/
│   │   ├── monitorRoutes.test.js
│   │   └── pingService.test.js
│   ├── .env.example
│   ├── jest.config.js
│   └── package.json
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── CheckHistoryTable.jsx
│   │   │   ├── LatencyChart.jsx
│   │   │   ├── MonitorCard.jsx
│   │   │   ├── MonitorFormModal.jsx
│   │   │   └── SummaryBar.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   └── MonitorDetail.jsx
│   │   ├── services/api.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   ├── vite.config.js
│   └── package.json
├── .gitignore
└── README.md
```

---

## Setup & Run Instructions

### Prerequisites
- **Node.js** v18+ and **npm** v9+
- **MongoDB** (local instance or MongoDB Atlas URI) — *not required for running the automated Jest test suite, which uses `mongodb-memory-server`.*

### 1. Configure Environment Variables

**Backend (`server/.env`):**
```bash
cp server/.env.example server/.env
```
Edit `server/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/pulsewatch
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

**Frontend (`client/.env`):**
```bash
cp client/.env.example client/.env
```
Edit `client/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

### 2. Install Dependencies

```bash
cd server && npm install
cd ../client && npm install
```

### 3. Run in Development

Start the backend API + cron scheduler:
```bash
cd server
npm run dev
```

In a separate terminal, start the React frontend:
```bash
cd client
npm run dev
```

Open `http://localhost:5173` in your browser.

### 4. Run Automated Tests & Production Build

**Backend Unit & Integration Tests (offline via `mongodb-memory-server` + `nock`):**
```bash
cd server
npm test
```

**Frontend Production Build:**
```bash
cd client
npm run build
```

---

## API Reference

All endpoints return a consistent JSON envelope:
- **Success:** `{ "success": true, "data": ... }`
- **Error:** `{ "success": false, "error": { "message": "...", "details": [...] } }`

| Method | Endpoint | Description | Request Body / Query | Success Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | API & DB health check | None | `200` `{ status: "ok", dbState: "connected" }` |
| `GET` | `/api/monitors` | List monitors + summary counts | Optional `?status=UP\|DOWN\|PENDING` | `200` `{ summary: { total, up, down, pending }, monitors: [...] }` |
| `POST` | `/api/monitors` | Create a new monitor | `{ name, url, method?, expectedStatus?, intervalMinutes?, timeoutMs?, isActive? }` | `201` `monitor` |
| `GET` | `/api/monitors/:id` | Get monitor + 24h uptime & latency stats | Path `:id` (ObjectId) | `200` `{ monitor, stats24h: { totalChecks, uptimePercent, avgLatencyMs } }` |
| `PATCH` | `/api/monitors/:id` | Update config or toggle `isActive` | Partial monitor fields | `200` `updatedMonitor` |
| `DELETE` | `/api/monitors/:id` | Delete monitor + cascade delete logs | Path `:id` (ObjectId) | `200` `{ deletedId }` |
| `POST` | `/api/monitors/:id/check` | Trigger immediate manual ping | Path `:id` (ObjectId) | `200` `{ monitor, log }` |
| `GET` | `/api/monitors/:id/logs` | Fetch check history (newest first) | Query `?limit=50` (`1–200`) | `200` `logs[]` |

---

## Known Limitations

- **Single-Instance Cron Scheduler:** `node-cron` runs in-process inside `server.js`; running multiple horizontally scaled backend instances without a distributed lock would trigger duplicate scheduled pings.
- **No Authentication / Multi-Tenancy:** Designed as a single-tenant self-hosted monitor; adding user authentication or API key protection is recommended before exposing to the public internet.
- **SSRF Considerations:** Monitor URLs accept any valid `http://` or `https://` target; in shared or multi-tenant deployments, private/loopback IP ranges (`127.0.0.1`, `169.254.169.254`, RFC 1918) should be blocked prior to outbound requests.
- **7-Day Log Retention:** `CheckLog` documents expire automatically after 7 days (`604800` seconds) via MongoDB TTL indexing; long-term historical reporting would require periodic rollup aggregation.

---
## AI Development Experience (Code0)

During the development of **PulseWatch**, I used the **Code0 (CodeZero)** VS Code extension—specifically its **Code Graph**, **Feature Mapping**, and **Planned Mode** chat—to review architecture, catch edge cases, and refine both backend and frontend workflows.

1. **Activity Log 1 — Schema & Request Validator Alignment (`Monitor.js` & `monitorValidator.js`)**
   - **Goal:** Ensure Mongoose schema constraints and Zod request validators enforced identical rules for monitor creation and updates.
   - **How Code0 Helped:** Used Code0's Code Graph to inspect references between `Monitor.js`, `monitorValidator.js`, and `monitorController.js`, then used Planned Mode to align validation rules for `intervalMinutes` (`1`, `5`, `15`), `timeoutMs` (`1000–15000`), and HTTP/HTTPS URL formatting.
   - **What I Independently Verified:** Tested `POST /api/monitors` and `PATCH /api/monitors/:id` with invalid protocols (`ftp://example.com`), out-of-range timeouts, and missing required fields via Supertest and manual API calls to confirm structured `400 Bad Request` responses.
   - **Final Outcome:** Eliminated validation drift between the API layer and database layer, ensuring only valid HTTP/HTTPS endpoints can be saved.

2. **Activity Log 2 — Ping Error Classification & Timeout Handling (`pingService.js`)**
   - **Goal:** Guarantee that non-2xx HTTP responses, timeouts, and DNS/network failures are captured cleanly as `DOWN` checks without throwing unhandled rejections.
   - **How Code0 Helped:** Used Code0 in Planned Mode to refine `pingService.js` error classification (`ECONNABORTED`, `ENOTFOUND`, `ECONNREFUSED`) and configure Axios with `validateStatus: () => true` so 4xx/5xx responses are evaluated against `expectedStatus` instead of short-circuiting into the `catch` block.
   - **What I Independently Verified:** Executed unit tests in `pingService.test.js` using `nock` to simulate `200 OK`, `500 Internal Server Error`, request timeouts, and network errors, confirming accurate `statusCode`, `latencyMs`, and `errorMessage` fields.
   - **Final Outcome:** `pingService.js` reliably classifies every failure mode and records consistent latency metrics without crashing the `node-cron` scheduler.

3. **Activity Log 3 — 24h Uptime Aggregation & Dashboard State Sync (`monitorController.js`, `MonitorDetail.jsx`)**
   - **Goal:** Trace the end-to-end data flow for 24-hour uptime percentage and average latency from MongoDB aggregation to the React detail view and latency chart.
   - **How Code0 Helped:** Used Code0's Feature Mapping to trace `GET /api/monitors/:id` and `POST /api/monitors/:id/check` across the backend controller and frontend components, identifying an edge case where newly created monitors with zero logs could display `NaN` or empty chart errors.
   - **What I Independently Verified:** Manually checked the 24-hour uptime percentage and average latency math against raw `CheckLog` records in MongoDB, and verified in the browser that triggering **"Check Now"** updates the status badge, metrics, and Recharts graph immediately without a page reload.
   - **Final Outcome:** Added safe fallback handling for `PENDING` monitors with no logs and ensured smooth, real-time UI updates after manual checks.

4. **Activity Log 4 — Deterministic API Integration Testing (`monitorRoutes.test.js`)**
   - **Goal:** Build a reliable, offline-capable Jest + Supertest suite covering CRUD operations, validation errors, manual pings, and cascade deletion of logs.
   - **How Code0 Helped:** Used Code0 to structure the test setup with `mongodb-memory-server` and `nock`, verifying that importing `app.js` independently of `server.js` prevented open handles from the HTTP server and background cron job.
   - **What I Independently Verified:** Ran `npm test` locally and confirmed all unit and integration tests pass cleanly—including `400` on malformed ObjectIds, `404` on non-existent monitors, and verifying that `DELETE /api/monitors/:id` removes all associated `CheckLog` documents.
   - **Final Outcome:** Delivered a 100% passing automated test suite with zero external database or live-network flakiness.