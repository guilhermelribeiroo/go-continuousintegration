# Go CRUD API com Pipeline de CI (GitHub Actions)

API REST em **Go**, com CRUD de alunos, cujo foco principal é a configuração de um pipeline de **Integração Contínua** via GitHub Actions — incluindo lint, subida de banco de dados e testes automatizados a cada push/PR.

## O que a API faz

CRUD simples de "Alunos" (Nome, RG, CPF com validação de formato), além de uma página HTML (`/index`) que lista os alunos cadastrados e uma rota de saudação (`/:nome`).

| Método | Rota | Ação |
|---|---|---|
| GET | `/:nome` | Saudação simples |
| GET | `/alunos` | Lista todos os alunos |
| GET | `/alunos/:id` | Busca aluno por ID |
| GET | `/alunos/cpf/:cpf` | Busca aluno por CPF |
| POST | `/alunos` | Cria novo aluno (com validação) |
| PATCH | `/alunos/:id` | Edita aluno existente |
| DELETE | `/alunos/:id` | Remove aluno |
| GET | `/index` | Página HTML com lista de alunos |

## Stack Técnica

- **Go 1.24**
- **Gin** — framework web / roteamento
- **GORM + driver PostgreSQL** — ORM e persistência
- **validator.v2** — validação de campos (ex: CPF/RG com regex e tamanho fixo)
- **testify** — asserções nos testes automatizados
- **Docker Compose** — sobe Postgres e a própria aplicação
- **golangci-lint** — linter agregando múltiplos analisadores estáticos de Go
- **GitHub Actions** — pipeline de CI

## Pipeline de CI (o foco do projeto)

Definido em `.github/workflows/go.yml`, roda a cada push ou pull request para `main`:

1. **Checkout** do código
2. **Setup do Go** (versão 1.24.4)
3. **Sobe o banco** (`docker compose up -d postgres`) para os testes de integração terem uma dependência real
4. **Lint** (`golangci-lint`) nos pacotes `controllers/`, `database/`, `models/`, `routes/`
5. **Testes automatizados** (`go test`), com credenciais do banco injetadas via **GitHub Secrets** (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`)

Há também um `Makefile` com os mesmos passos para rodar localmente:
```bash
make start   # sobe o docker-compose
make lint    # roda o golangci-lint
make test    # roda os testes dentro do container
make ci      # start + lint + test, em sequência
```

## Testes

Os testes (`main_test.go`) cobrem os principais handlers via `httptest`, incluindo:
- Status code e corpo da rota de saudação
- Listagem de alunos
- Busca por CPF e por ID
- Edição e remoção de aluno

Cada teste cria um "aluno mock" no banco antes de rodar e remove ao final (`defer`), evitando dados residuais entre execuções.

## Como rodar localmente

### Pré-requisitos
- Docker e Docker Compose

### Passo a passo

```bash
docker-compose up -d
```

Isso sobe o Postgres e a aplicação Go (com hot-reload do código via volume montado). A API fica disponível em `http://localhost:8080`.

Para rodar lint e testes como no pipeline:
```bash
make lint
make test
```

## O que este projeto demonstra

- Configuração de um pipeline de CI real (lint + testes + dependência de banco) via GitHub Actions, não só "rodar testes".
- Uso de GitHub Secrets para não expor credenciais de banco no workflow.
- Testes de integração com setup/teardown de dados (mock + limpeza) em vez de mocks puros.

## Possíveis evoluções

- Adicionar etapa de build/deploy ao final do pipeline (hoje ele só valida, não publica artefato).
- Cobertura de testes (`go test -cover`) reportada no CI.
- Versionamento de schema via migrations explícitas, em vez de `AutoMigrate`.

---

Projeto de estudo focado em pipeline de Integração Contínua com GitHub Actions, usando uma API CRUD em Go como aplicação de exemplo.
