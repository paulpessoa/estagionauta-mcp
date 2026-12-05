**English** | [Português](architecture.pt-BR.md)

# Architecture

`estagionauta-mcp` is a stateless Model Context Protocol server. It exposes 7 tools to AI clients and turns tool calls into HTTP requests to the Estagionauta API. It has no database, no UI (apart from a small status page served by the Worker to browsers) and no stored state.

Source of truth for this document: `src/index.ts`, `src/worker.ts`, `src/server.ts`, `src/lib/api-client.ts`, `src/tools/*.ts`, `test/tools.test.ts`, `wrangler.toml` and `.github/workflows/*.yml`.

## 1. System context

```mermaid
flowchart TD
    subgraph Clients["MCP clients"]
        Remote["Claude Code, Claude Desktop, Cursor (remote URL)"]
        Local["Claude Desktop, Cursor, Gemini CLI (npx, stdio)"]
        Browser["Web browser"]
    end

    subgraph ThisRepo["estagionauta-mcp (this repo)"]
        Worker["src/worker.ts - Cloudflare Worker"]
        Status["Inline HTML status page"]
        Stdio["src/index.ts - stdio entry"]
        Factory["createServer(authToken) - src/server.ts"]
        Recess["calculate_recess (local math)"]
        Public["search_agencies, get_agency_details"]
        Private["check_credits, redeem_coupon, check_candidatures, candidatura_stats"]
        ApiClient["api-client.ts: apiGet, apiPost, requireToken"]
    end

    subgraph External["Estagionauta platform (other repos)"]
        API["Estagionauta API"]
        Auth["Supabase Auth (issues the JWT)"]
        DB[("Supabase PostgreSQL")]
    end

    Remote -->|"POST /mcp, optional Authorization: Bearer"| Worker
    Browser -->|"GET without text/event-stream"| Worker
    Worker --> Status
    Local -->|"stdio, optional ESTAGIONAUTA_TOKEN"| Stdio
    Worker -->|"new server per request"| Factory
    Stdio -->|"one server per process"| Factory
    Factory --> Recess
    Factory --> Public
    Factory --> Private
    Public --> ApiClient
    Private --> ApiClient
    ApiClient -->|"HTTPS JSON, Bearer JWT when needed"| API
    API --> Auth
    API --> DB
```

| Component | File | Responsibility |
|:----------|:-----|:---------------|
| stdio entry | `src/index.ts` | npm `bin`. Creates one server with `ESTAGIONAUTA_TOKEN` and connects it to `StdioServerTransport` |
| Worker entry | `src/worker.ts` | Serves the status page to plain `GET`s. For MCP traffic, reads the Bearer token, creates a new server and delegates to `createMcpHandler` from `agents/mcp` |
| Server factory | `src/server.ts` | Builds the `McpServer` and registers the 7 tools, passing the connection token to the authenticated ones |
| Tools | `src/tools/*.ts` | Zod input schema, call to the API (or local math), reshaping of the response, error handling |
| API client | `src/lib/api-client.ts` | Resolves the API base URL, adds `Authorization`, throws on non-2xx with status and body |
| Estagionauta API | external | Validates the JWT, applies business rules, reads and writes Supabase |

The API endpoints used by the tools:

| Tool | Method and path | Auth |
|:-----|:----------------|:-----|
| `search_agencies` | `GET /api/agencies?query&state&city&agencyType` | No |
| `get_agency_details` | `GET /api/agencies/:id` | No |
| `check_credits` | `GET /api/credits`, plus `GET /api/credits/transactions` when `includeHistory` is true | Bearer |
| `redeem_coupon` | `POST /api/credits/redeem` with `{ code }` | Bearer |
| `check_candidatures` | `GET /api/kanban` | Bearer |
| `candidatura_stats` | `GET /api/kanban` | Bearer |
| `calculate_recess` | none | No |

## 2. Main sequence: an MCP client calls a tool on the remote Worker

This is the main technical flow. It shows how the token sent once by the client (header) reaches an authenticated tool, and how API errors come back to the model.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client as MCP client (Claude or Cursor)
    participant Worker as Cloudflare Worker (src/worker.ts)
    participant Handler as createMcpHandler (agents/mcp)
    participant Server as McpServer (createServer)
    participant Tool as check_credits handler
    participant ApiClient as api-client.ts
    participant API as Estagionauta API
    participant DB as Supabase

    User->>Client: How many credits do I have left?
    Note over Client,Worker: Client was configured with the /mcp URL and an Authorization Bearer header
    Client->>Worker: POST /mcp tools/call check_credits (Authorization: Bearer JWT)
    Worker->>Worker: Not a plain browser GET, so handle as MCP
    Worker->>Worker: Extract token from Authorization header
    Worker->>Server: createServer(authToken) - new instance for this request
    Worker->>Handler: createMcpHandler(server)(request, env, ctx)
    Handler->>Server: JSON-RPC tools/call
    Server->>Server: Validate arguments with the Zod schema
    Server->>Tool: run handler (token argument omitted)
    Tool->>Tool: requireToken(argToken, connectionToken)
    Tool->>ApiClient: apiGet /api/credits with the JWT
    ApiClient->>API: GET /api/credits (Authorization: Bearer JWT)
    API->>DB: Validate JWT and read the user balance
    DB-->>API: row
    alt 2xx
        API-->>ApiClient: credits, totals, subscription_status
        ApiClient-->>Tool: parsed JSON
        Tool-->>Server: content text = JSON with balance (and history if requested)
    else non-2xx, for example expired JWT
        API-->>ApiClient: 401 with error body
        ApiClient-->>Tool: throws Error with status and body
        Tool-->>Server: isError true, message asks to check the token
    end
    Server-->>Handler: JSON-RPC result
    Handler-->>Client: HTTP response
    Client-->>User: Answer written by the model from the tool result
```

### Same call over stdio

```mermaid
sequenceDiagram
    autonumber
    participant Client as MCP client (Claude Desktop, Cursor)
    participant Proc as node dist/index.js (npx)
    participant Server as McpServer
    participant API as Estagionauta API

    Client->>Proc: spawn process with env ESTAGIONAUTA_TOKEN (optional)
    Proc->>Server: createServer(process.env.ESTAGIONAUTA_TOKEN)
    Proc->>Server: connect(StdioServerTransport)
    Client->>Server: initialize, tools/list over stdin
    Server-->>Client: 7 tools with JSON Schemas
    Client->>Server: tools/call check_candidatures with status interview
    Server->>API: GET /api/kanban (Bearer token from argument or env)
    API-->>Server: list of applications
    Server->>Server: filter by status, map to compact fields
    Server-->>Client: content text = JSON with count and applications
```

### Authentication today (OAuth is not implemented)

There is no OAuth flow in the code yet. The server never issues or validates tokens: it only forwards a Supabase access token to the API, which validates it. The token can come from three places, resolved by `requireToken(argToken, connectionToken)` in `src/lib/api-client.ts`:

1. `token` argument of the tool call (wins if present)
2. Connection token: `Authorization: Bearer` header on the Worker, or `ESTAGIONAUTA_TOKEN` on stdio
3. Neither: the tool returns `isError: true` with "Missing authentication token" and makes no HTTP call

The planned OAuth 2.1 design (Supabase as OAuth server, or `@cloudflare/workers-oauth-provider` in the Worker) is described in [OAUTH_PLAN.md](OAUTH_PLAN.md).

## 3. Main user flows

### 3.1 Calculate internship recess (no API, no login)

```mermaid
flowchart TD
    A["Student asks: how many recess days do I get?"] --> B["Model calls calculate_recess with startDate, endDate, salary"]
    B --> C{"Zod: salary is a positive number?"}
    C -->|"no"| X["SDK returns a validation error"]
    C -->|"yes"| D{"Dates parse?"}
    D -->|"no"| E["Text: Invalid start or end date"]
    D -->|"yes"| F["Days between dates in UTC, endDate defaults to today"]
    F --> G["Months = days / 30, a remainder of 15 days or more counts as a month"]
    G --> H["Recess days = floor(months / 12 x 30)"]
    H --> I["Payment = recess days x salary / 30"]
    I --> J["JSON with months, days, recess, payment, formula and law reference"]
```

### 3.2 Find an internship agency

```mermaid
flowchart TD
    A["Student asks for agencies in a state or city"] --> B["search_agencies with query, state, city, agencyType"]
    B --> C["GET /api/agencies with only the filters that were set"]
    C --> D{"success and agencies present?"}
    D -->|"no"| E["Text: No agencies found"]
    D -->|"yes"| F["List with id, name, city, state, rating, contacts"]
    F --> G["Model picks an agency id"]
    G --> H["get_agency_details with agencyId"]
    H --> I["GET /api/agencies/:id"]
    I --> J["Agency profile, contact block and student reviews"]
```

### 3.3 Authenticated tool call (credits, coupon, applications)

```mermaid
flowchart TD
    A["Model calls an authenticated tool"] --> B{"token argument present?"}
    B -->|"yes"| D["Use the argument"]
    B -->|"no"| C{"Connection token present?"}
    C -->|"yes"| D2["Use header token (Worker) or ESTAGIONAUTA_TOKEN (stdio)"]
    C -->|"no"| E["isError: Missing authentication token, no HTTP call"]
    D --> F["Call the API with Authorization: Bearer"]
    D2 --> F
    F --> G{"Response ok?"}
    G -->|"yes"| H["Reshape JSON and return it as text"]
    G -->|"no"| I["isError with status and body, plus a hint to check the token or coupon"]
```

### 3.4 Application statistics from the Kanban board

```mermaid
flowchart TD
    A["Student asks how the internship search is going"] --> B["candidatura_stats"]
    B --> C["GET /api/kanban (all applications of the user)"]
    C --> D{"Any applications?"}
    D -->|"no"| E["Text: add applications to the Kanban first"]
    D -->|"yes"| F["Count per status (10 known statuses)"]
    F --> G["Parse BRL salary strings and average them"]
    G --> H["Active = total - hired - rejected"]
    H --> I["Conversion rates: application to interview, interview to offer, success rate"]
    I --> J["JSON metrics returned to the model"]
```

## 4. Data shapes

The server has no schema or migrations of its own. The diagram shows the API response types declared in `src/tools/*.ts` (field names as the API returns them). `USER` is implicit: it is identified by the JWT and never appears as a field.

```mermaid
erDiagram
    AGENCY ||--o{ REVIEW : "has approved"
    USER ||--o{ APPLICATION : "tracks on Kanban"
    USER ||--|| CREDIT_BALANCE : "has"
    USER ||--o{ TRANSACTION : "has"

    AGENCY {
        string id PK "UUID"
        string name
        string description "nullable"
        string agency_type "faculdade, consultoria, agencia_privada, orgao_publico, instituto, fundacao, outro"
        string city "nullable"
        string state "nullable, UF such as PE or SP"
        string address "nullable"
        number rating "nullable"
        number total_reviews
        string email "nullable"
        string phone "nullable"
        string website "nullable"
        string instagram "nullable"
        string logo_url "nullable"
    }
    REVIEW {
        string id PK
        number rating
        string comment "nullable"
        string created_at
    }
    USER {
        string jwt "Supabase access token, not stored by this server"
    }
    APPLICATION {
        string id PK
        string company
        string position
        string status "see table below"
        string appliedDate
        string salary "nullable, BRL text such as R$ 1.500,00"
        string location
        number progress "percent"
        string nextAction "nullable"
        string nextActionDate "nullable"
        string notes
        string_array tags
    }
    CREDIT_BALANCE {
        number credits
        number total_credits_used
        number total_credits_purchased
        string subscription_status
    }
    TRANSACTION {
        string id PK
        number amount
        string type
        string description "nullable"
        string created_at
    }
```

Application statuses accepted by `check_candidatures` and counted by `candidatura_stats`: `interested`, `applied`, `test`, `group_dynamics`, `interview`, `cultural_fit`, `resource`, `offer`, `hired`, `rejected`. They are Kanban columns, not a state machine: this server does not enforce transitions between them, so there is no state diagram.

## 5. Build, test and deploy

```mermaid
flowchart LR
    PR["Pull request to main"] --> CI["ci.yml: npm ci, build, test"]
    Push["Push to main"] --> Deploy["deploy.yml: npm ci, build, test"]
    Deploy --> Wrangler["wrangler-action deploy (CLOUDFLARE_API_TOKEN secret)"]
    Wrangler --> CF["estagionauta-mcp Worker on workers.dev"]
    Dev["Developer machine"] -->|"npm run deploy"| CF
```

Tests (`test/tools.test.ts`, 8 cases) connect a real `McpServer` to an SDK `Client` through `InMemoryTransport.createLinkedPair()` and stub the global `fetch`. They cover: tool registration, recess math and invalid dates, query params forwarding, Bearer header, `isError` on API failure, connection token fallback and the missing token error. The Worker entry (`src/worker.ts`) is not covered by tests.

## 6. Key technical decisions and trade-offs

- **One server factory, two transports.** `createServer(authToken?)` in `src/server.ts` is the only place where tools are registered. `src/index.ts` (stdio) and `src/worker.ts` (HTTP) are thin adapters. Trade-off: the two entries resolve the token differently (env var vs header), so behaviour has to be kept in sync by convention, and only the shared part is tested.
- **New `McpServer` per HTTP request.** The Worker comment explains that the SDK does not allow connecting an already connected server to a new transport, and reusing a singleton caused Cloudflare error 1101. Creating the server per request also makes the connection token request-scoped with no shared state. Trade-off: tool registration runs on every request (cheap for 7 tools) and there is no server-side session state.
- **The MCP server never touches the database.** All data goes through the Estagionauta API, which already owns auth and validation. Trade-off: an extra network hop and a dependency on the API being up and on its response shapes, which are re-declared as TypeScript interfaces in each tool instead of being shared.
- **Token precedence: argument, then connection.** `requireToken` lets the same tool work with clients that can only send arguments and with clients that can send headers or env vars. Trade-off: when the token is passed as an argument it goes through the model's context, so the README recommends the header or env var. Tokens expire in about an hour and there is no refresh until OAuth lands.
- **Errors as tool results, not exceptions.** Handlers catch errors and return `isError: true` with a readable message, so the model can explain the failure to the user. `api-client.ts` includes the HTTP status and body in the message. Trade-off: the raw API body can reach the model. `calculate_recess` returns its invalid date messages without `isError`.
- **Recess calculated locally.** `calculate_recess` has no I/O, which makes it fast, testable and available without login. Trade-off: it approximates months as 30 days (a remainder of 15 days or more counts as a full month) and floors the recess days, which is a simplification of the law, not a legal calculation.
- **Statistics computed in the MCP layer.** `candidatura_stats` downloads the whole Kanban list and computes counts, averages and conversion rates in TypeScript, including a heuristic parser for BRL salary strings. Trade-off: no new API endpoint was needed, but every call transfers the full list and the salary parsing depends on free text.
- **API URL resolution with fallbacks.** `getApiUrl()` tries `process.env`, then `globalThis`, then a hard-coded default, guarded with `try/catch` to work in both Node and Workers. Trade-off: the default in code and `wrangler.toml` (`onrender.com`) differs from `.env.example` (Cloud Run), so it is easy to point at the wrong backend without noticing.
- **Status page inside the Worker.** Plain browser `GET` requests (no `text/event-stream` in `Accept`) get an inline HTML page, so opening the URL shows something useful. Trade-off: about 110 lines of HTML and CSS live in a template string in `src/worker.ts`.
