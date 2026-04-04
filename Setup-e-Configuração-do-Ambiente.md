## Visão Geral

Esta página documenta o processo de configuração local do projeto LAJE, incluindo variáveis de ambiente, integração com Supabase, execução local e scripts principais.

---

## Requisitos

Antes de rodar o projeto localmente, é necessário ter instalado:

- **Node.js 18+**
- **npm 9+**
- **Projeto Supabase configurado**
- **Supabase CLI** (necessário para vincular o projeto e aplicar migrations)

---

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com a seguinte estrutura:

```env
VITE_SUPABASE_PROJECT_ID="SEU_PROJECT_ID"
VITE_SUPABASE_URL="https://SEU_PROJECT_ID.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="SUA_PUBLISHABLE_KEY"
VITE_SUPABASE_ANON_KEY_LEGACY="SUA_ANON_KEY_LEGACY"
DATABASE_URL="postgresql://postgres:SUA_SENHA@db.SEU_PROJECT_ID.supabase.co:5432/postgres"
```

### Observações

- No frontend, os campos utilizados diretamente são:
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_PUBLISHABLE_KEY`
- Os campos abaixo são mantidos para suporte operacional e scripts:
  - `VITE_SUPABASE_PROJECT_ID`
  - `VITE_SUPABASE_ANON_KEY_LEGACY`
  - `DATABASE_URL`
- O arquivo `.env` não deve ser versionado no Git

---

## Configuração do Supabase

Arquivo de referência: `supabase/config.toml`

Exemplo:

```toml
project_id = "cugqidtapnqvonbdbbdf"
```

---

## Aplicar migrations

Para vincular o projeto local ao Supabase e aplicar migrations:

```bash
supabase link --project-ref cugqidtapnqvonbdbbdf
supabase db push
```

---

## Rodando localmente

Instale as dependências:

```bash
npm install
```

Suba o ambiente de desenvolvimento:

```bash
npm run dev
```

A aplicação ficará disponível em:
- `http://localhost:8080`

---

## Scripts úteis

### Desenvolvimento

```bash
npm run dev
```

Inicia o ambiente local.

---

### Build

```bash
npm run build
```

Gera o build de produção.

---

### Preview

```bash
npm run preview
```

Executa preview local do build.

---

### Lint

```bash
npm run lint
```

Executa validação de lint.

---

### Testes

```bash
npm run test
```

Executa testes unitários.

```bash
npm run test:watch
```

Executa testes em modo watch.

---

## Estrutura tecnológica

O projeto utiliza:

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Radix UI
- Supabase
- React Query
- Vitest + Testing Library

---

## Banco de dados — visão resumida

As principais entidades do sistema são:

- **sports** — modalidades globais
- **teams** — atléticas, cidade e divisão
- **championships** — campeonatos fixos, status e local padrão
- **championship_sports** — vínculo campeonato/modalidade + regras por modalidade
- **matches** — jogos com campeonato, modalidade, naipe, divisão, status e placar
- **standings** — classificação consolidada
- **league_events** — eventos públicos da liga
- **user_roles** — papéis administrativos
- **admin_profiles** — perfis administrativos
- **admin_profile_permissions** — permissões por aba
- **admin_user_profiles** — vínculo entre usuário administrativo e perfil

---

## Funções e triggers relevantes

Algumas rotinas importantes do banco:

- **public.validate_match_conflict()** — valida conflitos de confronto, horário e local
- **public.update_standings_on_finish()** — atualiza classificação ao encerrar jogo
- **public.is_admin()** — controla autorização de acesso administrativo via RLS

---

## RPCs e funções relevantes

Além de funções de integridade e triggers, o sistema depende de RPCs importantes para autenticação, permissões, chaveamento e configurações públicas:

- `can_access_admin_panel()`
- `resolve_admin_login_state(...)`
- `complete_admin_user_password_setup(...)`
- `get_public_access_settings()`
- `set_public_access_settings(...)`
- `generate_championship_bracket_groups(...)`
- `preview_championship_bracket_groups(...)`
- `generate_championship_knockout(...)`
- `get_championship_bracket_view(...)`
- `save_match_sets(...)`
- `get_match_sets(...)`

---

## Branding e assets

Arquivos importantes de identidade visual:

- Logo: `public/logo.png`
- Favicon: `public/logo.png`
- Artes dos campeonatos: `public/championships`