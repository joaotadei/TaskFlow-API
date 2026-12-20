# TaskFlow API

[![CI](https://github.com/joaotadei/TaskFlow-API/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/joaotadei/TaskFlow-API/actions/workflows/ci.yml)
[![CodeQL](https://github.com/joaotadei/TaskFlow-API/actions/workflows/codeql.yml/badge.svg?branch=master)](https://github.com/joaotadei/TaskFlow-API/actions/workflows/codeql.yml)
[![Secret scanning](https://github.com/joaotadei/TaskFlow-API/actions/workflows/secret-scanning.yml/badge.svg?branch=master)](https://github.com/joaotadei/TaskFlow-API/actions/workflows/secret-scanning.yml)

API REST para gerenciamento de tarefas (itens a fazer), com autenticação JWT e controle de acesso por perfil (usuário comum e administrador).

O projeto está em transição para o **secure-dotnet-api**: uma revisão de segurança do TaskFlow original, guiada pelo [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/). Cada achado do código original vira um controle, um arquivo onde ele está implementado e um teste que prova que funciona. A seção [Segurança: antes e depois](#segurança-antes-e-depois) mostra o andamento.

## Arquitetura

```mermaid
flowchart LR
    C[Cliente / Swagger UI] -- "HTTP + JWT Bearer" --> API
    subgraph Docker Compose
        API["API<br/>ASP.NET Core 10"] -- "EF Core 10" --> DB[("SQL Server 2022")]
    end
    ENV[".env / user-secrets"] -. "segredos" .-> API
```

| Camada    | Projeto        | Responsabilidade                                                       |
|-----------|----------------|------------------------------------------------------------------------|
| Entrada   | `src/API`      | Controllers, autenticação JWT, autorização por perfil, Swagger         |
| Domínio   | `src/Dominio`  | Entidades (`User`, `ToDoItem`, `Log`) e DTOs                           |
| Dados     | `src/Infra`    | `DbContext` e migrations do EF Core                                    |
| Testes    | `src/Tests`    | Testes automatizados (xUnit)                                           |

Na inicialização, a API lê os segredos da configuração (`.env` no Docker, user-secrets no desenvolvimento local), aplica as migrations quando `Database:ApplyMigrations` está ligado e expõe os endpoints. A API não sobe sem a chave JWT configurada.

## Tecnologias

- .NET 10 (LTS) / ASP.NET Core Web API
- Entity Framework Core 10 + SQL Server 2022
- Autenticação JWT Bearer
- Swagger (Swashbuckle)
- xUnit
- Docker / Docker Compose
- GitHub Actions, CodeQL, Dependabot e Gitleaks

## Como executar com Docker (recomendado)

Pré-requisito: [Docker](https://www.docker.com/) com Docker Compose.

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/joaotadei/TaskFlow-API.git
   cd TaskFlow-API
   ```

2. Crie o arquivo `.env` a partir do modelo e defina seus próprios valores:

   ```bash
   cp .env.example .env
   ```

   | Variável         | Descrição                                                                 |
   |------------------|---------------------------------------------------------------------------|
   | `SA_PASSWORD`    | Senha do usuário `sa` do SQL Server (maiúscula, minúscula, número e símbolo, mínimo 8 caracteres) |
   | `JWT_SECRET_KEY` | Chave de assinatura dos tokens JWT (mínimo 32 caracteres)                 |

3. Suba os containers:

   ```bash
   docker compose up -d --build
   ```

   O banco é criado e as migrations são aplicadas automaticamente na inicialização da API.

4. Acesse o Swagger em **http://localhost:8080/swagger**.

| Serviço    | Endereço                                   |
|------------|--------------------------------------------|
| API        | http://localhost:8080                      |
| SQL Server | `localhost,14330` (usuário `sa`, senha do `.env`) |

Para parar: `docker compose down`. Para parar e apagar os dados do banco: `docker compose down -v`.

## Como executar localmente (sem Docker para a API)

Pré-requisito: [SDK do .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0). No Visual Studio, é necessária a versão 2026 ou superior.

1. Suba apenas o banco com Docker (ou use uma instância própria de SQL Server):

   ```bash
   docker compose up -d mssql-server
   ```

2. Configure os segredos com [user-secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets), que ficam fora do repositório:

   ```bash
   dotnet user-secrets set "Jwt:SecretKey" "<sua-chave-de-32-caracteres-ou-mais>" --project src/API
   dotnet user-secrets set "ConnectionStrings:db" "Server=localhost,14330;Database=taskFlow;User Id=sa;Password=<SA_PASSWORD>;TrustServerCertificate=True" --project src/API
   dotnet user-secrets set "Database:ApplyMigrations" "true" --project src/API
   ```

3. Execute a API:

   ```bash
   dotnet run --project src/API
   ```

   O Swagger fica disponível em https://localhost:5001/swagger.

## Autenticação

1. Crie uma conta em `POST /conta` ou use o administrador padrão, criado automaticamente pela API:

   - E-mail: `admin@admin.com`
   - Senha: `123456`

   > Essa conta existe só para demonstração e será removida na migração para OIDC (veja a tabela abaixo).

2. Faça login em `POST /login` e copie o `token` retornado.
3. No Swagger, clique em **Authorize** e cole o token.

## Endpoints

Usuário: perfil `StandardUser` (contas criadas em `/conta`). Admin: perfil `Admin`.

| Método | Rota                                                    | Descrição                                   | Perfil      |
|--------|---------------------------------------------------------|---------------------------------------------|-------------|
| POST   | `/conta`                                                | Criar um usuário                            | Público     |
| POST   | `/login`                                                | Efetuar login e obter o token               | Público     |
| GET    | `/itensAfazer`                                          | Listar os itens do usuário logado           | Usuário     |
| POST   | `/itensAfazer`                                          | Criar um item                               | Usuário     |
| PATCH  | `/itensAfazer`                                          | Atualizar descrição e data de vencimento    | Usuário     |
| PATCH  | `/itensAfazer/concluir/{id}`                            | Concluir um item                            | Usuário     |
| DELETE | `/itensAfazer/{id}`                                     | Deletar um item                             | Admin       |
| GET    | `/itensAfazer/listarTodos/{page}`                       | Listar os itens de todos os usuários        | Admin       |
| GET    | `/itensAfazer/buscarItensAtrasadosPorDescricaoOuData/{filtro}` | Buscar itens atrasados por descrição ou data | Admin |

## Segurança: antes e depois

Achados da revisão do código original do TaskFlow e o controle aplicado a cada um. A classificação segue o OWASP API Security Top 10 (2023).

### Mitigados

| Achado no TaskFlow original | OWASP | Controle aplicado | Onde |
|---|---|---|---|
| .NET 6 fora de suporte desde nov/2024, com pacotes de 2021–2022 | API8 | Migração para .NET 10 LTS e pacotes atualizados; `Microsoft.Bcl.Cryptography` fixado para corrigir o GHSA-jhxf-6qff-p2jg; `dotnet list package --vulnerable` sem achados | `src/*/*.csproj` |
| Chave de assinatura do JWT fixa no código e publicada no GitHub | API8 | Chave lida da configuração (`Jwt:SecretKey`); a API não sobe sem uma chave de 32 caracteres ou mais; a chave antiga foi considerada comprometida e substituída | [`Program.cs`](src/API/Program.cs), [`TokenService.cs`](src/API/Services/TokenService.cs) |
| Connection string com senha no `appsettings.Staging.json` | API8 | Senhas só no `.env` (fora do git) ou em user-secrets; [`.env.example`](.env.example) como modelo | [`docker-compose.yml`](docker-compose.yml), [`.gitignore`](.gitignore) |
| `DocumentationFile` com caminho absoluto de outra máquina | — | `GenerateDocumentationFile` | [`API.csproj`](src/API/API.csproj) |
| Sem CI: build e testes só rodavam na máquina de quem desenvolve | — | GitHub Actions em todo push e PR, com permissões mínimas (`contents: read`) e actions fixadas por SHA; SDK fixado no `global.json` | [`ci.yml`](.github/workflows/ci.yml), [`global.json`](global.json) |
| Pacotes vulneráveis só eram descobertos manualmente | API8 | O CI falha se houver pacote NuGet vulnerável, direto ou transitivo; Dependabot semanal para NuGet, SDK, actions e imagens Docker; dependency review bloqueia PRs que adicionam dependências vulneráveis | [`ci.yml`](.github/workflows/ci.yml), [`dependabot.yml`](.github/dependabot.yml), [`dependency-review.yml`](.github/workflows/dependency-review.yml) |
| Nenhuma análise estática de segurança | — | CodeQL com as consultas `security-extended` para C# e para os próprios workflows, em todo push, PR e semanalmente | [`codeql.yml`](.github/workflows/codeql.yml) |
| Chave JWT no histórico do git, sem nada que impedisse um novo vazamento | API8 | Gitleaks em todo push e PR, varrendo o histórico inteiro; o único achado (a chave antiga, já substituída) fica documentado no `.gitleaksignore` | [`secret-scanning.yml`](.github/workflows/secret-scanning.yml), [`.gitleaksignore`](.gitleaksignore) |

### Próximos passos

| Achado no TaskFlow original | OWASP | Controle planejado |
|---|---|---|
| Senha guardada em texto puro e comparada direto na consulta | API2 | Delegar a autenticação a um provedor OIDC (Keycloak) e remover o login próprio |
| Admin padrão `admin@admin.com` / `123456` criado a cada requisição | API2 | Remover; usuários de teste só no provedor de identidade |
| Token validado sem issuer, audience nem restrição de algoritmo | API2 | Validar issuer, audience, assinatura e lifetime; aceitar só RS256 |
| `POST /conta` devolve a senha na resposta e diz quando o e-mail já existe | API3 · API2 | DTOs de saída sem entidades; resposta que não permite enumerar usuários |
| Respostas expõem entidades: `ToDoItemDto` devolve a entidade `Log` e o login devolve o `User` inteiro, com os itens | API3 | DTOs de saída enxutos |
| `ex.Message` devolvido ao cliente em todos os erros | API8 | `ProblemDetails` e tratamento global de exceções |
| Sem limite de tentativas no login nem nas demais rotas | API4 | Rate limiting nativo do ASP.NET Core, com resposta 429 |
| Sem headers de segurança; `AllowedHosts: "*"`; sem política de CORS | API8 | HSTS, CSP, `nosniff`, hosts e origens explícitos |
| Swagger exposto em todos os ambientes | API9 | Swagger só em Development |
| Entrada validada só com `[Required]`; data de vencimento aceita o passado | API4 · API8 | FluentValidation em todos os DTOs de entrada |
| Sem testes de autorização nem de segurança | API1 · API5 | Testes de integração para BOLA/IDOR, 401, 403 e 429 |
| Sem teste dinâmico da API rodando | — | OWASP ZAP no CI, escaneando a partir do OpenAPI |

## Testes

```bash
dotnet test
```

## Migrations

As migrations ficam no projeto `Infra`. Para criar uma nova:

```bash
dotnet tool restore --tool-manifest src/API/.config/dotnet-tools.json
dotnet ef migrations add <NomeDaMigration> --project src/Infra --startup-project src/API
```
