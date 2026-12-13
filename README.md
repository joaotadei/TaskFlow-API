# TaskFlow API

API REST para gerenciamento de tarefas (itens a fazer), com autenticação JWT e controle de acesso por perfil (usuário comum e administrador).

## Tecnologias

- .NET 10 (LTS) / ASP.NET Core Web API
- Entity Framework Core 10 + SQL Server 2022
- Autenticação JWT Bearer
- Swagger (Swashbuckle)
- xUnit
- Docker / Docker Compose

## Estrutura

```
src/
├── API/       Controllers, serviços, configuração e autenticação
├── Dominio/   Entidades e DTOs
├── Infra/     DbContext e migrations do EF Core
└── Tests/     Testes automatizados (xUnit)
```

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

1. Crie uma conta em `POST /conta` ou use o administrador padrão criado pela migration:

   - E-mail: `admin@admin.com`
   - Senha: `123456`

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
