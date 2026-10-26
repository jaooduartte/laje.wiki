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

No arquivo ignorado pelo Git `laje/.env.local`, defina:

```env
VITE_BACKEND_PROVIDER=aws
VITE_API_URL=http://127.0.0.1:8080/api/v1
API_PROXY_TARGET=https://rkckaptyaf.execute-api.sa-east-1.amazonaws.com
```

Depois, execute o frontend:

```bash
cd laje
npm install
npm run dev -- --host 127.0.0.1 --port 8080
```

Abra o endereço local exibido pelo Vite e use a tela administrativa. O navegador envia as chamadas para `localhost:8080`; o servidor Vite as encaminha para o endpoint AWS de staging, que usa o RDS da AWS. Com `VITE_BACKEND_PROVIDER=aws`, o cliente Supabase não é inicializado. Não é necessário executar `laje-api` localmente para este teste.

Na aba Network do navegador, confirme que `POST /api/v1/auth/login-state` retorna o estado da conta e que o login ativo chama `POST /api/v1/auth/sessions`. O cookie de refresh é `HttpOnly`; a aplicação o encaminha automaticamente. Use uma conta de teste já preparada no banco AWS. Para uma conta `PENDING`, a definição de senha grava a nova credencial no RDS de staging.
