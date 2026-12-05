[English](architecture.md) | **Português**

# Arquitetura

O `estagionauta-mcp` é um servidor Model Context Protocol sem estado. Ele expõe 7 tools para clientes de IA e transforma cada chamada de tool em requisições HTTP para a API do Estagionauta. Não tem banco de dados, não tem interface (fora uma pequena página de status que o Worker mostra no navegador) e não guarda estado.

Fontes deste documento: `src/index.ts`, `src/worker.ts`, `src/server.ts`, `src/lib/api-client.ts`, `src/tools/*.ts`, `test/tools.test.ts`, `wrangler.toml` e `.github/workflows/*.yml`.

## 1. Contexto do sistema

```mermaid
flowchart TD
    subgraph Clients["Clientes MCP"]
        Remote["Claude Code, Claude Desktop, Cursor (URL remota)"]
        Local["Claude Desktop, Cursor, Gemini CLI (npx, stdio)"]
        Browser["Navegador"]
    end

    subgraph ThisRepo["estagionauta-mcp (este repo)"]
        Worker["src/worker.ts - Cloudflare Worker"]
        Status["Página de status em HTML inline"]
        Stdio["src/index.ts - entrada stdio"]
        Factory["createServer(authToken) - src/server.ts"]
        Recess["calculate_recess (cálculo local)"]
        Public["search_agencies, get_agency_details"]
        Private["check_credits, redeem_coupon, check_candidatures, candidatura_stats"]
        ApiClient["api-client.ts: apiGet, apiPost, requireToken"]
    end

    subgraph External["Plataforma Estagionauta (outros repos)"]
        API["API do Estagionauta"]
        Auth["Supabase Auth (emite o JWT)"]
        DB[("Supabase PostgreSQL")]
    end

    Remote -->|"POST /mcp, Authorization: Bearer opcional"| Worker
    Browser -->|"GET sem text/event-stream"| Worker
    Worker --> Status
    Local -->|"stdio, ESTAGIONAUTA_TOKEN opcional"| Stdio
    Worker -->|"servidor novo por requisição"| Factory
    Stdio -->|"um servidor por processo"| Factory
    Factory --> Recess
    Factory --> Public
    Factory --> Private
    Public --> ApiClient
    Private --> ApiClient
    ApiClient -->|"HTTPS JSON, JWT Bearer quando precisa"| API
    API --> Auth
    API --> DB
```

| Componente | Arquivo | Responsabilidade |
|:-----------|:--------|:-----------------|
| Entrada stdio | `src/index.ts` | `bin` do npm. Cria um servidor com `ESTAGIONAUTA_TOKEN` e conecta ao `StdioServerTransport` |
| Entrada do Worker | `src/worker.ts` | Mostra a página de status para `GET` comum. Para tráfego MCP, lê o token Bearer, cria um servidor novo e delega ao `createMcpHandler` de `agents/mcp` |
| Fábrica do servidor | `src/server.ts` | Monta o `McpServer` e registra as 7 tools, passando o token da conexão para as autenticadas |
| Tools | `src/tools/*.ts` | Schema Zod de entrada, chamada à API (ou cálculo local), formatação da resposta, tratamento de erro |
| Cliente da API | `src/lib/api-client.ts` | Resolve a URL base da API, adiciona `Authorization`, lança erro em resposta não 2xx com status e corpo |
| API do Estagionauta | externa | Valida o JWT, aplica regras de negócio, lê e grava no Supabase |

Endpoints da API usados pelas tools:

| Tool | Método e caminho | Auth |
|:-----|:-----------------|:-----|
| `search_agencies` | `GET /api/agencies?query&state&city&agencyType` | Não |
| `get_agency_details` | `GET /api/agencies/:id` | Não |
| `check_credits` | `GET /api/credits`, mais `GET /api/credits/transactions` quando `includeHistory` é true | Bearer |
| `redeem_coupon` | `POST /api/credits/redeem` com `{ code }` | Bearer |
| `check_candidatures` | `GET /api/kanban` | Bearer |
| `candidatura_stats` | `GET /api/kanban` | Bearer |
| `calculate_recess` | nenhum | Não |

## 2. Sequência principal: um cliente MCP chama uma tool no Worker remoto

Este é o fluxo técnico central. Mostra como o token enviado uma vez pelo cliente (header) chega a uma tool autenticada e como os erros da API voltam para o modelo.

```mermaid
sequenceDiagram
    autonumber
    actor User as Estudante
    participant Client as Cliente MCP (Claude ou Cursor)
    participant Worker as Cloudflare Worker (src/worker.ts)
    participant Handler as createMcpHandler (agents/mcp)
    participant Server as McpServer (createServer)
    participant Tool as handler de check_credits
    participant ApiClient as api-client.ts
    participant API as API do Estagionauta
    participant DB as Supabase

    User->>Client: Quantos créditos eu ainda tenho?
    Note over Client,Worker: O cliente foi configurado com a URL /mcp e um header Authorization Bearer
    Client->>Worker: POST /mcp tools/call check_credits (Authorization: Bearer JWT)
    Worker->>Worker: Não é um GET comum de navegador, então trata como MCP
    Worker->>Worker: Extrai o token do header Authorization
    Worker->>Server: createServer(authToken) - instância nova para esta requisição
    Worker->>Handler: createMcpHandler(server)(request, env, ctx)
    Handler->>Server: JSON-RPC tools/call
    Server->>Server: Valida os argumentos com o schema Zod
    Server->>Tool: executa o handler (sem argumento token)
    Tool->>Tool: requireToken(argToken, connectionToken)
    Tool->>ApiClient: apiGet /api/credits com o JWT
    ApiClient->>API: GET /api/credits (Authorization: Bearer JWT)
    API->>DB: Valida o JWT e lê o saldo do usuário
    DB-->>API: linha
    alt 2xx
        API-->>ApiClient: credits, totais, subscription_status
        ApiClient-->>Tool: JSON parseado
        Tool-->>Server: content text = JSON com o saldo (e histórico, se pedido)
    else não 2xx, por exemplo JWT expirado
        API-->>ApiClient: 401 com corpo de erro
        ApiClient-->>Tool: lança Error com status e corpo
        Tool-->>Server: isError true, mensagem pede para conferir o token
    end
    Server-->>Handler: resultado JSON-RPC
    Handler-->>Client: resposta HTTP
    Client-->>User: Resposta escrita pelo modelo a partir do resultado da tool
```

### A mesma chamada via stdio

```mermaid
sequenceDiagram
    autonumber
    participant Client as Cliente MCP (Claude Desktop, Cursor)
    participant Proc as node dist/index.js (npx)
    participant Server as McpServer
    participant API as API do Estagionauta

    Client->>Proc: inicia o processo com env ESTAGIONAUTA_TOKEN (opcional)
    Proc->>Server: createServer(process.env.ESTAGIONAUTA_TOKEN)
    Proc->>Server: connect(StdioServerTransport)
    Client->>Server: initialize, tools/list pelo stdin
    Server-->>Client: 7 tools com JSON Schemas
    Client->>Server: tools/call check_candidatures com status interview
    Server->>API: GET /api/kanban (token Bearer do argumento ou do env)
    API-->>Server: lista de candidaturas
    Server->>Server: filtra por status e reduz aos campos principais
    Server-->>Client: content text = JSON com count e applications
```

### Autenticação hoje (OAuth ainda não implementado)

Ainda não há fluxo OAuth no código. O servidor nunca emite nem valida tokens: ele só repassa um access token do Supabase para a API, que faz a validação. O token pode vir de três lugares, resolvidos por `requireToken(argToken, connectionToken)` em `src/lib/api-client.ts`:

1. Argumento `token` da chamada da tool (tem prioridade)
2. Token da conexão: header `Authorization: Bearer` no Worker ou `ESTAGIONAUTA_TOKEN` no stdio
3. Nenhum dos dois: a tool retorna `isError: true` com "Missing authentication token" e não faz chamada HTTP

O desenho planejado para OAuth 2.1 (Supabase como servidor OAuth, ou `@cloudflare/workers-oauth-provider` no Worker) está em [OAUTH_PLAN.md](OAUTH_PLAN.md).

## 3. Principais fluxos de usuário

### 3.1 Calcular o recesso do estágio (sem API, sem login)

```mermaid
flowchart TD
    A["Estudante pergunta: quantos dias de recesso eu tenho?"] --> B["Modelo chama calculate_recess com startDate, endDate, salary"]
    B --> C{"Zod: salary é número positivo?"}
    C -->|"não"| X["SDK retorna erro de validação"]
    C -->|"sim"| D{"Datas válidas?"}
    D -->|"não"| E["Texto: data inicial ou final inválida"]
    D -->|"sim"| F["Dias entre as datas em UTC, endDate padrão é hoje"]
    F --> G["Meses = dias / 30, sobra de 15 dias ou mais conta como mês"]
    G --> H["Dias de recesso = floor(meses / 12 x 30)"]
    H --> I["Valor = dias de recesso x bolsa / 30"]
    I --> J["JSON com meses, dias, recesso, valor, fórmula e referência da lei"]
```

### 3.2 Encontrar uma agência de estágio

```mermaid
flowchart TD
    A["Estudante pede agências de um estado ou cidade"] --> B["search_agencies com query, state, city, agencyType"]
    B --> C["GET /api/agencies só com os filtros preenchidos"]
    C --> D{"success e agencies presentes?"}
    D -->|"não"| E["Texto: nenhuma agência encontrada"]
    D -->|"sim"| F["Lista com id, nome, cidade, estado, nota, contatos"]
    F --> G["Modelo escolhe o id de uma agência"]
    G --> H["get_agency_details com agencyId"]
    H --> I["GET /api/agencies/:id"]
    I --> J["Perfil da agência, bloco de contato e avaliações de estudantes"]
```

### 3.3 Chamada de tool autenticada (créditos, cupom, candidaturas)

```mermaid
flowchart TD
    A["Modelo chama uma tool autenticada"] --> B{"Tem argumento token?"}
    B -->|"sim"| D["Usa o argumento"]
    B -->|"não"| C{"Tem token da conexão?"}
    C -->|"sim"| D2["Usa o token do header (Worker) ou ESTAGIONAUTA_TOKEN (stdio)"]
    C -->|"não"| E["isError: Missing authentication token, sem chamada HTTP"]
    D --> F["Chama a API com Authorization: Bearer"]
    D2 --> F
    F --> G{"Resposta ok?"}
    G -->|"sim"| H["Formata o JSON e devolve como texto"]
    G -->|"não"| I["isError com status e corpo, mais dica para conferir token ou cupom"]
```

### 3.4 Estatísticas das candidaturas no Kanban

```mermaid
flowchart TD
    A["Estudante pergunta como está a busca por estágio"] --> B["candidatura_stats"]
    B --> C["GET /api/kanban (todas as candidaturas do usuário)"]
    C --> D{"Existe alguma candidatura?"}
    D -->|"não"| E["Texto: adicione candidaturas ao Kanban primeiro"]
    D -->|"sim"| F["Contagem por status (10 status conhecidos)"]
    F --> G["Converte salários em texto BRL e calcula a média"]
    G --> H["Ativas = total - contratadas - rejeitadas"]
    H --> I["Taxas: candidatura para entrevista, entrevista para oferta, taxa de sucesso"]
    I --> J["JSON de métricas devolvido ao modelo"]
```

## 4. Formato dos dados

O servidor não tem schema nem migrations próprios. O diagrama mostra os tipos de resposta da API declarados em `src/tools/*.ts` (nomes de campo como a API devolve). `USER` é implícito: é identificado pelo JWT e nunca aparece como campo.

```mermaid
erDiagram
    AGENCY ||--o{ REVIEW : "tem aprovadas"
    USER ||--o{ APPLICATION : "acompanha no Kanban"
    USER ||--|| CREDIT_BALANCE : "tem"
    USER ||--o{ TRANSACTION : "tem"

    AGENCY {
        string id PK "UUID"
        string name
        string description "nullable"
        string agency_type "faculdade, consultoria, agencia_privada, orgao_publico, instituto, fundacao, outro"
        string city "nullable"
        string state "nullable, UF como PE ou SP"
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
        string jwt "access token do Supabase, não é guardado por este servidor"
    }
    APPLICATION {
        string id PK
        string company
        string position
        string status "ver lista abaixo"
        string appliedDate
        string salary "nullable, texto em BRL como R$ 1.500,00"
        string location
        number progress "percentual"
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

Status de candidatura aceitos por `check_candidatures` e contados por `candidatura_stats`: `interested`, `applied`, `test`, `group_dynamics`, `interview`, `cultural_fit`, `resource`, `offer`, `hired`, `rejected`. São colunas do Kanban, não uma máquina de estados: este servidor não controla as transições entre eles, por isso não há diagrama de estados.

## 5. Build, testes e deploy

```mermaid
flowchart LR
    PR["Pull request para main"] --> CI["ci.yml: npm ci, build, test"]
    Push["Push na main"] --> Deploy["deploy.yml: npm ci, build, test"]
    Deploy --> Wrangler["wrangler-action deploy (secret CLOUDFLARE_API_TOKEN)"]
    Wrangler --> CF["Worker estagionauta-mcp no workers.dev"]
    Dev["Máquina do desenvolvedor"] -->|"npm run deploy"| CF
```

Os testes (`test/tools.test.ts`, 8 casos) conectam um `McpServer` real a um `Client` do SDK via `InMemoryTransport.createLinkedPair()` e substituem o `fetch` global. Cobrem: registro das tools, cálculo do recesso e datas inválidas, repasse dos filtros como query params, header Bearer, `isError` em falha da API, uso do token da conexão e erro sem token. A entrada do Worker (`src/worker.ts`) não tem testes.

## 6. Principais decisões técnicas e trade-offs

- **Uma fábrica de servidor, dois transportes.** `createServer(authToken?)` em `src/server.ts` é o único lugar onde as tools são registradas. `src/index.ts` (stdio) e `src/worker.ts` (HTTP) são adaptadores finos. Trade-off: as duas entradas obtêm o token de jeitos diferentes (variável de ambiente vs header), então o comportamento precisa ser mantido alinhado por convenção, e só a parte compartilhada é testada.
- **`McpServer` novo a cada requisição HTTP.** O comentário no Worker explica que o SDK não permite conectar um servidor já conectado a outro transporte, e reaproveitar um singleton causava o erro 1101 da Cloudflare. Criar o servidor por requisição também deixa o token da conexão restrito à requisição, sem estado compartilhado. Trade-off: o registro das tools roda em toda requisição (barato com 7 tools) e não há sessão no servidor.
- **O servidor MCP nunca acessa o banco.** Todo dado passa pela API do Estagionauta, que já cuida de autenticação e validação. Trade-off: um salto de rede a mais e dependência da API estar no ar e do formato das respostas, que são redeclarados como interfaces TypeScript em cada tool em vez de compartilhados.
- **Prioridade do token: argumento, depois conexão.** `requireToken` permite que a mesma tool funcione com clientes que só mandam argumentos e com clientes que mandam header ou variável de ambiente. Trade-off: quando o token vai como argumento, ele passa pelo contexto do modelo, por isso o README recomenda header ou variável de ambiente. Os tokens expiram em cerca de uma hora e não há renovação até o OAuth sair.
- **Erros como resultado da tool, não como exceção.** Os handlers capturam erros e retornam `isError: true` com mensagem legível, para o modelo conseguir explicar a falha ao usuário. O `api-client.ts` inclui o status HTTP e o corpo na mensagem. Trade-off: o corpo cru da API pode chegar ao modelo. A `calculate_recess` devolve as mensagens de data inválida sem `isError`.
- **Recesso calculado localmente.** `calculate_recess` não faz I/O, então é rápida, testável e funciona sem login. Trade-off: aproxima meses como 30 dias (sobra de 15 dias ou mais conta como mês cheio) e arredonda os dias de recesso para baixo, o que é uma simplificação da lei, não um cálculo jurídico.
- **Estatísticas calculadas na camada MCP.** `candidatura_stats` baixa a lista inteira do Kanban e calcula contagens, médias e taxas de conversão em TypeScript, incluindo um parser heurístico para salários em texto BRL. Trade-off: não precisou de endpoint novo na API, mas toda chamada transfere a lista completa e o parser depende de texto livre.
- **Resolução da URL da API com fallbacks.** `getApiUrl()` tenta `process.env`, depois `globalThis`, depois um valor fixo, com `try/catch` para funcionar tanto no Node quanto no Workers. Trade-off: o padrão no código e no `wrangler.toml` (`onrender.com`) é diferente do `.env.example` (Cloud Run), então é fácil apontar para o backend errado sem perceber.
- **Página de status dentro do Worker.** `GET` comum de navegador (sem `text/event-stream` no `Accept`) recebe uma página HTML inline, então abrir a URL mostra algo útil. Trade-off: cerca de 110 linhas de HTML e CSS ficam numa template string em `src/worker.ts`.
