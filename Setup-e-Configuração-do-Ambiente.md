# Setup e configuração dos ambientes LAJE

## Escopo e ambiente atual

Este guia cobre os deployments `laje` e `laje-tcc`. O projeto Vercel `laje` continua sendo a produção operacional permanente e usa Supabase. O projeto Vercel `laje-tcc` é o ambiente TCC/Portfólio, que usa a `laje-api` na AWS e o único RDS PostgreSQL selecionado para a entrega, `laje-staging-postgres`; o prefixo `staging` faz parte do identificador do recurso.

| Deployment | Frontend | Backend e persistência |
|---|---|---|
| Permanente `laje` | Projeto Vercel `laje` | Supabase |
| TCC `laje-tcc` | `https://laje-tcc.vercel.app` | API Gateway → ECS/Fargate `laje-api` → RDS PostgreSQL 17 privado na AWS `sa-east-1` |

Consulta de somente leitura ao plano de controle AWS em 09/11/2026 mostrou 1 tarefa ECS em execução e o RDS disponível. O frontend publicado `laje-tcc` e a API local acessada pelo túnel SSM usam esse mesmo RDS. Isso não comprova saúde dos endpoints ou fluxo funcional; consulte health checks e a execução de `Deploy AWS` antes da apresentação.

## Ferramentas

- Node.js 22 ou superior.
- Git e npm.
- Para executar a API localmente conectada ao RDS: AWS CLI, Session Manager Plugin, sessão AWS válida e permissões necessárias para abrir o túnel SSM.

## Selecionar o backend do frontend

O mesmo código de frontend é configurado por deployment. Defina explicitamente `VITE_BACKEND_PROVIDER`:

| Provider | Uso | Variáveis exigidas |
|---|---|---|
| `supabase` | Produção operacional `laje` | `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY` |
| `aws` | TCC/Portfólio `laje-tcc` | `VITE_API_URL` apontando para a API `/api/v1` |

O provider AWS não inicializa o cliente Supabase. Os deployments são independentes e não sincronizam dados. Variáveis `VITE_*` são públicas no bundle; não inclua credenciais privadas.

## Rodar o frontend local contra a API AWS

No repositório `laje`, instale as dependências:

```bash
npm ci
```

Configure o arquivo `.env` local, sem adicionar credenciais privadas:

```env
VITE_BACKEND_PROVIDER=aws
VITE_API_URL=http://localhost:8080/api/v1
API_PROXY_TARGET=https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com
```

Inicie o frontend:

```bash
npm run dev
```

Abra `http://localhost:8080`. O navegador chama o servidor Vite local, que encaminha `/api/v1` para o endpoint AWS. Esse proxy permite desenvolver localmente sem mudar a allowlist CORS do ambiente publicado. Reinicie o Vite após alterar variáveis de ambiente.

## Rodar a API local contra o RDS AWS

No repositório `laje-api`, use `.env.example` como referência para preencher localmente as variáveis de conta AWS e conexão PostgreSQL. Não copie valores de credenciais para a Wiki ou para arquivos versionados.

```bash
npm ci
npm run dev:aws
```

O comando `dev:aws` abre o túnel SSM para o RDS privado em `127.0.0.1:15432`. Em outro terminal, inicie a API:

```bash
npm run password
npm run dev
```

O RDS rotaciona a senha mestre automaticamente. `npm run password`, executado no repositório `laje-api`, valida a conta AWS, chama `aws login` somente se a sessão estiver expirada, busca a versão `AWSCURRENT` no Secrets Manager e atualiza apenas `DATABASE_PASSWORD` em `laje-api/.env`. A senha fica oculta por padrão; use `npm run password -- --show` para exibi-la no terminal. Quando necessário, exige AWS CLI 2.32.0 ou mais recente e permissões `secretsmanager:GetSecretValue` e `kms:Decrypt` para a chave do secret. O comando não altera a senha nem outros recursos AWS.

O túnel usa ECS Exec na task Fargate. O serviço precisa ter ECS Exec habilitado, a role da task precisa das permissões `ssmmessages:CreateControlChannel`, `CreateDataChannel`, `OpenControlChannel` e `OpenDataChannel`, e a task em execução precisa mostrar o agente `ExecuteCommandAgent` como `RUNNING`. O Terraform do repositório `laje-api` configura esses requisitos e força uma nova implantação quando aplicado. `npm run aws:on` não aplica Terraform; tasks que já estavam em execução antes da ativação do ECS Exec não passam a suportá-lo retroativamente.

Se o AWS CLI informar que a sessão expirou, reautentique antes de consultar o serviço:

```bash
aws login
aws sts get-caller-identity
```

Confirme a ativação do ECS Exec no serviço e na task:

```bash
aws ecs describe-services --cluster laje-staging-api --services laje-staging-api --region sa-east-1 --query 'services[0].enableExecuteCommand'
TASK_ARN="$(aws ecs list-tasks --cluster laje-staging-api --service-name laje-staging-api --desired-status RUNNING --region sa-east-1 --query 'taskArns[0]' --output text)"
aws ecs describe-tasks --cluster laje-staging-api --tasks "$TASK_ARN" --region sa-east-1 --query 'tasks[0].{exec:enableExecuteCommand,agents:containers[].managedAgents}'
```

Para usar o frontend local com essa API local, configure no `.env` do frontend:

```env
VITE_BACKEND_PROVIDER=aws
VITE_API_URL=http://localhost:8080/api/v1
API_PROXY_TARGET=http://localhost:3100
```

A conexão utiliza o mesmo RDS AWS do frontend publicado. Os testes de fluxo verificam se `DATABASE_URL` contém `laje_priority_flows`, mas essa verificação não prova que hostname ou base estejam isolados. Eles criam contas sintéticas como `laje38-ci` e `laje150-ci`, que não são contas de homologação provisionadas, e não limpam todos os registros ao terminar. Não execute testes de escrita na base da demonstração. A existência de uma base `laje_priority_flows` isolada na AWS não foi confirmada. Um PostgreSQL local efêmero pode ser usado para esses testes; não crie nem altere dados no RDS sem autorização específica.

## Validar a API

O workflow de deploy valida estes endpoints antes do smoke funcional:

```text
GET /api/v1/health
GET /api/v1/health/database
```

Para validação local, confira as respostas da API e os requests `/api/v1` no painel Network do navegador.

## Publicação

O frontend é publicado pelo projeto Vercel `laje-tcc`. O repositório `laje-api` publica a API AWS pelo workflow GitHub Actions `Deploy AWS`, acionado manualmente na branch `main`. A publicação aplica as migrations operacionais no RDS selecionado para o TCC e executa validações HTTPS, PostgreSQL, CORS e smoke E2E.

O workflow atual provisiona e valida os recursos AWS usados pela entrega TCC. Os nomes dos recursos e algumas variáveis Terraform conservam o prefixo `staging`; isso não implica a necessidade de um segundo RDS.

Para adquirir e liberar o lock operacional do deploy, o role OIDC `laje-github-actions-staging-deploy` precisa de `dynamodb:PutItem` e `dynamodb:DeleteItem` na tabela `laje-staging-rds-rotation-lock`, restritas à chave `LockId=laje-staging-api` por `dynamodb:LeadingKeys`. A tabela pode ser inferida pelo workflow quando `STAGING_OPERATION_LOCK_TABLE` estiver vazia. A role e sua policy são configuradas fora do Terraform deste repositório; em caso de falha na etapa `Acquire staging lifecycle operation lock`, verifique essas permissões.

O deploy da LAJE-152 também usa a policy inline `laje-152-operations-deploy` no mesmo role, com permissões de gerenciamento limitadas à Lambda `laje-staging-operations`, tópico SNS `laje-staging-operations-alerts` e suas subscrições, regra EventBridge `laje-staging-operations-failures` e state machine `laje-staging-operations`. `states:ValidateStateMachineDefinition` e as ações de entrega de logs do CloudWatch exigem `Resource="*"` conforme a referência de autorização da AWS. Essa policy também é externa ao Terraform versionado.

O workflow de deploy reduz o serviço ECS a zero antes de publicar a imagem e aplicar as migrations. Se o `terraform apply` falhar nessa fase, ECS pode permanecer com `desired=0`; confirme que há uma imagem válida no ECR e restaure uma task ou conclua o deploy antes de considerar a API disponível. A execução manual `Deploy AWS #101` concluiu em 10/11/2026 depois de correções pontuais nas permissões IAM da role OIDC. Migrations, publicação da imagem, inicialização de uma task Fargate, verificações HTTPS/PostgreSQL/CORS e o smoke test passaram. O estado confirmado após a execução foi RDS `available`, ECS `desired=1`/`running=1`, task definition `37` com a imagem `sha-6977c8c3cad8`; `/api/v1/health` e `/api/v1/health/database` retornaram `ok`. O ALB permaneceu como caminho principal; API Gateway, VPC Links e recursos existentes não foram removidos.

## Ligar, desligar e verificar os recursos AWS

Os comandos a seguir atuam sobre recursos AWS billable. Na raiz de `laje-api`, confira primeiro se a identidade AWS corresponde à conta configurada no `.env`.

Para ligar RDS e ECS, definir uma tarefa e aguardar disponibilidade:

```bash
npm run aws:on
```

Para sinalizar a drenagem do worker, aguardar as tasks ECS encerrarem e então parar o RDS:

```bash
npm run aws:off
```

O comando aguarda a drenagem do worker e a confirmação de `STOPPED` das tasks ECS. Como o serviço pode chegar a `desired=0` antes de a task terminar de encerrar, o script consulta novamente a cada 15 segundos, por até 12 tentativas adicionais. Só depois de confirmar saída com código zero ele para o RDS; se a task continuar ativa, falhar ou exceder esse limite, o RDS permanece ligado.

`aws:on` não abre um túnel SSM e registra um override manual de 12 horas para a agenda noturna. `npm run dev:aws` inicia os recursos necessários e mantém o túnel em `127.0.0.1:15432`; o override é renovado enquanto a sessão estiver ativa. Execute `npm run dev` em outro terminal para iniciar a API. Ao terminar, pare a API e encerre o túnel com `Ctrl+C`. O script fecha o túnel e desliga apenas os recursos que ele próprio iniciou. Se o túnel terminar inesperadamente ou os recursos já estivessem ligados, confira o estado e use `npm run aws:off` ao final da janela de uso.

Confira RDS, serviço e tasks:

```bash
aws rds describe-db-instances --db-instance-identifier laje-staging-postgres --region sa-east-1 --query 'DBInstances[0].DBInstanceStatus' --output text
aws ecs describe-services --cluster laje-staging-api --services laje-staging-api --region sa-east-1 --query 'services[0].{status:status,desired:desiredCount,running:runningCount,pending:pendingCount}' --output table
aws ecs list-tasks --cluster laje-staging-api --service-name laje-staging-api --region sa-east-1
```

Depois de ligar, confirme RDS `available`, ECS `desired=1`/`running=1`, `/api/v1/health` e `/api/v1/health/database`; valide separadamente o fluxo funcional a apresentar. Depois de desligar, confirme RDS `stopped`, ECS `desired=0`/`running=0` e nenhuma task. O ALB, API Gateway e VPC Link continuam provisionados e podem gerar custo. A AWS pode reiniciar automaticamente o RDS após sete dias consecutivos parado; armazenamento e backups retidos continuam cobrados enquanto ele estiver parado ([documentação AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_StopInstance.html)).

As agendas diárias LAJE-152 desligam às 00h e iniciam às 09h em `America/Sao_Paulo`, sem janela flexível. Em 10/11/2026, após confirmação da inscrição SNS e autorização do usuário de que não há necessidade acadêmica de disponibilidade entre 00h e 09h, o deploy AWS #102 aplicou `STAGING_AUTOMATION_SCHEDULES_ENABLED=true` e `STAGING_AUTOMATION_ALERT_EMAIL_CONFIRMED=true`. Ambas foram verificadas como `ENABLED`, e a assinatura SNS está confirmada. O ECS permanece `desired=1`/`running=1` e o RDS `available` até o primeiro ciclo, previsto para 11/11/2026 às 00h. O ciclo ainda não foi observado e não há economia noturna medida. Se houver atividade acadêmica ou necessidade de disponibilidade nesse horário, desabilite as agendas via variável externa e aplique novamente pelo workflow. O horário das 09h marca o começo da inicialização, não uma garantia de prontidão.

A agenda preexistente `laje-staging-bracket-preview-maintenance`, com frequência de dois minutos, permanece habilitada e não faz parte da automação de ligar/desligar da API; ela não foi alterada por este deploy.

O Cost Explorer foi consultado em 10/11/2026, agrupado por serviço e `RECORD_TYPE` na conta. Outubro registrou US$ 69,53 de uso e US$ 69,53 em créditos, resultando em US$ 0,00 de custo unblended líquido; RDS: US$ 29,68 de uso/−US$ 29,68 em créditos, Elastic Load Balancing: US$ 21,22/−US$ 21,22 e ECS: US$ 12,73/−US$ 12,73. Isso confirma consumo bruto, não ausência de cobrança. Novembro, de 01 a 10/11, aparece como estimado em todos os dias consultados: US$ 19,46 de uso e −US$ 19,46 em créditos. Como as agendas continuam desabilitadas e os dados são estimados, essa consulta não demonstra economia pós-deploy. A extração foi por serviço e tipo de registro, não por tipo de uso ou recurso; a comparação da LAJE-152 precisa de medição após ciclos controlados, projeções de 30/45 dias e até 16/12, separação de créditos e inclusão de automação e Cloud Map.

O inventário AWS de 10/11/2026 não encontrou namespace nem serviço Cloud Map. A integração HTTP API continua como `HTTP_PROXY` para o listener do ALB pelo VPC Link existente; não houve cutover. Cloud Map só poderá substituir o ALB após validação funcional, comparação de custos e aprovação explícita. Nenhum ALB, API Gateway ou VPC Link foi removido por esta mudança.

## Dados e reversão

O RDS tem retenção automática configurada para um dia. Antes de qualquer alteração destrutiva no banco, crie um snapshot manual identificável e confira a versão da API em execução. Para restaurar, use primeiro uma instância temporária privada, valide integridade e contratos e só então avalie a troca controlada do endpoint. Para reverter uma publicação sem mudança incompatível de schema, publique novamente a imagem ECR imutável anterior. Não foi executado um ensaio de restauração nesta atualização documental.

## Segurança

- `VITE_*` é incorporado ao bundle público e não deve conter segredo.
- Credenciais de banco, JWT e integrações permanecem em AWS Secrets Manager.
- O acesso ao RDS é privado e mediado pela API ou pelo túnel controlado.
- Não publique arquivos `.env`, credenciais, dados pessoais ou resultados de testes que identifiquem usuários.

## Referências

- [Arquitetura do ambiente TCC](Arquitetura)
- [Arquitetura da `laje-api`](https://github.com/jaooduartte/laje-api/blob/main/docs/architecture.md)
- [Deploy da API AWS](https://github.com/jaooduartte/laje-api/blob/main/docs/deployment.md)
- [Runbook do ambiente AWS](https://github.com/jaooduartte/laje-api/blob/main/docs/staging-aws.md)
