## Visão Geral

Esta página documenta a referência de setup e infraestrutura considerada para a evolução futura do projeto LAJE.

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
- **Hospedagem** — AWS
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

## Hospedagem e operação

A documentação futura do projeto deve considerar:

- hospedagem em `AWS`;
- backend e banco desacoplados do frontend;
- pipeline de integração e entrega contínua;
- ambiente público estável para demonstração;
- observabilidade e monitoramento como evolução técnica.

---

## Observação

Esta página registra o **direcionamento futuro** de setup e infraestrutura do software. Os detalhes finais de deploy e operação poderão ser refinados conforme a implementação avançar.
