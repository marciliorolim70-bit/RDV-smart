# Threat Model

## Project Overview

This repository is a pnpm workspace monorepo with three notable artifacts: a production React + Vite web app (`artifacts/rdv-smart`), a small Express 5 API (`artifacts/api-server`), and a design-only mockup sandbox (`artifacts/mockup-sandbox`). The currently deployed end-user product is RDV Smart, a Brazilian Portuguese travel-expense tracker that stores expense data locally in the browser, supports OCR-assisted receipt entry, and exports data to CSV, PDF, and clipboard text.

Production assumptions for this scan:
- `NODE_ENV` is `production` in deployed server processes.
- TLS between clients and the deployed app is handled by the platform.
- `artifacts/mockup-sandbox` is not deployed to production unless future evidence shows otherwise.
- Only vulnerabilities reachable in production should be reported.

## Assets

- **Travel expense records** — expense descriptions, dates, payment methods, and amounts stored in the RDV Smart browser app. These can contain personal or business-sensitive travel details.
- **Generated reports** — CSV, PDF, and copied summaries derived from user-entered expenses. These outputs may be opened in external applications or shared over email and chat.
- **Application availability and integrity** — the static web app must not allow malicious input to corrupt exported outputs or disrupt normal use.
- **Server process and logs** — the Express API and its logs, even though the current API surface is small.
- **Future auth or API tokens in shared libraries** — `lib/api-client-react` contains bearer-token support intended for non-browser/mobile callers and becomes sensitive if adopted by future clients.

## Trust Boundaries

- **Browser UI to local browser storage** — RDV Smart persists expense data to `localStorage`; any data stored there becomes available to scripts executing in the same origin and to anyone with access to that browser profile.
- **User-controlled input to exported files** — manually entered or OCR-derived expense fields cross into CSV, PDF, and copied text outputs that may be consumed by other applications.
- **Browser to OCR library** — receipt images are processed client-side by Tesseract; uploaded files are untrusted and must be bounded to avoid excessive client resource use.
- **Internet to Express API** — requests reach `artifacts/api-server/src/app.ts` and the mounted `/api` routes. The current public surface is only `/api/healthz`.
- **Shared library to future external APIs** — `lib/api-client-react` can attach bearer tokens and call remote APIs when used by future consumers.
- **Production vs. design-only boundary** — `artifacts/mockup-sandbox` exists for development/canvas preview and should normally be excluded from production scanning.

## Scan Anchors

- **Production entry points**
  - `artifacts/rdv-smart/src/main.tsx`
  - `artifacts/api-server/src/index.ts`
  - `artifacts/api-server/src/app.ts`
- **Highest-risk production areas**
  - `artifacts/rdv-smart/src/components/AddExpenseForm.tsx`
  - `artifacts/rdv-smart/src/pages/RDVDashboard.tsx`
  - `artifacts/rdv-smart/src/lib/pdfExport.ts`
  - `artifacts/rdv-smart/src/lib/receiptOcr.ts`
  - `lib/api-client-react/src/custom-fetch.ts`
- **Public vs authenticated vs admin surfaces**
  - Current production surfaces are public; there is no implemented auth or admin area in the deployed app.
  - The API currently exposes only `GET /api/healthz`.
- **Usually dev-only / out of scope**
  - `artifacts/mockup-sandbox/**` unless production reachability is demonstrated.
  - Build output directories such as `dist/**`.

## Threat Categories

### Tampering

The most relevant tampering risk in this project is user-controlled expense content crossing into exported artifacts. Expense descriptions can be typed by the user or inferred from OCR, then embedded into CSV, PDF, and copied summaries. Export features must treat those fields as hostile and ensure they cannot alter the meaning of generated files or trigger unintended behavior in downstream tools such as spreadsheet software.

Required guarantees:
- User-controlled fields included in CSV exports MUST be neutralized so spreadsheet applications do not interpret them as formulas or commands.
- OCR-derived values MUST be treated exactly like manual user input and MUST not bypass output-encoding rules.
- Client-side validation MUST not be relied on as a security boundary for exported content.

### Information Disclosure

RDV Smart is intentionally local-first, so the main confidentiality risk is exposure of browser-stored expense data and generated reports. The application stores expense records in `localStorage`, and exported summaries may contain sensitive travel details. Because this is a public single-page app with no server-side account system, confidentiality depends on avoiding unnecessary exposure and carefully handling outputs.

Required guarantees:
- Sensitive expense data MUST not be sent to external services unless the product explicitly documents and intends that behavior.
- Logs and errors in the API server MUST not expose authorization headers, cookies, or set-cookie values.
- Any future move from local-only storage to server-backed storage MUST add explicit authentication and per-user authorization.

### Denial of Service

The production API surface is small, but the client performs OCR and report generation on untrusted user-supplied files and input. Excessive or malformed inputs should not cause disproportionate resource use beyond what is necessary for normal operation.

Required guarantees:
- Browser-side receipt processing MUST keep file type and size limits in place.
- Any future public API endpoints beyond health checks MUST add request-size limits and, where appropriate, rate limiting.
- External network calls added in the future MUST use timeouts and bounded retries.

### Elevation of Privilege

There is no current auth or admin privilege model in the deployed app, so classic privilege escalation is not presently a primary threat. The relevant forward-looking risk is that future server endpoints or shared fetch clients could introduce authorization-sensitive operations without matching server-side checks.

Required guarantees:
- Any future API endpoint that exposes user data or mutates state MUST enforce authentication and authorization server-side.
- Shared client helpers that attach bearer tokens MUST only be used in contexts where token storage and transport are appropriate.
