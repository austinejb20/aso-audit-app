# ASO Audit Agent

AI-powered Apple App Store optimization audits. Paste an App Store URL, confirm the app, and get a scored, evidence-backed report with recommendations, screenshot analysis, and competitor comparison. Progress streams live to the browser while the audit runs.

## Overview

ASO Audit Agent helps mobile marketers and developers understand why an app might be underperforming in the App Store. Users paste an App Store URL, confirm the app, and receive a scored audit with evidence-backed recommendations, screenshot analysis, and competitor comparisons. Progress streams live to the browser as the audit runs, and past audits are saved in a sidebar for later review.

## System Architecture

```mermaid
flowchart LR
  WebClient["Web Client"]
  API["API Server"]
  AI["AI Analysis Gateway"]
  Apple["Apple iTunes API"]
  Firecrawl["Firecrawl Scraper"]
  Store["History Store"]

  WebClient -- "Start audit and stream" --> API
  API -- "Fetch metadata" --> Apple
  API -- "Scrape page" --> Firecrawl
  API -- "Analyze listing" --> AI
  API -- "Save history" --> Store

  style WebClient fill:#1e1b4b,stroke:#6366f1,stroke-width:2px,color:#fff
  style API fill:#2e1065,stroke:#8b5cf6,stroke-width:2px,color:#fff
  style AI fill:#2e1065,stroke:#8b5cf6,stroke-width:2px,color:#fff
  style Apple fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#fff
  style Firecrawl fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#fff
  style Store fill:#0f172a,stroke:#3b82f6,stroke-width:2px,color:#fff
```

## Production URLs

- Frontend: https://aso-audit-web.onrender.com
- API: https://aso-audit-api.onrender.com

## Project Structure

```text
apps/
  web/   Next.js chat UI with sidebar history and conversation rendering
  api/   NestJS backend for previewing audits, SSE progress, caching, rate limiting,
         and history persistence

packages/
  schemas/   @aso/schemas   - Zod schemas and inferred domain types
  core/      @aso/core      - scoring, constants, helpers, and URL parsing
  prompts/   @aso/prompts   - prompt builders and ASO evaluation framework
  agents/    @aso/agents    - analysis gateway abstraction and providers
  tools/     @aso/tools     - external tool adapters and analyzers
  workflows/ @aso/workflows - orchestration for parallel audit steps and scoring
```

## Features

- **End-to-end ASO audit**: Analyzes ten App Store dimensions, scores each out of 100, and surfaces evidence-backed recommendations.
- **Screenshot and review analysis**: Uses vision models to evaluate screenshot quality and mines reviews for actionable insights.
- **Competitor comparison**: Identifies similar apps and benchmarks ratings, screenshots, and positioning.
- **Live progress streaming**: Streams each audit stage to the UI in real time via Server-Sent Events.
- **Session-scoped history**: Saves audits per browser session, so users can revisit past reports from the sidebar.
- **Smart caching and rate limiting**: Caches completed audits to save tokens and enforces per-session rate limits on write endpoints.

### End-to-end audit flow

```mermaid
sequenceDiagram
  actor User
  participant Web
  participant API
  participant Engine

  User->>Web: Paste App Store URL
  Web->>API: Start audit
  API->>Engine: Fetch and analyze listing
  API-->>Web: Stream progress
  Web->>User: Display final report
```

### AI analysis workflow

```mermaid
sequenceDiagram
  participant API
  participant Engine
  participant LLM

  API->>Engine: Submit app listing
  Engine->>Engine: Run parallel dimension analyses
  Engine->>LLM: Score each dimension
  Engine->>LLM: Generate recommendations
  Engine-->>API: Return structured report
```

## Installation

**Prerequisites:** Node.js 20+ and pnpm via Corepack.

```bash
git clone https://github.com/godwintrav/aso-audit-app.git
cd aso-audit-app
corepack enable
pnpm install
cp .env.example .env
```

Edit `.env` and add your `OPENAI_API_KEY` and `FIRECRAWL_API_KEY`.

```bash
pnpm dev
```

Open http://localhost:3000 and paste an App Store URL.

## Usage

Open the web app, paste an App Store URL such as the one below, and click Run.

```text
https://apps.apple.com/us/app/uber-request-a-ride/id368677368
```

You can also trigger an audit directly with curl.

```bash
curl -X POST https://aso-audit-api.onrender.com/audit/run \
  -H "Content-Type: application/json" \
  -H "X-Session-Id: $(uuidgen)" \
  -d '{"url":"https://apps.apple.com/us/app/uber-request-a-ride/id368677368"}'
```

## API Documentation

**Base URL:** `https://aso-audit-api.onrender.com` or `http://localhost:3001`

**Authentication:** Pass a browser-generated session id in the `X-Session-Id` header. The web app stores this in `localStorage`.

**Rate limiting:** Write endpoints (`POST /audit/preview`, `POST /audit/run`) are rate-limited per session or IP. Exceeding the limit returns `429 Too Many Requests` with a `Retry-After` header.

---

#### POST /audit/preview

Resolves an App Store URL to a preview card.

**Request:**
```json
{
  "url": "https://apps.apple.com/us/app/uber-request-a-ride/id368677368",
  "refresh": false
}
```

**Response:**
```json
{
  "appId": "368677368",
  "country": "us",
  "url": "https://apps.apple.com/us/app/uber-request-a-ride/id368677368",
  "title": "Uber - Request a ride",
  "developer": "Uber Technologies, Inc.",
  "category": "Travel",
  "iconUrl": "https://example.com/icon.png"
}
```

**Headers:**
- `X-Cache: HIT | MISS`

**Errors:**
- `400`: Invalid or non-App-Store URL
- `429`: Rate limit exceeded

---

#### POST /audit/run

Starts a full audit and returns the audit id.

**Request:**
```json
{
  "url": "https://apps.apple.com/us/app/uber-request-a-ride/id368677368",
  "refresh": false
}
```

**Response:**
```json
{
  "auditId": "d939c186-e120-4211-8e2f-cd70fe95d287"
}
```

**Errors:**
- `400`: Invalid URL
- `429`: Rate limit exceeded

---

#### GET /audit/:id

Fetches the current status or final report of an audit.

**Response:**
```json
{
  "auditId": "d939c186-e120-4211-8e2f-cd70fe95d287",
  "status": "completed",
  "preview": { ... },
  "progress": [ ... ],
  "report": { ... },
  "error": null,
  "createdAt": "2026-06-12T00:00:00.000Z",
  "updatedAt": "2026-06-12T00:00:00.000Z"
}
```

**Errors:**
- `400`: Invalid audit id format
- `404`: Audit not found

---

#### GET /audit/:id/stream

Server-Sent Events stream of progress updates.

**Events:**
```json
{
  "data": {
    "auditId": "d939c186-e120-4211-8e2f-cd70fe95d287",
    "stage": "analyze_screenshots",
    "label": "Analyzing screenshots",
    "status": "started",
    "message": null,
    "at": "2026-06-12T00:00:00.000Z"
  }
}
```

**Errors:**
- `400`: Invalid audit id format
- `404`: Audit not found

---

#### GET /conversations

Lists the current session's past audits for the sidebar.

**Response:**
```json
[
  {
    "id": "d939c186-e120-4211-8e2f-cd70fe95d287",
    "title": "Uber - Request a ride",
    "status": "completed",
    "iconUrl": "https://example.com/icon.png",
    "createdAt": "2026-06-12T00:00:00.000Z",
    "updatedAt": "2026-06-12T00:00:00.000Z"
  }
]
```

---

#### GET /conversations/:id

Fetches a single past audit, including its full report.

**Response:**
```json
{
  "id": "d939c186-e120-4211-8e2f-cd70fe95d287",
  "sessionId": "...",
  "url": "https://apps.apple.com/us/app/uber-request-a-ride/id368677368",
  "title": "Uber - Request a ride",
  "status": "completed",
  "preview": { ... },
  "report": { ... },
  "error": null,
  "createdAt": "2026-06-12T00:00:00.000Z",
  "updatedAt": "2026-06-12T00:00:00.000Z"
}
```

**Errors:**
- `400`: Invalid conversation id format
- `404`: Conversation not found

---

#### DELETE /conversations/:id

Deletes a past audit from the session history.

**Response:** `204 No Content`

**Errors:**
- `400`: Invalid conversation id format
- `404`: Conversation not found

---

#### GET /healthz

Health check used by the hosting platform.

**Response:**
```json
{
  "status": "ok",
  "uptime": 123,
  "timestamp": "2026-06-12T00:00:00.000Z"
}
```

### Environment Variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | yes | - | GPT-4o text + vision analysis |
| `FIRECRAWL_API_KEY` | yes | - | Scraping reviews, subtitle, and competitors |
| `API_PORT` | no | `3001` | API port |
| `WEB_ORIGIN` | no | `http://localhost:3000` | Allowed CORS origins, comma-separated |
| `ASO_TEXT_MODEL` | no | `gpt-4o` | Text model override |
| `ASO_VISION_MODEL` | no | `gpt-4o` | Vision model override |
| `CACHE_ENABLED` | no | `true` | Toggle response caching |
| `CACHE_TTL_SECONDS` | no | `86400` | Cache freshness (24 hours) |
| `CACHE_MAX_ENTRIES` | no | `500` | Max cached apps before LRU eviction |
| `RATE_LIMIT_TTL_SECONDS` | no | `60` | Rate-limit window |
| `RATE_LIMIT_MAX` | no | `10` | Max write requests per IP per window |
| `HISTORY_PERSISTENCE` | no | `file` | `file` or `memory` |
| `CONVERSATIONS_FILE` | no | `./data/conversations.json` | History file path (file mode) |
| `CONVERSATIONS_MAX_PER_SESSION` | no | `50` | Max audits stored per session |
| `HTTP_TIMEOUT_MS` | no | `20000` | iTunes Lookup timeout |
| `FIRECRAWL_TIMEOUT_MS` | no | `60000` | Firecrawl scrape timeout |
| `LLM_TIMEOUT_MS` | no | `60000` | OpenAI timeout |

## Technologies Used

| Technology | Purpose |
| --- | --- |
| [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) | Type-safe language for the entire monorepo |
| [![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)](https://nextjs.org/) | Frontend framework and routing |
| [![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://react.dev/) | UI library |
| [![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) | Utility-first styling |
| [![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat&logo=shadcnui&logoColor=white)](https://ui.shadcn.com/) | Accessible component primitives |
| [![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)](https://nestjs.com/) | Backend framework and dependency injection |
| [![Mastra](https://img.shields.io/badge/Mastra-7C3AED?style=flat&logo=mastra&logoColor=white)](https://mastra.ai/) | AI workflow orchestration |
| [![Vercel AI SDK](https://img.shields.io/badge/Vercel%20AI%20SDK-000000?style=flat&logo=vercel&logoColor=white)](https://sdk.vercel.ai/) | LLM streaming and structured outputs |
| [![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)](https://openai.com/) | Text and vision model provider |
| [![Firecrawl](https://img.shields.io/badge/Firecrawl-F59E0B?style=flat&logo=firecrawl&logoColor=white)](https://firecrawl.dev/) | App Store page scraping |
| [![Zod](https://img.shields.io/badge/Zod-3068B7?style=flat&logo=zod&logoColor=white)](https://zod.dev/) | Schema validation and runtime safety |
| [![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)](https://vitest.dev/) | Unit and integration testing |
| [![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white)](https://pnpm.io/) | Package manager and workspaces |
| [![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/) | Runtime environment |

## Contributing

Contributions are welcome. See [AGENTS.md](./AGENTS.md) for the project layout, architecture, and conventions. Please open an issue or pull request with a clear description of the change.

## Author

Built by Godwin Odenigbo.

- LinkedIn: [linkedin.com/in/godwin-odenigbo-251755174](https://linkedin.com/in/godwin-odenigbo-251755174)

## Badges

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)](https://pnpm.io/)

[![Readme was generated by Dokugen](https://img.shields.io/badge/Readme%20was%20generated%20by-Dokugen-brightgreen)](https://dokugen.samueltuoyo.com)