## Arquitetura

O LAJE é uma aplicação web baseada em frontend React com integração direta a serviços do Supabase, sem backend intermediário dedicado.

- **Frontend**: React 18 + TypeScript + Vite, hospedado na Vercel
- **Autenticação**: Supabase Auth
- **Persistência**: Supabase Postgres
- **Lógica de domínio**: funções SQL, triggers e RPCs executadas no banco
- **Tempo real**: Supabase Realtime e Presence

A arquitetura é organizada em três camadas principais:

- **Interface (frontend)** — renderização, interação e estado de UI
- **Domínio (RPCs e regras no banco)** — validações e regras de negócio
- **Persistência (Postgres)** — armazenamento das entidades e dados derivados

Não há backend separado: o frontend se comunica diretamente com o Supabase para autenticação, leitura, escrita e execução de regras.

---

## Domínio do Sistema

### Entidades principais

- Campeonato (`championships`)
- Modalidade / Esporte (`sports` + `championship_sports`)
- Time / Atlética (`teams`)
- Jogo (`matches`)
- Classificação (`standings`)
- Chave / Bracket (`championship_bracket_*`)
- Evento da Liga (`league_events`)
- Usuário Administrativo e Perfil (`admin_profiles`, `admin_user_profiles`)

A dimensão de tempo não é uma entidade isolada: ela é representada por `season_year` no contexto de jogos, classificação e chaveamento.

---

### Relacionamentos

- Um **campeonato** configura múltiplas modalidades por meio de `championship_sports`
- Jogos são contextualizados por campeonato, temporada (`season_year`), modalidade e naipe
- Times participam de jogos e podem atuar como organizadores de eventos da liga
- A **classificação** é derivada dos resultados dos jogos concluídos
- A **chave (bracket)** é gerada a partir da configuração do campeonato e evolui com base nos resultados

---

## Modelagem de Dados

### Estruturas principais

- **Jogos (`matches`)**
  - campeonato, temporada (`season_year`), modalidade e naipe
  - times (mandante e visitante)
  - placar (`home_score`, `away_score`)
  - sets, quando aplicável
  - cartões, quando aplicável
  - status (agendado, ao vivo, finalizado)
  - local, quadra e horários

- **Classificação (`standings`)**
  - time, campeonato, temporada, modalidade e naipe
  - jogos disputados (`played`)
  - vitórias, empates, derrotas
  - gols pró, gols contra, saldo
  - pontos
  - cartões, quando aplicável

- **Usuários administrativos**
  - perfil (`admin_profiles`)
  - permissões por aba (`admin_profile_permissions`)
  - associação usuário-perfil (`admin_user_profiles`)
  - status de senha, contexto de acesso e atividade recente
  - auditoria de ações (`admin_action_logs`)

---

## Regras de Negócio

### Classificação

- Atualizada automaticamente ao finalizar ou excluir partidas
- Depende das regras da modalidade (pontuação, critérios de desempate, cartões)
- Reflete diretamente o estado persistido das partidas

### Jogos

- Podem operar por pontos ou por sets, dependendo da modalidade
- Podem registrar cartões, quando aplicável
- Alterações impactam automaticamente classificação e chave

### Chave (Bracket)

- Estruturada em fase de grupos e mata-mata
- Gerada a partir da configuração do campeonato
- Atualizada automaticamente conforme os resultados e a progressão dos confrontos
- Suporte a disputas adicionais (como terceiro lugar) conforme configuração

---

## Princípios do Sistema

- **Fonte única de verdade**: dados críticos são derivados diretamente do estado persistido (ex.: classificação e chave)
- **Dados derivados controlados**: standings e progressão de bracket não são editados manualmente
- **Regras no domínio**: lógica central aplicada via RPCs e funções SQL no banco
- **Separação de responsabilidades**: frontend cuida da interface, banco executa regras e garante consistência
- **Atualização em tempo real**: mudanças propagadas via Supabase Realtime para clientes conectados
