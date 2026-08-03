## Arquitetura

Para a entrega do Portfólio, o LAJE é documentado como uma aplicação web com frontend React publicável na `Vercel`, backend dedicado em `Node.js + Express`, banco `PostgreSQL` e infraestrutura operacional própria para API, banco e observabilidade.

- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: `Node.js + Express` em repositório próprio (`laje-api`)
- **Persistência**: PostgreSQL
- **Infraestrutura**: frontend em `Vercel` e backend/banco em provedor dedicado
- **Tempo real**: capacidade prevista, com tecnologia ainda em definição

A arquitetura é organizada em quatro camadas principais:

- **Interface (frontend)** — renderização, interação e estado de UI
- **Backend dedicado** — autenticação, autorização, regras de negócio e contratos da API
- **Persistência (PostgreSQL)** — armazenamento das entidades e dados derivados
- **Infraestrutura** — hospedagem, deploy e operação do ambiente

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

- **Fonte única de verdade**: dados críticos são derivados diretamente do estado persistido
- **Dados derivados controlados**: standings e progressão de bracket não são editados manualmente
- **Regras no backend**: a lógica central do sistema deve ficar concentrada na API dedicada
- **Separação de responsabilidades**: frontend cuida da interface, backend coordena regras e o banco garante persistência
- **Atualização em tempo real**: permanece como capacidade planejada para a solução futura
