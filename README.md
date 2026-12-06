# Workshop DVN · Simulador de Carga

Simulador de carga do workshop **DevOps na Nuvem (DVN)**. Um e-commerce de demonstração recebe milhares de pedidos de Black Friday e deixa à mostra cada peça da arquitetura serverless: onde o pedido entra, onde ele espera e onde o estoque é atualizado.

## Arquitetura

![Arquitetura](docs/arquitetura.gif)

O painel React (hospedado em S3 + CloudFront, protegido por WAF) inicia execuções no API Gateway. A Lambda de **controle** grava os metadados da execução e cria **1.024 shards de estoque** no DynamoDB, depois aciona as Lambdas **geradoras** de forma assíncrona. Cada generator grava um marcador de deduplicação no DynamoDB (evita reentrega da invocação assíncrona pela AWS), envia pedidos HTTP ao API Gateway durante a janela configurada e salva métricas de progresso a cada 2s. O API Gateway publica os pedidos no SQS FIFO e devolve `202`. A Lambda **processadora** consome a fila em paralelo e registra a baixa no estoque com uma transação no DynamoDB. Pedidos que não puderam ser entregues após 3 tentativas vão para a DLQ.

> `202` confirma apenas que o SQS aceitou o pedido. O estoque é abatido depois, de forma assíncrona.

### Fluxo resumido

```
Painel (S3 + CloudFront + WAF)
  └─ POST /runs ──► API Gateway ──► Controller
                                        ├─ Grava metadados + 1.024 shards → DynamoDB
                                        └─ invoke assíncrono → Generators (1 a 100 workers)
                                                                    ├─ Deduplicação + métricas → DynamoDB
                                                                    └─ POST /orders ou /orders/batch → API Gateway
                                                                                                           └─ 202 → SQS FIFO
                                                                                                                       ├─ Processor (até 450 concorrentes)
                                                                                                                       │     └─ TransactWrite → DynamoDB
                                                                                                                       └─ DLQ (após 3 tentativas)
```

### Componentes

| Componente | Configuração | Função |
|---|---|---|
| **CloudFront + S3** | Estático, nodejs | Painel React — inicia execuções e exibe relatórios |
| **WAF** | Web ACL global | Proteção na borda do CloudFront |
| **API Gateway** | Stage `live`, API key + Usage Plan, CORS | Entrada dos pedidos e das chamadas do painel |
| **Lambda controller** | Node 26, 128 MB, timeout 25s | Valida config, inicializa estoque, dispara generators, monta relatório |
| **Lambda generator** | Node 26, 512 MB, timeout 300s | Envia pedidos ao API Gateway, grava métricas no DynamoDB |
| **Lambda processor** | Node 26, 512 MB, timeout 300s, concorrência 450 | Consome SQS, executa transação de estoque no DynamoDB |
| **SQS FIFO** | 1.024 grupos, visibility timeout 1800s, redrive ×3 | Fila de pedidos com deduplicação e ordem garantida |
| **SQS DLQ** | FIFO | Recebe mensagens após 3 falhas de processamento |
| **DynamoDB** | On-demand, TTL 7 dias, PK + SK | Metadados, shards de estoque, métricas dos workers, marcadores de idempotência |

### Modos de envio

| Modo | Rota | Pedidos por requisição |
|---|---|---|
| `single` | `POST /orders` | 1 |
| `batch` | `POST /orders/batch` | até 10 (`SendMessageBatch`) |

### Parâmetros de uma execução

| Parâmetro | Intervalo | Descrição |
|---|---|---|
| `total` | inteiro ≥ 1 | Total de pedidos |
| `duration` | 1 a 600 s | Janela de envio |
| `stock` | 0 a 10.000.000 | Estoque inicial |
| `workers` | 1 a 100 | Quantidade de generators |
| `sendMode` | `single` \| `batch` | Modo de envio |

- **1.024 shards** por execução — grupos FIFO + partições de estoque, para que um único contador não vire gargalo.
- Cada pedido consome 1 unidade; uma partição esgotada rejeita pedidos mesmo com saldo em outra.
- Reentregas do SQS são deduplicadas por **7 dias** no DynamoDB (marcadores idempotentes).
- O painel calcula a quantidade de workers para a taxa desejada (meta: 30 chamadas HTTP/s por worker no modo batch).

---

## Estrutura do projeto

```
.
├── backend/                # Funções Lambda (TypeScript, runtime nodejs26.x)
│   ├── lambda-controller/  # Inicia execuções e monta o relatório
│   ├── lambda-generator/   # Envia pedidos ao API Gateway durante a janela
│   ├── lambda-processor/   # Consome o SQS e atualiza o estoque
│   ├── shared/             # Tipos, domínio, acesso ao DynamoDB, lotes, latência
│   └── tests/              # Testes de unidade (node --test)
├── site/                   # Painel React + Vite
├── infra/                  # Infraestrutura como código (Terraform)
│   └── modules/backend/    # S3, CloudFront, Lambda, SQS FIFO, DynamoDB, IAM
├── k6-load-test/           # Teste de carga com k6 e gerador local em Go
├── docs/                   # Diagramas e guias
├── buildspec.yaml          # Pipeline CodeBuild (build + Terraform)
└── parameters.py           # Gera .tfvars a partir do SSM Parameter Store
```

---

## Pré-requisitos

- **Node.js 22.18** ou superior para rodar o painel localmente (o pipeline empacota as Lambdas com Node 26).
- Conta AWS própria com permissão para criar os recursos.
- Para o teste de carga: **k6** (e **Go**, caso use o gerador local).
- Para o deploy via pipeline: **Terraform ≥ 1.15.0** e o AWS CLI.

---

## Montagem manual no Console AWS

Use o [roteiro do Console AWS](site/public/roteiro-console.html) para criar os recursos passo a passo: DynamoDB e filas FIFO, build/ZIP das Lambdas, variáveis de ambiente, API Gateway e rotas, integrações com SQS, headers/CORS/API key, S3 + CloudFront e uma tabela de dimensionamento de 100 mil a 1 milhão de pedidos.

Os arquivos `.env.example` de cada função descrevem as variáveis que você configura no Console.

### Rodar o painel localmente

```bash
npm --prefix backend ci
npm --prefix backend run build
npm --prefix site ci
npm --prefix site run dev
```

Na aba **Conexão & execução** do painel, informe a URL do seu stage do API Gateway e a chave do seu laboratório.

### Gerar os estáticos para o S3

```bash
npm --prefix site run build
```

A saída fica em `site/dist/`.

---

## Deploy com Terraform (pipeline)

O repositório inclui infraestrutura como código em `infra/` e um pipeline no `buildspec.yaml` para o AWS CodeBuild. O pipeline:

1. Instala o Terraform (cacheado em S3) e executa `parameters.py`, que lê um parâmetro no **SSM Parameter Store** e gera o `<ambiente>.tfvars`.
2. Empacota o **site** (`npm install` + `npm run build`).
3. Empacota as **Lambdas**: `npm ci`, `npm run build`, `npm prune --omit=dev` e cria os ZIPs em `backend/dist/`.
4. Executa `terraform init`, `terraform validate` e `terraform <comando>` (`apply` por padrão).

O módulo `infra/modules/backend` provisiona: bucket S3 + distribuição CloudFront (com Origin Access Control), as três funções Lambda (`nodejs26.x`), fila SQS FIFO com DLQ, tabela DynamoDB e roles/policies IAM.

Variáveis principais em `infra/_variables.tf`: `region`, `environment`, `organization_name`, `application_name`, `account_client` e `common_tags`.

---

## Variáveis de ambiente

Cada função tem um `.env.example` de referência:

| Função | Variáveis |
|---|---|
| `lambda-controller` | `TABLE`, `GENERATOR`, `QUEUE`, `DLQ` |
| `lambda-generator` | `TABLE` (URL e chave da API chegam no evento enviado pela controller) |
| `lambda-processor` | `TABLE` (batch size e concorrência são configurações do gatilho SQS) |
| `site` | `VITE_API_URL` (URL base do stage do API Gateway) |
| `k6-load-test` | `AWS_PROFILE`, `AWS_REGION`, `TABLE`, `API_URL`, `API_KEY` |

---

## Testes automatizados

```bash
npm --prefix backend test
```

Roda o build e os testes de `backend/tests/` com `node --test`.

---

## Teste de carga com k6

O `k6-load-test/` envia pedidos ao API Gateway. O `run.sh` orquestra os modos e recompila o backend automaticamente quando necessário.

```bash
cp k6-load-test/.env.example k6-load-test/.env
```

| Comando | Descrição |
|---|---|
| `./k6-load-test/run.sh <requisições> <segundos>` | Execução simples com k6 (ex.: `1000 60`) |
| `./k6-load-test/run.sh local <requisições> <segundos>` | Gerador local em Go |
| `./k6-load-test/run.sh prepare <requisições>` | Só prepara o estoque e devolve o `runId` |
| `./k6-load-test/run.sh status <runId>` | Consulta o estoque de uma execução |
| `./k6-load-test/run.sh plan <req> <seg> <executores> <antecedência_s>` | Simula um plano distribuído |
| `./k6-load-test/run.sh prepare-distributed <...>` | Prepara o estoque e grava um plano em `reports/` |
| `./k6-load-test/run.sh worker <plano.json> <nº executor>` | Executa um executor do plano distribuído |

Os relatórios ficam em `k6-load-test/reports/`. Para todas as opções: `./k6-load-test/run.sh --help`.

---

Guias de apoio: [Guia do workshop](site/public/guia-workshop.html) · [Roteiro do Console AWS](site/public/roteiro-console.html)
