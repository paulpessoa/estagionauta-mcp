# estagionauta-mcp

[English version](README.md)

[![Licença: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Servidor Model Context Protocol do [Estagionauta](https://estagionauta.com.br), aplicação web para estudantes brasileiros que procuram estágio. Permite que um assistente como Claude ou Cursor calcule o recesso do estágio, procure agências e, com o token do usuário, consulte créditos e candidaturas.

Endpoint remoto (Streamable HTTP, Cloudflare Workers): `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp`

## Telas

Ao abrir o Worker no navegador aparece uma página com a URL de conexão.

| Desktop | Celular |
|---|---|
| ![Página do Worker no desktop](docs/screenshots/worker-home-desktop.png) | <img src="docs/screenshots/worker-home-mobile.png" alt="Página do Worker no celular" width="260"> |

## Ferramentas

Sete ferramentas, sem resources nem prompts.

| Ferramenta | O que faz | Parâmetros principais | Token |
|---|---|---|---|
| `calculate_recess` | Dias de recesso e valor proporcional pela Lei 11.788/2008. Roda no próprio servidor, sem chamar a API. | `startDate`, `endDate?`, `salary` | Não |
| `search_agencies` | Busca agências de estágio aprovadas. | `query?`, `state?`, `city?`, `agencyType?` | Não |
| `get_agency_details` | Detalhes e avaliações de uma agência. | `agencyId` | Não |
| `check_credits` | Saldo, plano e, se pedido, transações. | `token?`, `includeHistory?` | Sim |
| `redeem_coupon` | Resgata um cupom. Altera a conta. | `code`, `token?` | Sim |
| `check_candidatures` | Lista as candidaturas do quadro. | `token?`, `status?` | Sim |
| `candidatura_stats` | Métricas do quadro. | `token?` | Sim |

## Como conectar

### Remoto

```bash
claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp
```

Cursor (`~/.cursor/mcp.json`) e outros clientes que aceitam URL:

```json
{
  "mcpServers": {
    "estagionauta": {
      "url": "https://estagionauta-mcp.paulmspessoa.workers.dev/mcp"
    }
  }
}
```

Clientes sem suporte a URL podem usar a ponte `npx -y mcp-remote <endpoint>`.

### Local (stdio)

O pacote não está publicado no npm, então é preciso compilar a partir do código:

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
      "args": ["/caminho/absoluto/estagionauta-mcp/dist/index.js"]
    }
  }
}
```

### Autenticação

Quatro ferramentas exigem o token de acesso do Estagionauta (um JWT do Supabase), copiado na página de configurações da conta no site. Prefira enviá-lo na conexão em vez de colar no chat:

- Remoto: acrescente `--header "Authorization: Bearer <TOKEN>"` ao comando `claude mcp add`.
- Local: defina `ESTAGIONAUTA_TOKEN` no `env` do servidor.

O argumento `token` de cada ferramenta também funciona. O token expira em cerca de uma hora. O login por OAuth está planejado, ver [docs/OAUTH_PLAN.md](docs/OAUTH_PLAN.md).

## Stack

TypeScript, SDK oficial do MCP, Zod, pacote `agents` para o transporte no Worker, Wrangler e Vitest. Desenho e decisões (em inglês): [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md).

## Desenvolvimento

```bash
npm run build       # compila o TypeScript
npm test            # Vitest, com a API simulada
npm run inspector   # testa o servidor stdio no MCP Inspector
npx wrangler dev    # roda o Worker local, endpoint em /mcp
npm run deploy      # exige wrangler login
```

| Variável | Padrão | Descrição |
|---|---|---|
| `ESTAGIONAUTA_API_URL` | `https://estagionauta-api.onrender.com` | URL base da API do Estagionauta |
| `ESTAGIONAUTA_TOKEN` | nenhum | Token usado pelo servidor stdio |

## Estado e próximos passos

O servidor remoto está no ar e é publicado pelo GitHub Actions a cada push na `main`. Todas as ferramentas, menos `calculate_recess`, dependem da API do Estagionauta, que roda em plano gratuito e pode demorar dezenas de segundos depois de um tempo parada.

1. Login por OAuth.
2. Atualizar `agents` e Zod e remover o `--legacy-peer-deps`.
3. Trocar os `any` no Worker e no tratamento de erro.
4. Decidir se o pacote vai para o npm.

## Licença

MIT, ver [LICENSE](LICENSE).

## Autor

Paul Pessoa: [GitHub](https://github.com/paulpessoa), [LinkedIn](https://linkedin.com/in/paulmspessoa)
