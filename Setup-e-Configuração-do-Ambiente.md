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

Para testar alterações locais de `laje-api` usando o RDS hospedado, o computador precisa ter acesso de rede privado à VPC do RDS, por exemplo por uma VPN AWS ou por um túnel SSM previamente configurado. O RDS de staging não é público e não deve ser exposto para permitir conexões diretas do notebook.

Com uma VPN ativa, configure `DATABASE_URL` no `laje-api/.env` com o endpoint privado do RDS. Com um túnel SSM, use o endereço e a porta local encaminhados pelo túnel e configure o cliente PostgreSQL para validar o certificado TLS do RDS. Em ambos os casos, use uma credencial de desenvolvimento obtida pelo fluxo seguro do projeto. Inicie a API local na porta configurada, por exemplo `3100`, e altere `API_PROXY_TARGET` no `laje/.env` para `http://localhost:3100`. Mantenha `VITE_BACKEND_PROVIDER=aws` e `VITE_API_URL=http://localhost:8080/api/v1`, reinicie o Vite e abra `http://localhost:8080`. As requisições do frontend passam então pelo Vite para o código local da API, que acessa o RDS pela conexão privada.

Essa opção usa dados compartilhados do ambiente de staging. Faça os testes com uma conta e registros de teste; a conexão não deve ser apontada para produção.
