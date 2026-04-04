## Visão Geral
 
O LAJE é uma SPA (Single Page Application) em React integrada diretamente ao Supabase como plataforma de dados, autenticação e comunicação em tempo real. Não há um servidor de aplicação dedicado: a lógica de backend é implementada diretamente no Supabase por meio de funções SQL, regras de acesso e políticas de segurança.
 
A arquitetura se organiza em três blocos principais:
 
- **Frontend web** — React 18 + TypeScript + Vite, servido pela Vercel, responsável pela interface pública e pelo painel administrativo.
- **Backend gerenciado (Supabase)** — Auth, RPCs/funções SQL, Realtime e Presence. É aqui que vivem as regras críticas de negócio, validações de permissão e propagação de eventos em tempo real.
- **Banco de dados e regras de domínio** — Postgres relacional com schema versionado por migrations, RLS (Row Level Security) e funções SQL que executam operações de alta coesão próximas aos dados.
 
O sistema atende dois contextos distintos:
 
- **Experiência pública** — torcedores e visitantes acompanham jogos ao vivo, classificação, chaveamento, agenda e calendário da liga pelas rotas públicas.
- **Operação administrativa** — administradores e operadores de mesa gerenciam partidas, campeonatos, times, usuários e configurações pelo painel `/admin`, com controle de acesso por perfil e aba.
 
---
 
## Diagrama Geral da Arquitetura
 
```mermaid
flowchart TD
  UP([Usuário público])
  ADM([Administrador / Operador])

  subgraph Cliente
    SPA[Frontend LAJE\nReact 18 + TypeScript + Vite]
    CLIENT[Cliente Supabase\nSDK]
  end

  subgraph Vercel
    CDN[Hospedagem da aplicação\nEntrega da SPA]
  end

  subgraph Supabase
    AUTH[Supabase Auth\nLogin + sessões + JWT]
    API[Supabase API\nConsultas e mutações]
    RPC[RPCs / Funções SQL\nRegras e lógica de domínio]
    DB[(Postgres\nTabelas + RLS + Migrations)]
    RT[Supabase Realtime\nAtualizações em tempo real + presença]
  end

  UP --> SPA
  ADM --> SPA
  CDN -->|Serve SPA| SPA

  SPA -->|Usa SDK| CLIENT

  CLIENT -->|Autenticação| AUTH
  CLIENT -->|Consultas e gravações| API
  CLIENT -->|Chama funções| RPC
  CLIENT -->|Inscrições realtime| RT

  AUTH -->|JWT + sessão| CLIENT
  API -->|Resposta| CLIENT
  RPC -->|Resposta| CLIENT
  RT -->|Eventos de alteração| CLIENT

  CLIENT -->|Atualiza estado| SPA

  API -->|Lê e escreve| DB
  RPC -->|Lê e escreve| DB
  DB -->|Dispara eventos| RT
```
 
---
 
## Camadas do Sistema
 
### Frontend Web
 
Tecnologias: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Radix UI, TanStack React Query.
 
O frontend é uma SPA com rotas públicas e administrativas separadas por guardas de rota:
 
- **Rotas públicas** (`/`, `/ao-vivo`, `/campeonatos`, `/agenda`, `/calendario-da-liga`) — podem ser bloqueadas individualmente ou globalmente via configuração de manutenção. Usuários admin autenticados contornam o bloqueio.
- **Rotas administrativas** (`/login`, `/admin`) — exigem autenticação válida e confirmação de acesso pelo backend (`can_access_admin_panel`).
 
Internamente, o frontend se organiza em:
 
- **Páginas por rota** — cada rota mapeia para um componente de página dedicado.
- **Componentes reutilizáveis** — UI agnóstica de domínio, construída sobre shadcn/ui e Radix.
- **Hooks de domínio** — encapsulam leitura, escrita e assinatura em tempo real por contexto (partidas, classificação, chaveamento, usuários, eventos).
- **Repositórios de domínio** — concentram as chamadas ao Supabase (queries, RPCs, inscrições), isolando o restante da aplicação dos detalhes de acesso a dados.
 
### Camada Lógica no Supabase
 
O Supabase atua como plataforma de backend do sistema, combinando:
 
- **Supabase Auth** — gerencia identidade, sessões e JWT. O sistema utiliza um fluxo de login em duas etapas, validando o estado da conta antes da autenticação e então realiza a autenticação. Suporta fluxo de primeiro acesso para definição de senha.
- **RPCs / Funções SQL** — concentram a lógica de negócio que precisa operar próxima aos dados:
  - `resolve_admin_login_state` — determina se o usuário existe e o estado da senha.
  - `can_access_admin_panel` — valida se o usuário autenticado tem acesso ao painel.
  - `complete_admin_user_password_setup` — conclui o fluxo de primeiro acesso.
  - `generate_championship_bracket_groups` — gera grupos e agenda da fase de grupos.
  - `generate_championship_knockout_for_competition` — gera o mata-mata com seeding serpentino.
  - `assign_queue_positions_for_bracket` — distribui posições de fila entre quadras e naipes.
  - `get_bracket_view` — retorna a visão consolidada da chave (grupos + mata-mata).
  - `sync_championship_season` — sincroniza temporada ativa entre campeonatos relacionados.
- **Row Level Security (RLS)** — controla o acesso a tabelas por perfil e contexto, impedindo leitura ou escrita não autorizada mesmo com acesso direto à API do Supabase.
- **Logs de auditoria** — ações administrativas relevantes (login, criação, edição, exclusão, alteração de senha, mudança de status) são registradas em tabela de logs com ator, recurso, dados anteriores e novos.
 
### Banco de Dados e Realtime
 
O banco é um Postgres gerenciado pelo Supabase, com schema versionado via migrations em `supabase/migrations`.
 
Tabelas principais do domínio:
 
| Grupo | Tabelas |
|-------|---------|
| Campeonatos | `championships`, `championship_seasons`, `championship_competitions` |
| Partidas | `matches`, `match_sets`, `match_cards` |
| Chaveamento | `championship_bracket_groups`, `championship_bracket_matches` |
| Classificação | `standings` |
| Times e esportes | `teams`, `sports`, `sport_competition_configs` |
| Eventos da liga | `league_events`, `league_event_organizers` |
| Usuários e permissões | `user_profiles`, `user_roles`, `role_permissions` |
| Configurações | `public_access_settings` |
| Auditoria | `admin_audit_logs` |
 
O Supabase Realtime monitora alterações nas tabelas do banco e propaga eventos automaticamente para os clientes inscritos. O sistema também usa Presence para contagem de visitantes online nas páginas públicas.
 
---
 
## Comunicação entre os Componentes
 
### Fluxo padrão
 
1. O usuário interage com o frontend (navega, filtra, submete formulário).
2. O hook de domínio correspondente dispara uma consulta, escrita ou chamada de função no Supabase.
3. O Supabase aplica RLS e executa a operação. Se for uma RPC, a função SQL roda no banco com as permissões do usuário autenticado.
4. A resposta retorna ao frontend, que atualiza o estado e o cache via TanStack React Query, rerenderizando os componentes afetados.
 
### Fluxo em tempo real
 
Alterações em tabelas relevantes disparam automaticamente a atualização das telas inscritas, sem necessidade de polling manual. Os principais contextos cobertos:
 
- **Partidas ao vivo** — placar, sets, cartões e status propagados em tempo real para a página `/ao-vivo` e para o painel de controle.
- **Classificação** — recalculados no banco após encerramento de partida; a tela pública recebe o evento e refaz a leitura.
- **Chaveamento** — alterações em `championship_bracket_matches` disparam atualização da visualização da chave.
- **Campeonatos e configurações** — mudanças de status ou configurações de acesso público são propagadas para todos os clientes conectados.
- **Eventos da liga** — adições e edições refletem na página `/calendario-da-liga` sem recarregamento.
 
---
 
## Diagrama do Fluxo Realtime
 
```mermaid
sequenceDiagram
  participant OP as Administrador / Operador
  participant FE as Frontend (React)
  participant API as Supabase API
  participant DB as Supabase Postgres
  participant RT as Supabase Realtime
  participant PUB as Páginas públicas / Admin
 
  OP->>FE: Atualiza placar, evento ou dado operacional
  FE->>API: Operação de escrita (inserção ou atualização)
  API->>DB: Persiste dados
  DB->>RT: Evento de alteração publicado
  RT-->>PUB: Evento entregue às inscrições ativas
  PUB->>API: Refaz consulta filtrada (campeonato / temporada / contexto)
  API->>DB: Consulta dados
  DB-->>API: Retorna dados
  API-->>PUB: Dados atualizados
  PUB-->>OP: Interface atualizada em tempo quase real
```
 
---
 
## Segurança
 
- **Autenticação** — gerenciada pelo Supabase Auth. Senhas são armazenadas de forma segura pela plataforma. O fluxo de login resolve o estado do usuário antes de solicitar credenciais, suportando primeiro acesso com definição de senha.
- **Autorização no painel admin** — dupla camada: o frontend guarda a rota, e o backend valida via `can_access_admin_panel`. O contexto de permissões do usuário (perfil, permissões por aba com níveis `nenhum`, `visualizar` ou `editar`) é resolvido via RPC após autenticação.
- **RLS** — todas as tabelas críticas têm políticas de Row Level Security que garantem que o acesso à API do Supabase respeite as permissões do usuário autenticado, independentemente do frontend.
- **Controle de acesso público** — páginas públicas podem ser bloqueadas individualmente ou de forma global via `public_access_settings`. Visitantes não autenticados recebem mensagem de manutenção; administradores autenticados contornam o bloqueio.
- **Auditoria** — ações administrativas relevantes (login, criação, edição, exclusão de partidas, times, usuários, alteração de senha, mudança de configurações) são registradas em `admin_audit_logs` com tipo de ação, recurso, id do registro, dados anteriores e novos, ator e timestamp.
 
---
 
## Princípios Arquiteturais
 
- **SPA orientada a domínio no frontend** — hooks e repositórios são organizados por domínio (partidas, classificação, chaveamento, usuários), não por tipo de arquivo. Cada domínio encapsula suas queries, mutações e assinaturas.
- **Regras críticas próximas aos dados** — operações de alta consistência (geração de chave, validação de acesso, sincronização de temporada) vivem em RPCs/funções SQL no banco, não no frontend.
- **Realtime como substituto de polling** — assinaturas `postgres_changes` eliminam requisições periódicas para dados que mudam com frequência durante operações ao vivo.
- **Separação clara entre experiência pública e operação administrativa** — rotas, guardas, hooks e layouts são inteiramente separados entre os dois contextos.
- **Filtros por contexto reduzem escopo e carga** — queries e assinaturas realtime são sempre filtradas por campeonato, temporada, esporte ou naipe conforme o contexto ativo, evitando transferir dados desnecessários.
 
---
 
## Escalabilidade e Eficiência
 
- **Subscriptions filtradas** — assinaturas Realtime são escopadas por campeonato e temporada. Nenhum cliente recebe eventos de contextos que não está visualizando.
- **Debounce em atualizações frequentes** — fluxos de placar e controle ao vivo aplicam debounce antes de persistir, reduzindo o volume de writes no banco durante operação contínua.
- **Leitura segmentada por módulo** — cada página carrega apenas os dados necessários para seu contexto. Não há uma query global de "todos os dados do campeonato".
- **Hooks específicos por domínio** — o uso de TanStack React Query com chaves de cache por domínio garante que invalidações e revalidações sejam precisas, sem rerenderizações desnecessárias em outras partes da interface.
- **Build otimizado e entrega via CDN** — o Vite gera um bundle de produção otimizado (code splitting, tree shaking) entregue pela infraestrutura global da Vercel com fallback SPA para todas as rotas.