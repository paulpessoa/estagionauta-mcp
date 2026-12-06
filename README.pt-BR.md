[English](README.md) | **Português**

# 🎓 estagionauta-mcp

> Servidor MCP do [Estagionauta](https://estagionauta.com.br): permite que assistentes de IA calculem o recesso do estágio, encontrem agências integradoras e leiam o seu quadro de candidaturas, para estudantes brasileiros em busca do primeiro estágio.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3.x-3E67B1?logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)

Conecte o seu assistente de IA (Claude, Gemini, Cursor, Windsurf ou qualquer cliente compatível com MCP) ao **Estagionauta**, uma plataforma que ajuda estudantes brasileiros a conseguir o primeiro estágio.

Dá para conectar **remotamente** (hospedado no Cloudflare Workers, transporte Streamable HTTP, sem instalar nada) ou **localmente** (stdio compilado a partir do código).

**Endpoint remoto:** `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp` (aberto no navegador, mostra uma página de status com a URL de conexão).
**Produto principal:** [estagionauta.com.br](https://estagionauta.com.br)

## Telas

| Desktop | Celular |
|---|---|
| ![Página do Worker no desktop](docs/screenshots/worker-home-desktop.png) | <img src="docs/screenshots/worker-home-mobile.png" alt="Página do Worker no celular" width="260"> |

## Sobre / Problema

O estágio no Brasil tem lei própria (Lei nº 11.788/2008), costuma passar por agências integradoras (CIEE, NUBE, IEL e outras), e o estudante geralmente acompanha várias candidaturas ao mesmo tempo. O Estagionauta já resolve isso na web. Este servidor expõe as mesmas capacidades como **tools MCP**, para que o estudante pergunte ao assistente coisas como "quantos dias de recesso eu tenho?" ou "como está minha busca por estágio?" e receba respostas baseadas nos dados reais da sua conta, e não conselhos genéricos.

O servidor é uma camada fina e sem estado: valida as entradas, chama a API do Estagionauta e transforma as respostas em JSON compacto, fácil para o modelo interpretar. Ele nunca acessa o banco de dados diretamente.

## ✨ Funcionalidades

7 tools (sem resources nem prompts). Três são públicas, quatro precisam do seu token do Estagionauta.

| Tool | O que faz | Parâmetros principais | Auth |
|:-----|:----------|:----------------------|:-----|
| `calculate_recess` | Dias de recesso (férias) do estágio e valor proporcional pela Lei nº 11.788/2008. Roda localmente, sem chamar a API. | `startDate`, `endDate?`, `salary` | Não |
| `search_agencies` | Busca agências integradoras aprovadas (CIEE, NUBE, IEL etc.). | `query?`, `state?`, `city?`, `agencyType?` | Não |
| `get_agency_details` | Detalhes e avaliações de estudantes de uma agência (ID vindo de `search_agencies`). | `agencyId` | Não |
| `check_credits` | Saldo de créditos, status da assinatura e, opcionalmente, transações recentes. | `token?`, `includeHistory?` | Sim |
| `redeem_coupon` | Resgata um cupom promocional de créditos. | `code`, `token?` | Sim |
| `check_candidatures` | Lista suas candidaturas do quadro Kanban, com filtro opcional por status. | `token?`, `status?` | Sim |
| `candidatura_stats` | Métricas do seu Kanban: totais, distribuição por status, taxas de conversão, salário médio. | `token?` | Sim |

Outros pontos:

- **Dois transportes, um servidor.** O mesmo `createServer()` é usado pelo binário stdio e pelo Cloudflare Worker.
- **Autenticação flexível.** As tools autenticadas aceitam o token como argumento ou recebem uma vez por conexão (header HTTP `Authorization: Bearer` no Worker, `ESTAGIONAUTA_TOKEN` no stdio).
- **Erros legíveis para o modelo.** Falhas da API voltam como resultado da tool com `isError: true` e uma mensagem clara, sem derrubar a sessão.
- **Validação de entrada** com schemas Zod (datas, salário positivo, enums de tipo de agência e status da candidatura).

> [!NOTE]
> **Autenticação:** as tools que exigem autenticação (`Auth: Sim`) esperam o seu Access Token do Estagionauta (JWT). Para copiá-lo, entre em [estagionauta.com.br](https://estagionauta.com.br), vá em **Configurações da Conta** e clique em "Copiar Token".
>
> Para não colar o token no chat, envie uma vez por conexão, e o argumento `token` passa a ser opcional:
> - **Remoto:** `claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp --header "Authorization: Bearer <TOKEN>"`
> - **Local (stdio):** defina a variável de ambiente `ESTAGIONAUTA_TOKEN` (por exemplo `"env": { "ESTAGIONAUTA_TOKEN": "<TOKEN>" }` no `claude_desktop_config.json`).
>
> O token expira (JWT do Supabase, ~1h). Login via OAuth está no roadmap — veja [docs/OAUTH_PLAN.md](docs/OAUTH_PLAN.md).

## 🚀 Como conectar

### Método A: Remoto (Cloudflare Workers), recomendado

Endpoint: `https://estagionauta-mcp.paulmspessoa.workers.dev/mcp`

#### Claude Code
```bash
claude mcp add --transport http estagionauta-mcp https://estagionauta-mcp.paulmspessoa.workers.dev/mcp
```

#### Claude Desktop
Adicione ao `claude_desktop_config.json` (se a sua versão não aceitar `url` diretamente, use a ponte `npx -y mcp-remote https://estagionauta-mcp.paulmspessoa.workers.dev/mcp`):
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
Adicione ao `~/.cursor/mcp.json` (ou `.cursor/mcp.json` no projeto):
```json
{
  "mcpServers": {
    "estagionauta": {
      "url": "https://estagionauta-mcp.paulmspessoa.workers.dev/mcp"
    }
  }
}
```

### Método B: Execução local (stdio)

O pacote não está publicado no npm, então é preciso compilar a partir do código:

```bash
git clone https://github.com/paulpessoa/estagionauta-mcp.git
cd estagionauta-mcp
npm install --legacy-peer-deps
npm run build
```

Adicione ao `claude_desktop_config.json` (ou equivalente):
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

### 💬 Exemplos de prompts

- *"Calcule meu recesso de estágio. Comecei em 2025-01-15 e minha bolsa é R$1200"*
- *"Busque agências de estágio em Pernambuco"*
- *"Mostre os detalhes e as avaliações da agência CIEE"*
- *"Quais agências de consultoria existem em São Paulo?"*
- *"Quantos dias de férias eu tenho depois de 8 meses de estágio?"*

### 🌐 Clientes compatíveis

Funciona com qualquer cliente de IA que suporte o [Model Context Protocol](https://modelcontextprotocol.io): Claude Desktop e Claude Code, Gemini CLI e Agent Dev Kit, Cursor, Windsurf, Cline, Continue, Zed, Cherry Studio, LibreChat e outros.

## Stack

| Camada | Tecnologia | Por quê |
|:-------|:-----------|:--------|
| Linguagem | TypeScript 5 (strict, ES2022, módulos Node16) | Respostas da API e handlers tipados, compilados para ESM puro |
| MCP | `@modelcontextprotocol/sdk` | SDK oficial: `McpServer`, transporte stdio e transporte em memória para os testes |
| Validação | Zod 3 | Schemas de entrada das tools, que o SDK converte em JSON Schema para o cliente |
| Hospedagem remota | Cloudflare Workers + `agents` (`createMcpHandler`) | Endpoint HTTP serverless, sem servidor para manter, deploy com Wrangler |
| Runtime local | Node.js 22 (stdio, entrada `bin`) | Permite rodar localmente via stdio |
| Backend (externo) | API do Estagionauta, Supabase (PostgreSQL + Auth) | Guarda dados, autenticação e regras de negócio. Este repo só chama a API por HTTP |
| Testes | Vitest | Testes rápidos que sobem o servidor real com um cliente MCP em memória e `fetch` mockado |
| CI/CD | GitHub Actions + `cloudflare/wrangler-action` | Build e testes em PRs. Build, testes e deploy no push para `main` |

## Arquitetura

```mermaid
flowchart LR
    Client["Cliente MCP (Claude, Cursor, Gemini CLI)"]
    Stdio["src/index.ts (stdio)"]
    Worker["src/worker.ts (Cloudflare Worker, /mcp)"]
    Server["createServer() em src/server.ts"]
    Tools["7 tools em src/tools"]
    ApiClient["src/lib/api-client.ts"]
    API["API do Estagionauta"]
    DB[("Supabase PostgreSQL")]

    Client -->|"stdio"| Stdio
    Client -->|"HTTP + token Bearer opcional"| Worker
    Stdio --> Server
    Worker --> Server
    Server --> Tools
    Tools -->|"6 de 7 tools"| ApiClient
    ApiClient -->|"fetch, JWT Bearer"| API
    API --> DB
```

`calculate_recess` é calculada dentro do próprio servidor. Todas as outras tools passam por `src/lib/api-client.ts`. O Worker cria um `McpServer` novo a cada requisição e repassa o token do header `Authorization: Bearer` para as tools autenticadas.

Mais diagramas (sequência de chamada de tool, fluxos de usuário, formatos de dados, trade-offs) em [docs/architecture.pt-BR.md](docs/architecture.pt-BR.md) e [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md) (em inglês).

## Como rodar

### Pré-requisitos

- Node.js 22 (versão usada no CI) e npm
- Conta na Cloudflare e `wrangler login`, só se quiser fazer deploy do Worker
- Conta no Estagionauta, só para as tools autenticadas

### Instalar, compilar, rodar

```bash
git clone https://github.com/paulpessoa/estagionauta-mcp.git
cd estagionauta-mcp
npm install --legacy-peer-deps   # o CI usa: npm ci --legacy-peer-deps

npm run build                    # compila o TypeScript para dist/
npm start                        # roda o servidor stdio (node dist/index.js)
npm run dev                      # tsc --watch
npm run inspector                # abre o servidor stdio no MCP Inspector
npx wrangler dev                 # roda o Worker localmente (endpoint em /mcp)
npm test                         # roda os testes (Vitest)
npm run deploy                   # deploy no Cloudflare Workers (precisa de wrangler login)
```

### Variáveis de ambiente

| Variável | Onde | Obrigatória | Descrição |
|:---------|:-----|:------------|:----------|
| `ESTAGIONAUTA_API_URL` | stdio: variável do shell. Worker: `[vars]` no `wrangler.toml` | Não | URL base da API do Estagionauta. Padrão no código: `https://estagionauta-api.onrender.com` |
| `ESTAGIONAUTA_TOKEN` | só stdio | Não | Token de acesso do Estagionauta usado quando a chamada da tool não traz `token` |
| `CLOUDFLARE_API_TOKEN` | secret do GitHub Actions | Para o deploy no CI | Usado pelo `wrangler-action` em `.github/workflows/deploy.yml` |

O servidor stdio não carrega arquivos `.env` sozinho: exporte as variáveis no shell ou defina na configuração do seu cliente MCP.

## Estrutura do projeto

```
src/
  index.ts            # entrada stdio
  worker.ts           # entrada do Cloudflare Worker: página de status para navegador, handler MCP em /mcp
  server.ts           # createServer(): monta o McpServer e registra todas as tools
  lib/api-client.ts   # apiGet/apiPost, resolução da URL da API, requireToken()
  tools/              # um arquivo por tool (register<NomeDaTool>(server, authToken?))
test/tools.test.ts    # testes Vitest com cliente MCP em memória e fetch mockado
docs/                 # documentação de arquitetura, system design, capturas de tela e o plano de OAuth
.github/workflows/    # ci.yml (PRs) e deploy.yml (push na main)
wrangler.toml         # configuração do Worker (entrada, compatibility flags, vars)
```

## Documentação

- [Arquitetura](docs/architecture.pt-BR.md) ([English](docs/architecture.md)): componentes, sequência de chamada de tool, fluxos, formatos de dados, decisões técnicas
- [Desenho do sistema](docs/SYSTEM_DESIGN.md) (em inglês): decisões de desenho, limites conhecidos e próximos passos
- [Plano de OAuth](docs/OAUTH_PLAN.md): opções de desenho para login OAuth 2.1, para o servidor poder ser adicionado como conector no claude.ai

## Roadmap

Baseado em [docs/OAUTH_PLAN.md](docs/OAUTH_PLAN.md):

- [ ] Login OAuth 2.1 para clientes MCP (descoberta via `/.well-known/oauth-protected-resource`, registro dinâmico de cliente, PKCE), usando o Supabase como servidor OAuth ou o `@cloudflare/workers-oauth-provider` no Worker
- [ ] Renovação do access token do Supabase (expira em ~1h)
- [ ] Manter funcionando o header legado `Authorization: Bearer` e o argumento `token`, e manter as tools públicas sem login
- [ ] Testes de descoberta, `401` sem token, header legado e repasse do token OAuth
- [ ] Atualizar `agents` e Zod e remover o `--legacy-peer-deps`

## 📄 Licença

MIT, veja [LICENSE](LICENSE).

## 👤 Autor

**Paul Pessoa**, Frontend Engineer. [GitHub](https://github.com/paulpessoa) · [LinkedIn](https://linkedin.com/in/paulmspessoa)

Feito para ajudar estudantes brasileiros a conseguir o primeiro estágio.
