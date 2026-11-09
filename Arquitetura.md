# Arquitetura dos ambientes LAJE

## Ambientes independentes

O projeto Vercel `laje` permanece na produção operacional da liga e usa Supabase. O projeto Vercel `laje-tcc` é o ambiente do TCC/Portfólio: usa a API `laje-api` na AWS e o único RDS PostgreSQL escolhido para a entrega, na região `sa-east-1`.

| Deployment | Frontend | Backend e persistência | Observação |
| --- | --- | --- | --- |
| Operação permanente | Vercel `laje` | Supabase Auth, PostgreSQL, funções SQL e recursos Realtime | Continua no Supabase; não é atendido pela API AWS. |
| TCC/Portfólio | Vercel `laje-tcc` | `laje-api` e RDS PostgreSQL 17 na AWS | Caminho detalhado nesta página. |

Os deployments são independentes, usam dados separados e não sincronizam alterações. O mesmo repositório de frontend seleciona o backend por configuração.

A Vercel é uma exceção aprovada especificamente para o frontend do TCC. A API e os dados de `laje-tcc` permanecem na AWS.

## Diagrama de implantação atual

```mermaid
flowchart LR
  PUBLICO[Visitante] --> WEB_LAJE
  ADMIN[Administrador ou operador] --> WEB_LAJE
  PUBLICO --> WEB_TCC
  ADMIN --> WEB_TCC

  subgraph PERMANENTE[Operação permanente]
    WEB_LAJE[Projeto Vercel laje\nReact + TypeScript + Vite]
    SUPABASE[Supabase\nAuth, PostgreSQL, funções SQL e Realtime]
    WEB_LAJE --> SUPABASE
  end

  subgraph VERCEL[Frontend do TCC e Portfólio]
    WEB_TCC[Projeto Vercel laje-tcc\nReact + TypeScript + Vite]
  end

  subgraph AWS[AWS sa-east-1]
    APIGW[API Gateway HTTP API\nHTTPS público]
    VPCLINK[VPC Link]
    ALB[Application Load Balancer\ninterno]
    ECS[ECS com AWS Fargate\nlaje-api]
    RDS[(Amazon RDS\nPostgreSQL 17)]
    SECRETS[AWS Secrets Manager]
    LOGS[Amazon CloudWatch]
    ECR[Amazon ECR]
    SQS[Amazon SQS + DLQ]
    SCHEDULER[EventBridge Scheduler]
  end

  WEB_TCC -->|HTTPS /api/v1| APIGW
  APIGW --> VPCLINK --> ALB --> ECS
  ECS -->|TLS| RDS
  ECS --> SECRETS
  ECS --> LOGS
  ECR -. imagem versionada .-> ECS
  ECS --> SQS
  SCHEDULER --> SQS
```

## Estado verificado

Consulta de somente leitura ao plano de controle AWS em 09/11/2026 mostrou o ambiente `laje-tcc` ativo: ECS com 1 tarefa desejada e em execução e task definition `:36`; RDS disponível. O endpoint público da API é `https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com`; a aplicação usa a base `https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com/api/v1`. Esse estado não comprova health checks nem fluxos funcionais.

| Camada | Configuração verificada |
|---|---|
| Frontend | `https://laje-tcc.vercel.app` |
| API pública | API Gateway HTTP API com rota `$default` e integração HTTP proxy por VPC Link |
| Aplicação | ECS/Fargate, serviço `laje-staging-api`, 1 tarefa desejada e em execução, task definition `:36` |
| Entrada privada | ALB interno, acessível à API Gateway pelo VPC Link |
| Banco | RDS PostgreSQL 17.9, instância `laje-staging-postgres`, disponível e sem acesso público |
| Região | `sa-east-1` (São Paulo) |
| CORS | origem `https://laje-tcc.vercel.app` |

Esses recursos compõem a implantação AWS do TCC. Os nomes `staging` nos recursos refletem a nomenclatura do Terraform e não indicam um segundo RDS: `laje-staging-postgres` é o único banco AWS escolhido para a entrega. O estado de execução pode mudar; a validação de publicação deve consultar o workflow `Deploy AWS` e os health checks da aplicação.

O desenvolvimento local e o frontend publicado `laje-tcc` usam esse mesmo RDS. No fluxo local, o acesso do backend passa por túnel SSM; no fluxo publicado, passa pela API Gateway, VPC Link, ALB interno e ECS. Os testes de fluxo exigem uma `DATABASE_URL` contendo `laje_priority_flows` e criam contas e registros sintéticos; a verificação não comprova que a base esteja isolada dentro do RDS AWS. Os usuários de teste não são contas de homologação provisionadas e os testes não limpam todos os registros. Não execute testes de escrita contra a base da demonstração.

## Responsabilidades por camada

### Frontend `laje-tcc`

- Renderiza as páginas públicas e o painel administrativo.
- Usa `VITE_BACKEND_PROVIDER=aws` para selecionar a API dedicada.
- Envia as requisições para `VITE_API_URL`, terminada em `/api/v1`.
- Não acessa o banco diretamente.

### API `laje-api`

- Expõe os contratos HTTP consumidos pelo frontend.
- Centraliza autenticação, autorização, validações e regras de negócio.
- Persiste e consulta os dados no PostgreSQL.
- Usa AWS Secrets Manager para segredos e CloudWatch para logs.
- Executa processamento assíncrono de prévias de chaveamento com SQS, DLQ e worker da API.

### Cobertura dos fluxos

A revisão do frontend encontrou criação e exclusão de atléticas em `AdminTeams.tsx` e gravação da configuração de WO em `AdminSports.tsx` que ainda não usam endpoints da `laje-api`. Esses fluxos permanecem como lacunas da integração AWS e não devem ser apresentados como cobertura concluída até serem migrados e validados.

### PostgreSQL no Amazon RDS

- Armazena os dados do produto usados pela API.
- Permanece em subnets privadas, com conexões TLS e acesso de rede restrito à aplicação.
- Usa baseline e migrations versionados no repositório `laje-api`.

## Comunicação e segurança

1. O navegador carrega o frontend publicado em `laje-tcc`.
2. O frontend envia chamadas HTTPS para `/api/v1` no endpoint público da API Gateway.
3. A API Gateway encaminha a chamada pelo VPC Link ao ALB interno.
4. O ALB encaminha a chamada para a task da `laje-api` no ECS/Fargate.
5. A API valida a operação e acessa o RDS por conexão PostgreSQL com TLS.
6. A resposta retorna pelo mesmo caminho ao frontend.

O banco não é público. O ALB também é interno; o endpoint HTTPS gerenciado da API Gateway é a entrada externa da API. Credenciais e chaves ficam fora do frontend e do repositório, sob gestão do AWS Secrets Manager e dos papéis IAM.

## Atualização automática dos dados

O frontend consulta a API em intervalos específicos por fluxo: partidas ao vivo a cada 30 segundos; classificação e chaveamento a cada 90 segundos; demais consultas entre 60 e 180 segundos. O agendador compartilhado pausa as consultas quando a aba está oculta ou sem conexão e evita sobrepor requisições em andamento.

## CI/CD e observabilidade

Os repositórios mantêm CI em GitHub Actions. O workflow `Deploy AWS` da `laje-api` é acionado manualmente na branch `main`, usa GitHub OIDC, publica uma imagem imutável no ECR, aplica as migrations operacionais no RDS selecionado para o TCC e valida saúde da API, conexão com PostgreSQL, CORS e smoke E2E.

Os logs da API são enviados ao grupo `/laje/staging/api`. O Terraform define seis alarmes CloudWatch para DLQ, idade da fila, CPU e armazenamento RDS e falhas na rotação de credenciais. Não há ação SNS configurada; a documentação não promete alertas por e-mail. A validação ampliada de observabilidade está vinculada à [LAJE-40](https://joaoduartte.atlassian.net/browse/LAJE-40). A configuração detalhada está na [documentação de arquitetura da API](https://github.com/jaooduartte/laje-api/blob/main/docs/architecture.md), no [runbook AWS](https://github.com/jaooduartte/laje-api/blob/main/docs/staging-aws.md) e no [setup do ambiente](Setup-e-Configuração-do-Ambiente).

## Banco, snapshots e rollback

O RDS atual é Single-AZ, criptografado, privado e tem retenção automática configurada para um dia. Antes de uma mudança destrutiva, capture um snapshot manual identificado com data, motivo e versão da API. A restauração deve ser feita primeiro para uma instância temporária privada, validada com o baseline e os dados necessários, antes de qualquer troca de endpoint. Para reverter somente uma publicação da API, use a imagem ECR imutável previamente aprovada. O runbook AWS registra esses passos e os limites conhecidos do ambiente.
