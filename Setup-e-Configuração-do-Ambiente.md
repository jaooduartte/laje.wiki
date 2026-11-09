# Setup do ambiente LAJE TCC

## Escopo e ambiente atual

Este guia cobre o frontend `laje-tcc` e a `laje-api` na AWS, que compõem o ambiente do Portfólio. O RDS chamado `laje-staging-postgres` é o único banco AWS escolhido para a entrega; o prefixo `staging` faz parte do identificador do recurso.

| Componente | Ambiente atual |
|---|---|
| Frontend | Vercel: `https://laje-tcc.vercel.app` |
| API | AWS API Gateway: `https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com/api/v1` |
| Runtime | Amazon ECS/Fargate, região `sa-east-1` |
| Banco | Amazon RDS for PostgreSQL 17, privado na VPC |

Em 09/11/2026, o serviço ECS estava com 1 tarefa em execução e o RDS estava disponível. O frontend publicado e a API local acessada pelo túnel SSM usam esse mesmo RDS. Consulte os health checks e a execução mais recente de `Deploy AWS` antes de usar o ambiente, pois o estado remoto pode mudar.

## Ferramentas

- Node.js 22 ou superior.
- Git e npm.
- Para executar a API localmente conectada ao RDS: AWS CLI, Session Manager Plugin, sessão AWS válida e permissões necessárias para abrir o túnel SSM.

## Rodar o frontend local contra a API AWS

No repositório `laje`, instale as dependências:

```bash
npm ci
```

Configure um arquivo `.env.local` local, sem adicionar credenciais privadas:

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
npm run dev
```

Para usar o frontend local com essa API local, configure no `.env.local` do frontend:

```env
VITE_BACKEND_PROVIDER=aws
VITE_API_URL=http://localhost:8080/api/v1
API_PROXY_TARGET=http://localhost:3100
```

A conexão utiliza o mesmo banco AWS do frontend publicado. Use uma conta e fixtures de homologação identificáveis, preserve os dados históricos da demonstração e não execute migrations ou operações de escrita remota sem autorização específica. Um banco PostgreSQL local não é requisito para desenvolvimento.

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
