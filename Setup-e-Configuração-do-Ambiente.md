## Visão Geral

Esta página documenta o processo de configuração local do projeto LAJE, incluindo variáveis de ambiente, integração com Supabase, execução local e scripts principais.

---

## Requisitos

Antes de rodar o projeto localmente, é necessário ter instalado:

- **Node.js 18+**
- **npm 9+**
- **Projeto Supabase configurado**

---

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com a seguinte estrutura:

```env
VITE_SUPABASE_PROJECT_ID="SEU_PROJECT_ID"
VITE_SUPABASE_URL="https://SEU_PROJECT_ID.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="SUA_PUBLISHABLE_KEY"
VITE_SUPABASE_ANON_KEY_LEGACY="SUA_ANON_KEY_LEGACY"
DATABASE_URL="postgresql://postgres:SUA_SENHA@db.SEU_PROJECT_ID.supabase.co:5432/postgres"