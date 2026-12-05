# System design: estagionauta-mcp

## Problem and user

A user of Estagionauta who works with an AI assistant wants to ask about internship recess, agencies, credits and applications without leaving the chat. This server exposes those operations as MCP tools.

## End-to-end flow

```mermaid
flowchart LR
    C[MCP client] -->|stdio| I[src/index.ts]
    C -->|Streamable HTTP /mcp| W[src/worker.ts on Cloudflare]
    I --> S[createServer, src/server.ts]
    W --> S
    S --> R[calculate_recess, local]
    S -->|HTTPS, optional bearer token| API[Estagionauta API, Hono on Render]
    API --> DB[(Supabase PostgreSQL)]
```

### One important action: listing applications on the remote server

1. The client calls `check_candidatures` on `/mcp`, with `Authorization: Bearer <token>`.
2. The Worker reads the header and builds a new `McpServer` for this request, passing the token.
3. The SDK validates the arguments against the Zod schema of the tool.
4. `requireToken` picks the `token` argument or, if absent, the connection token (`src/lib/api-client.ts`).
5. `apiGet` calls `GET /api/kanban`; the API validates the token and returns only that user's data.
6. The tool filters by status when asked and returns JSON as text. Failures return `isError: true`.

## Data

The server stores nothing and has no database access. Everything comes from the Estagionauta API:

| Endpoint | Tool | Token |
|---|---|---|
| `GET /api/agencies` | `search_agencies` | No |
| `GET /api/agencies/:id` | `get_agency_details` | No |
| `GET /api/credits`, `GET /api/credits/transactions` | `check_credits` | Yes |
| `POST /api/credits/redeem` | `redeem_coupon` | Yes |
| `GET /api/kanban` | `check_candidatures`, `candidatura_stats` | Yes |

## Decisions

| Decision | Discarded alternative | Why | Cost accepted |
|---|---|---|---|
| Call the public API | Access the database directly | Authentication and rules stay in one place; the server holds no database key | Depends on the API being up, including its cold start |
| One server factory, two entry points | Separate local and remote implementations | Same tools in stdio and HTTP | Code must run on Node and on Workers |
| New server instance per HTTP request | A shared instance | The SDK does not allow reconnecting a connected server, and a request token must not leak into another | No session state between requests |
| Token passed through from header, environment or argument | OAuth from the start | Works today with clients that allow fixed headers | The user copies a token that expires in about an hour |
| Recess calculated inside the server | An API endpoint | Instant and available without the API | The rule is duplicated in `api/src/tools/calculate_recess.ts` of the web app |
| SDK pinned to 1.29.0 | Latest SDK | It is the version the installed `agents` package requires for the types to check | Updates wait for an `agents` upgrade |

## Paradigms and patterns

- Declarative: each tool declares name, description and Zod parameter schema (`src/tools/`).
- Functional: one `register...` function per tool, composed by a factory (`src/server.ts`); no classes of its own.
- Adapter: two thin transports over the same server (`src/index.ts`, `src/worker.ts`), one HTTP client for the API (`src/lib/api-client.ts`).

## Security

- The server holds no secret of its own; the deploy token is a GitHub Actions secret.
- Authorization is done entirely by the API. The server only forwards the caller's token.
- A token passed as a tool argument goes through the model's context and may remain in chat history; the header or environment variable is preferable.
- `redeem_coupon` changes the account; confirmation depends on the MCP client.
- Weak points: no OAuth; no rate limit in the Worker; `agencyId` is not validated as a UUID before being placed in the request path; API error bodies are returned to the client; `any` in the Worker signature.

## Operation and cost

- Remote: Cloudflare Workers, configured in `wrangler.toml`, deployed by `.github/workflows/deploy.yml` after build and tests. CI for pull requests is in `ci.yml`.
- Local: `node dist/index.js` over stdio.
- A browser GET without an event stream `Accept` header returns a static status page. The page does not check the API.
- No monitoring or alerting is defined in this repository.

## Limits and scale

With ten times the usage, the first limit is the Estagionauta API (single free instance, and requests from the Worker may share its per-IP rate limit). The Worker itself is stateless. There is no cache and no request timeout, and `search_agencies` returns the whole result set without pagination.

Tests (`test/tools.test.ts`) cover tool registration, the recess calculation, parameter and token forwarding and error handling, with `fetch` mocked. The Worker entry point is not covered.

## Next milestones

| Milestone | Value for the user | Done when |
|---|---|---|
| OAuth (see `OAUTH_PLAN.md`) | Connect without copying tokens, including on claude.ai | A connector logs in and calls `check_credits` |
| Pagination in agency search | Smaller answers in the model context | The tool accepts a limit and a page |
| Timeout and clearer errors | No hanging calls during the API cold start | A slow API produces a readable error |
| `agents` and Zod upgrade | Fewer dependency alerts | Install works without `--legacy-peer-deps` |
