**English** | [Português](README.pt-BR.md)

# 🎓 estagionauta-mcp

> MCP server for [Estagionauta](https://estagionauta.com.br): lets AI assistants calculate internship recess, find internship agencies and read your own application board, for Brazilian students looking for their first internship.

[![npm](https://img.shields.io/npm/v/estagionauta-mcp)](https://www.npmjs.com/package/estagionauta-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3.x-3E67B1?logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)

Connect your AI assistant (Claude, Gemini, Cursor, Windsurf, or any MCP-compatible client) to **Estagionauta**, a platform that helps Brazilian students land their first internship.

You can connect **remotely** (hosted on Cloudflare Workers, HTTP transport, no install) or **locally** (stdio via `npx`).

**Remote endpoint:** `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp` (opening it in a browser shows a small status page).
**Main product:** [estagionauta.com.br](https://estagionauta.com.br)

## About / Problem

Brazilian internships are governed by their own law (Lei nº 11.788/2008), are usually brokered by "agências integradoras" (CIEE, NUBE, IEL and others), and students often juggle many applications at once. Estagionauta already covers this on the web. This server exposes the same capabilities as **MCP tools**, so a student can ask an assistant things like "how many recess days do I get?" or "how is my internship search going?" and get answers based on real data from their Estagionauta account instead of generic advice.

The server is a thin, stateless layer: it validates inputs, calls the Estagionauta API, and reshapes the responses into compact JSON the model can reason about. It never talks to the database directly.

## ✨ Features

7 tools (no resources or prompts). Three are public, four need your Estagionauta token.

| Tool | What it does | Main params | Auth |
|:-----|:-------------|:------------|:-----|
| `calculate_recess` | Internship recess (vacation) days and proportional pay under Lei nº 11.788/2008. Runs locally, no API call. | `startDate`, `endDate?`, `salary` | No |
| `search_agencies` | Search approved internship agencies (CIEE, NUBE, IEL, etc.). | `query?`, `state?`, `city?`, `agencyType?` | No |
| `get_agency_details` | Details and student reviews for one agency (ID from `search_agencies`). | `agencyId` | No |
| `check_credits` | Credit balance, subscription status and, optionally, recent transactions. | `token?`, `includeHistory?` | Yes |
| `redeem_coupon` | Redeem a promotional coupon for credits. | `code`, `token?` | Yes |
| `check_candidatures` | List your applications (candidaturas) from the Kanban board, optionally filtered by status. | `token?`, `status?` | Yes |
| `candidatura_stats` | Metrics from your Kanban board: totals, status distribution, conversion rates, average salary. | `token?` | Yes |

Other things worth knowing:

- **Two transports, one server.** The same `createServer()` is used by the stdio binary (`npx estagionauta-mcp`) and by the Cloudflare Worker.
- **Flexible auth.** Authenticated tools accept the token as an argument, or take it once per connection (HTTP `Authorization: Bearer` header on the Worker, `ESTAGIONAUTA_TOKEN` on stdio).
- **Model-friendly errors.** API failures come back as tool results with `isError: true` and a readable message instead of crashing the session.
- **Input validation** with Zod schemas (dates, positive salary, enums for agency type and application status).

> [!NOTE]
> **Authentication:** Tools that require authentication (`Auth: Yes`) expect your Estagionauta Access Token (JWT). You can copy this token in your browser by logging into [estagionauta.com.br](https://estagionauta.com.br), heading to **Configurações da Conta** (Account Settings), and clicking "Copiar Token".
>
> To avoid pasting the token into the chat, send it once per connection instead, and the `token` argument becomes optional:
> - **Remote:** `claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp --header "Authorization: Bearer <TOKEN>"`
> - **Local (stdio):** set the `ESTAGIONAUTA_TOKEN` environment variable (e.g. `"env": { "ESTAGIONAUTA_TOKEN": "<TOKEN>" }` in `claude_desktop_config.json`).
>
> The token expires (Supabase JWT, ~1h). Proper OAuth login is on the roadmap.

## 🚀 Connect it

### Method A: Remote (hosted on Cloudflare Workers), recommended

Endpoint: `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp`

#### Claude Code
```bash
claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp
```

#### Claude Desktop
Add this to your `claude_desktop_config.json` (if your version does not accept `url` directly, bridge it with `npx -y mcp-remote <endpoint>`):
```json
{
  "mcpServers": {
    "estagionauta-mcp": {
      "url": "https://estagionauta-mcp.paulmspessoa.workers.dev/mcp"
    }
  }
}
```

#### Cursor
Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "estagionauta": {
      "url": "https://estagionauta-mcp.paulmspessoa.workers.dev/mcp"
    }
  }
}
```

### Method B: Local execution (via npm/npx)

#### Claude Desktop (Local)
Add this to your `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "estagionauta-local": {
      "command": "npx",
      "args": ["-y", "estagionauta-mcp"]
    }
  }
}
```

#### Cursor
Go to **Settings → Features → MCP**, click **Add New MCP Server** and enter:
- **Name:** `estagionauta`
- **Type:** `command`
- **Command:** `npx -y estagionauta-mcp`

### 💬 Example prompts

- *"Calculate my internship recess. I started on 2025-01-15 and my salary is R$1200"*
- *"Search for internship agencies in Pernambuco"*
- *"Find CIEE agency details and student reviews"*
- *"What agencies are available in São Paulo for consulting?"*
- *"How many vacation days do I get after 8 months of internship?"*

### 🌐 Compatible clients

Works with any AI client that supports the [Model Context Protocol](https://modelcontextprotocol.io): Claude Desktop and Claude Code, Gemini CLI and Agent Dev Kit, Cursor, Windsurf, Cline, Continue, Zed, Cherry Studio, LibreChat, and others.

## Tech stack

| Layer | Tech | Why |
|:------|:-----|:----|
| Language | TypeScript 5 (strict, ES2022, Node16 modules) | Typed API responses and tool handlers, compiled to plain ESM for `npx` |
| MCP | `@modelcontextprotocol/sdk` | Official SDK: `McpServer`, stdio transport, in-memory transport for tests |
| Input validation | Zod 3 | Tool input schemas that the SDK turns into JSON Schema for the client |
| Remote hosting | Cloudflare Workers + `agents` (`createMcpHandler`) | Serverless HTTP endpoint, no server to manage, deployed with Wrangler |
| Local runtime | Node.js 22 (stdio, `bin` entry) | Lets users run it with `npx -y estagionauta-mcp` |
| Backend (external) | Estagionauta API, Supabase (PostgreSQL + Auth) | Holds data, auth and business rules. This repo only calls it over HTTP |
| Tests | Vitest | Fast tests that run the real server through an in-memory MCP client with `fetch` mocked |
| CI/CD | GitHub Actions + `cloudflare/wrangler-action` | Build and test on PRs, build, test and deploy on push to `main` |

## Architecture

```mermaid
flowchart LR
    Client["MCP client (Claude, Cursor, Gemini CLI)"]
    Stdio["src/index.ts (stdio, npx)"]
    Worker["src/worker.ts (Cloudflare Worker, /mcp)"]
    Server["createServer() in src/server.ts"]
    Tools["7 tools in src/tools"]
    ApiClient["src/lib/api-client.ts"]
    API["Estagionauta API"]
    DB[("Supabase PostgreSQL")]

    Client -->|"stdio"| Stdio
    Client -->|"HTTP + optional Bearer token"| Worker
    Stdio --> Server
    Worker --> Server
    Server --> Tools
    Tools -->|"6 of 7 tools"| ApiClient
    ApiClient -->|"fetch, Bearer JWT"| API
    API --> DB
```

`calculate_recess` is computed inside the server. Every other tool goes through `src/lib/api-client.ts`. The Worker builds a fresh `McpServer` per request and forwards the caller's `Authorization: Bearer` token to the authenticated tools.

More diagrams (tool call sequence, user flows, data shapes, trade-offs) in [docs/architecture.md](docs/architecture.md).

## Getting started

### Prerequisites

- Node.js 22 (the version used in CI) and npm
- A Cloudflare account and `wrangler login`, only if you want to deploy the Worker
- An Estagionauta account, only for the authenticated tools

### Install, build, run

```bash
git clone https://github.com/paulpessoa/estagionauta-mcp.git
cd estagionauta-mcp
npm install            # CI uses: npm ci --legacy-peer-deps

npm run build          # compile TypeScript to dist/
npm start              # run the stdio server (node dist/index.js)
npm run dev            # tsc --watch
npm run inspector      # open the stdio server in MCP Inspector
npx wrangler dev       # run the Worker locally (endpoint at /mcp)
npm test               # run tests (Vitest)
npm run deploy         # deploy to Cloudflare Workers (needs wrangler login)
```

### Environment variables

| Variable | Where | Required | Description |
|:---------|:------|:---------|:------------|
| `ESTAGIONAUTA_API_URL` | stdio: shell env. Worker: `[vars]` in `wrangler.toml` | No | Estagionauta API base URL. Code default: `https://estagionauta-api.onrender.com`. `.env.example` points to a Cloud Run deployment instead |
| `ESTAGIONAUTA_TOKEN` | stdio only | No | Estagionauta access token used when a tool call omits `token` |
| `CLOUDFLARE_API_TOKEN` | GitHub Actions secret | For CI deploy | Used by `wrangler-action` in `.github/workflows/deploy.yml` |

The stdio server does not load `.env` files by itself: export the variables in your shell or set them in your MCP client config.

## Project structure

```
src/
  index.ts            # stdio entry point (the npm "bin")
  worker.ts           # Cloudflare Worker entry: status page for browsers, MCP handler for /mcp
  server.ts           # createServer(): builds the McpServer and registers all tools
  lib/api-client.ts   # apiGet/apiPost, API URL resolution, requireToken()
  tools/              # one file per tool (register<ToolName>(server, authToken?))
test/tools.test.ts    # Vitest suite using an in-memory MCP client and a mocked fetch
docs/                 # architecture docs and the OAuth plan
.github/workflows/    # ci.yml (PRs) and deploy.yml (push to main)
wrangler.toml         # Worker config (entry, compatibility flags, vars)
```

## Documentation

- [Architecture](docs/architecture.md) ([Português](docs/architecture.pt-BR.md)): components, tool call sequence, user flows, data shapes, technical decisions
- [OAuth plan](docs/OAUTH_PLAN.md) (Portuguese): design options for OAuth 2.1 login so the server can be added as a claude.ai connector

## Roadmap

From [docs/OAUTH_PLAN.md](docs/OAUTH_PLAN.md):

- [ ] OAuth 2.1 login for MCP clients (discovery via `/.well-known/oauth-protected-resource`, dynamic client registration, PKCE), either with Supabase as the OAuth server or with `@cloudflare/workers-oauth-provider` in the Worker
- [ ] Refresh handling for the Supabase access token (expires in ~1h)
- [ ] Keep the legacy `Authorization: Bearer` header and `token` argument working, and keep the public tools login-free
- [ ] Tests for discovery, `401` without a token, legacy header and OAuth token forwarding

## 📄 License

MIT, see [LICENSE](LICENSE).

## 👤 Author

**Paul Pessoa**, Frontend Engineer. [GitHub](https://github.com/paulpessoa) · [LinkedIn](https://linkedin.com/in/paulmspessoa)

Built to help Brazilian students land their first internship.
