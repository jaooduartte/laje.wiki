## Visão Geral

Esta página documenta a referência de setup, publicação e infraestrutura considerada para a entrega final do projeto LAJE no Portfólio.

---

## Repositórios previstos

- `laje` — frontend web
- `laje-api` — backend dedicado

---

## Stack planejada

A solução futura passa a considerar:

- **Frontend** — React 18, TypeScript e Vite
- **Backend** — Node.js + Express
- **Banco de dados** — PostgreSQL
- **Hospedagem do frontend** — Vercel
- **Infraestrutura do backend** — provedor dedicado definido pela arquitetura final
- **Qualidade** — CI/CD, testes, análise estática e observabilidade

---

## Variáveis de ambiente esperadas

### Frontend

```env
VITE_API_BASE_URL="https://api.seudominio.com"
VITE_APP_ENV="development"
```

### Backend

```env
PORT="3000"
NODE_ENV="development"
DATABASE_URL="postgresql://user:password@host:5432/laje"
JWT_SECRET="segredo"
CORS_ORIGIN="http://localhost:8080"
```

---

## Execução local esperada

### Frontend

```bash
npm install
npm run dev
```

### Backend

```bash
npm install
npm run dev
```

### Banco PostgreSQL

O banco deve estar disponível localmente ou em ambiente remoto compatível com a aplicação.

---

## Publicação e operação

A entrega final do projeto deve considerar:

- frontend publicado na `Vercel`;
- backend e banco desacoplados do frontend;
- pipeline de integração e entrega contínua;
- ambiente público estável para demonstração;
- observabilidade e monitoramento como evolução técnica.

### Validação automatizada nas PRs

Os workflows de `laje` e `laje-api` executam os testes e publicam os relatórios de cobertura como artefatos da CI. Na PR, um job separado cria ou atualiza um comentário com o resultado, a porcentagem e a contagem de linhas cobertas, branches, funções e o commit avaliado. O web mantém o mínimo de 25% de cobertura de linhas; a API mantém o mínimo de 75%. O comentário informa o resultado e não substitui nem altera esses gates.

### Análise SonarQube Cloud — LAJE-151

A integração SonarQube Cloud está ativa nos repositórios `laje` e `laje-api`. A análise cobre PRs internas para `main` e atualizações de `main`, aguarda o Quality Gate e usa os relatórios LCOV gerados pela CI: `coverage/frontend/lcov.info` no frontend e `coverage/backend/lcov.info` na API. PRs de forks não recebem secrets do GitHub e não executam a análise Sonar.

Cada repositório requer as variáveis GitHub `SONAR_ORGANIZATION` e `SONAR_PROJECT_KEY`, o secret `SONAR_TOKEN` e um projeto Sonar Cloud vinculado ao respectivo repositório. O token deve permanecer somente no gerenciador de secrets.

As metas globais de cobertura permanecem em 25% para o frontend e 75% para a API. Elas são independentes da condição de 80% de cobertura em código novo aplicada pelo Quality Gate padrão Sonar way no plano Free. O Sonar passou nas PRs #78 e #52 e nas análises de `main` após os merges ([frontend](https://github.com/jaooduartte/laje/actions/runs/42562099107), [API](https://github.com/jaooduartte/laje-api/actions/runs/42562091884)). Após essa validação, as PRs [frontend #79](https://github.com/jaooduartte/laje/pull/79) e [API #53](https://github.com/jaooduartte/laje-api/pull/53) removeram o CodeQL dos workflows ativos. Registros históricos de achados e execuções permanecem como histórico e não indicam análise ativa. SonarQube Cloud, testes, lint, typecheck, builds, `npm audit` e Dependency Review continuam ativos.

### Diretriz de deploy por componente

- **Frontend (`laje`)** — publicação em `Vercel`, com build de produção, variáveis de ambiente próprias e URL pública estável.
- **Backend (`laje-api`)** — publicação em infraestrutura dedicada, sem depender do notebook do autor para execução contínua.
- **Banco de dados** — `PostgreSQL` gerenciado, acessado pela API e tratado como persistência principal da solução.

---

## Observação

Esta página registra o **direcionamento técnico aprovado** de setup e infraestrutura do software. Os detalhes finais do provedor do backend e da operação podem ser refinados pela decisão arquitetural, mas o frontend em `Vercel` e o desacoplamento do `Supabase` como backend principal permanecem como premissas do estado-alvo final.

## Testar o login local com a API AWS

O API Gateway de staging permite a origem `https://laje-tcc.vercel.app`. Para executar o frontend em `localhost` sem alterar o CORS remoto, configure o proxy local do Vite para encaminhar as chamadas à API AWS.

Não é necessário criar um arquivo temporário. Use o `laje/.env` que já existe e mantenha as configurações `VITE_SUPABASE_*` para quando precisar testar o Supabase. Para selecionar a API AWS no frontend local, configure:

```env
VITE_BACKEND_PROVIDER=aws
VITE_API_URL=http://localhost:8080/api/v1
API_PROXY_TARGET=https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com
```

O arquivo `.env.local` também pode ser usado como uma configuração local persistente, mas é opcional; quando existir, o Vite carrega seus valores sobre os de `.env`. Depois de alterar qualquer arquivo `.env`, reinicie o Vite:

```bash
cd laje
npm run dev
```

Abra `http://localhost:8080` e use a tela administrativa. O navegador chama o próprio Vite, que encaminha `/api/v1` para a API AWS de staging, conectada ao RDS da AWS. Use `localhost` tanto na página quanto em `VITE_API_URL`; `localhost` e `127.0.0.1` são origens diferentes no navegador. Com `VITE_BACKEND_PROVIDER=aws`, o cliente Supabase não é inicializado. Esse fluxo testa o frontend local contra a API AWS implantada; não executa o código local de `laje-api`.

Na aba Network do navegador, confirme que `POST /api/v1/auth/login-state` retorna o estado da conta e que o login ativo chama `POST /api/v1/auth/sessions`. O cookie de refresh é `HttpOnly`; a aplicação o encaminha automaticamente. Use uma conta de teste já preparada no banco AWS. Para uma conta `PENDING`, a definição de senha grava a nova credencial no RDS de staging.

## Testar a API local com o RDS da AWS

Para testar alterações locais de `laje-api` usando o RDS hospedado, use o túnel SSM do repositório `laje-api`. O RDS de staging é privado e não deve ser exposto para permitir conexões diretas do notebook.

Configure `DATABASE_URL` ou as variáveis `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` e `DATABASE_SSLMODE` no `laje-api/.env` para conectar a `127.0.0.1:15432` com TLS habilitado. Preencha localmente as variáveis de conta, cluster, serviço e instância RDS exigidas pelo script; o `.env.example` não contém identificadores reais da infraestrutura. Confirme que AWS CLI, Session Manager Plugin e uma sessão AWS válida estão disponíveis. No diretório `laje-api`, inicie os recursos e o túnel:

```bash
npm run dev:aws
```

Esse comando verifica a conta AWS esperada, inicia recursos que estavam parados e abre o túnel após aguardar a disponibilidade. Recursos que já estavam ativos são preservados quando a sessão termina. `npm start` inicia a API compilada em `dist/server.js`, após executar `npm run build`. Em outro terminal, inicie a API local em modo watch:

```bash
npm run dev
```

Para usar o frontend local junto da API local, configure `API_PROXY_TARGET=http://localhost:3100` no `laje/.env`, mantenha `VITE_BACKEND_PROVIDER=aws` e `VITE_API_URL=http://localhost:8080/api/v1`, reinicie o Vite e abra `http://localhost:8080`. As requisições do frontend passam então pelo Vite para a API local, que acessa o RDS pelo túnel.

Ao terminar, pare a API e pressione `Ctrl+C` no terminal do `npm run dev:aws`. Uma falha na inicialização, o encerramento inesperado da sessão SSM ou sinais `SIGINT`, `SIGTERM` e `SIGHUP` também acionam o cleanup. Ele encerra a sessão SSM e para somente ECS/RDS que foram iniciados por essa execução, aguardando as tarefas terminarem antes de parar o banco. `npm run aws:on` inicia os recursos sem abrir o túnel e `npm run aws:off` para todos explicitamente. Ao parar o RDS, o script consulta o estado a cada 15 segundos por até 30 minutos. O RDS pode reiniciar automaticamente após sete dias consecutivos parado; ALB e API Gateway permanecem ativos e podem manter custos.

Esse fluxo usa dados compartilhados do ambiente de staging. Faça os testes com uma conta e registros de teste; a conexão não deve ser apontada para produção.
