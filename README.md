# estagionauta-mcp

[Versão em português](README.pt-BR.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Model Context Protocol server for [Estagionauta](https://estagionauta.com.br), a web app for Brazilian students looking for an internship. It lets an assistant such as Claude or Cursor calculate internship recess, search internship agencies and, with the user's token, read their credits and application board.

Remote endpoint (Streamable HTTP, Cloudflare Workers): `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp`

## Screenshots

Opening the Worker in a browser shows a page with the connection URL.

| Desktop | Mobile |
|---|---|
| ![Worker page, desktop](docs/screenshots/worker-home-desktop.png) | <img src="docs/screenshots/worker-home-mobile.png" alt="Worker page, mobile" width="260"> |

## Tools

Seven tools, no resources or prompts.

| Tool | What it does | Main parameters | Token |
|---|---|---|---|
| `calculate_recess` | Recess days and proportional pay under Lei 11.788/2008. Runs locally, no API call. | `startDate`, `endDate?`, `salary` | No |
| `search_agencies` | Search approved internship agencies. | `query?`, `state?`, `city?`, `agencyType?` | No |
| `get_agency_details` | Details and student reviews of one agency. | `agencyId` | No |
| `check_credits` | Credit balance, plan and, optionally, transactions. | `token?`, `includeHistory?` | Yes |
| `redeem_coupon` | Redeem a promotional coupon. Changes the account. | `code`, `token?` | Yes |
| `check_candidatures` | List applications on the board. | `token?`, `status?` | Yes |
| `candidatura_stats` | Metrics of the board. | `token?` | Yes |

## Connect

### Remote

```bash
claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp
```

Cursor (`~/.cursor/mcp.json`) and other clients that accept a URL:

```json
{
  "mcpServers": {
    "estagionauta": {
      "url": "https://estagionauta-mcp.paulmspessoa.workers.dev/mcp"
    }
  }
}
```

Clients without URL support can bridge it with `npx -y mcp-remote <endpoint>`.

### Local (stdio)

The package is not published on npm, so build it from source:

```bash
git clone https://github.com/paulpessoa/estagionauta-mcp.git
cd estagionauta-mcp
npm install --legacy-peer-deps
npm run build
```

```json
{
  "mcpServers": {
    "estagionauta": {
      "command": "node",
      "args": ["/absolute/path/to/estagionauta-mcp/dist/index.js"]
    }
  }
}
```

### Authentication

Four tools need your Estagionauta access token (a Supabase JWT). Copy it from the account settings page on the site. Send it with the connection instead of pasting it in the chat:

- Remote: add `--header "Authorization: Bearer <TOKEN>"` to the `claude mcp add` command.
- Local: set `ESTAGIONAUTA_TOKEN` in the server's `env`.

The `token` argument of each tool also works. The token expires after about an hour. OAuth login is planned, see [docs/OAUTH_PLAN.md](docs/OAUTH_PLAN.md).

## Stack

TypeScript, the official MCP SDK, Zod, the `agents` package for the Worker transport, Wrangler and Vitest. Design and decisions: [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md).

## Development

```bash
npm run build       # compile TypeScript
npm test            # Vitest, API mocked
npm run inspector   # try the stdio server in MCP Inspector
npx wrangler dev    # run the Worker locally, endpoint at /mcp
npm run deploy      # needs wrangler login
```

| Variable | Default | Description |
|---|---|---|
| `ESTAGIONAUTA_API_URL` | `https://estagionauta-api.onrender.com` | Base URL of the Estagionauta API |
| `ESTAGIONAUTA_TOKEN` | none | Token used by the stdio server |

## Status and next steps

The remote server is online and deployed by GitHub Actions on pushes to `main`. All tools except `calculate_recess` depend on the Estagionauta API, which runs on a free plan and can take tens of seconds to answer after a period of inactivity.

1. OAuth login.
2. Upgrade `agents` and Zod, and drop `--legacy-peer-deps`.
3. Replace `any` in the Worker and in error handling.
4. Decide whether to publish on npm.

## License

MIT, see [LICENSE](LICENSE).

## Author

Paul Pessoa: [GitHub](https://github.com/paulpessoa), [LinkedIn](https://linkedin.com/in/paulmspessoa)
