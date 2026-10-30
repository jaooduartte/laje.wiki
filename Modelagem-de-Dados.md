## Visão Geral

A modelagem de dados do LAJE é relacional e orientada ao domínio esportivo. Os dados sustentam tanto a operação administrativa quanto a experiência pública, cobrindo campeonatos, jogos, classificação, chaveamento, eventos da liga, usuários e configurações.

Parte relevante da lógica do sistema depende de **dados derivados**: a classificação é calculada a partir dos resultados das partidas, e a progressão da chave depende dos confrontos anteriores. Esses dados não são inseridos manualmente — são produzidos por regras de domínio aplicadas no banco.

Esta página descreve o modelo de dados do sistema. A visão arquitetural complementar pode ser consultada em [Arquitetura do Sistema](./Arquitetura), enquanto o comportamento funcional relacionado aos dados está detalhado em [Fluxos do Sistema](./Fluxos-do-Sistema) e [Requisitos do Sistema](./Requisitos-do-Sistema).

---

## Relação entre Modelagem de Dados e C4

Os dois modelos se complementam e respondem a perguntas diferentes:

- **C4 — Contexto**: quem usa o sistema e quais blocos externos participam da solução.
- **C4 — Containers**: como frontend, backend dedicado, banco e infraestrutura se comunicam.
- **C4 — Componentes**: módulos internos relevantes, como hooks, serviços, repositórios e contratos da API.
- **Diagrama ER**: como as entidades se relacionam dentro do banco PostgreSQL.

O diagrama ER complementa o C4. Ele não substitui a visão arquitetural, mas detalha a estrutura dos dados que o sistema gerencia.

---

## Visão C4 de Containers com foco em dados

```mermaid
flowchart TD
  U([Usuário / Torcedor])
  A([Administrador / Operador])

  subgraph Frontend
    FE[Frontend LAJE\nReact 18 + Vite]
  end

  subgraph Backend
    API[Backend dedicado\nNode.js + Express]
  end

  subgraph Dados
    DB[(PostgreSQL\nPersistência relacional\nEntidades de domínio)]
  end

  U --> FE
  A --> FE
  FE --> API
  API --> DB
```

> O PostgreSQL é a fonte principal de persistência das entidades de domínio. O backend dedicado concentra autenticação, regras de negócio e acesso aos dados. Atualização em tempo real permanece como capacidade futura da solução.|Autenticação| AUTH
  CLIENT -->|Consultas e mutações| API
  CLIENT -->|Chama funções de domínio| RPC
  CLIENT -->|Assinaturas realtime| RT

  API -->|Lê e escreve| DB
  RPC -->|Lê e escreve| DB
  DB -->|Dispara eventos| RT
  AUTH -->|JWT e sessão| CLIENT
  RT -->|Propaga para clientes| CLIENT
  CLIENT --> FE
```

> O Postgres é a fonte principal de persistência das entidades de domínio. RPCs executam operações de alta consistência diretamente no banco. O Realtime propaga alterações para os clientes sem polling.

---

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
  championships ||--o{ championship_sports : "configura"
  championships ||--o{ matches : "possui"
  championships ||--o{ standings : "contextualiza"
  championships ||--o{ championship_bracket_editions : "possui"

  sports ||--o{ championship_sports : "participa"
  sports ||--o{ matches : "classifica"
  sports ||--o{ standings : "segmenta"

  teams ||--o{ matches : "mandante e visitante"
  teams ||--o{ standings : "compõe"
  teams ||--o{ league_event_organizer_teams : "organiza"

  matches ||--o{ match_sets : "possui"
  matches ||--o{ match_yellow_card_players : "registra amarelos individuais"
  matches ||--o{ championship_bracket_matches : "vincula"

  championship_bracket_editions ||--o{ championship_bracket_groups : "contém"
  championship_bracket_editions ||--o{ championship_bracket_matches : "contém"

  league_events ||--o{ league_event_organizer_teams : "possui"

  admin_profiles ||--o{ admin_profile_permissions : "define permissões"
  admin_profiles ||--o{ admin_user_profiles : "atribui perfil"
```

---

## Entidades Principais

> Nesta página, alguns nomes de entidades e campos são apresentados em linguagem funcional para facilitar leitura. Quando necessário, os nomes reais do schema são citados explicitamente.

### Campeonato

Entidade central do sistema. Representa uma competição com identidade própria, podendo ter múltiplas edições ao longo dos anos.

- `id`, `code`, `name`, `status` (planejamento, em breve, em andamento, encerrado)
- `current_season_year` — ano da temporada ativa
- `uses_divisions` — indicador legado de suporte a divisões; a regra operacional sazonal é resolvida pela configuração da temporada
- `default_location` — local padrão para geração de agenda

O status do campeonato controla quais operações estão disponíveis e quais edições aparecem nas páginas públicas.

---

### Configuração sazonal do campeonato

Camada que especializa a edição anual do campeonato e substitui decisões hardcoded de formato operacional.

- `championship_season_settings` — configuração por `championship_id` e `season_year`
- `yellow_card_reset_phase` — momento único de reset disciplinar da temporada: nenhum, quartas de final ou semifinal
- `division_format` — define se a temporada opera com divisões separadas ou unificadas
- `division_settlement_mode` — define a política de fechamento sazonal e movimentação entre divisões, usada exclusivamente pelo INTERLAJE
- `principal_slots_count`, `principal_relegation_count`, `access_promotion_count` — parâmetros de movimentação sazonal exclusivos do INTERLAJE

Essa estrutura é a fonte principal de verdade para o formato da temporada ativa, inclusive no wizard, na geração e no fechamento da temporada.

### Cartões individuais e disciplina

- `match_yellow_card_players` — um registro por cartão amarelo individual, vinculado a partida, equipe e atleta do cadastro de premiações. Quando o total amarelo de uma equipe é reduzido na edição do jogo, os vínculos que excedem o novo total são removidos automaticamente.
- Cada posição de cartão é única por partida e equipe, preservando a possibilidade de haver cartões totais na súmula sem atleta associado.
- `match_red_card_players` — um registro obrigatório por cartão vermelho direto, com posição única por partida e equipe e sem permitir dois vermelhos diretos ao mesmo atleta no mesmo jogo.
- A consulta disciplinar é derivada dos registros individuais, dos jogos encerrados e da configuração sazonal. Ela calcula totais históricos, amarelos vigentes, vermelhos diretos, vermelhos por acúmulo, suspensão pendente ou cumprida e próxima partida sem duplicar estatísticas em tabela própria.

---

### Modalidade / Esporte

A modalidade representa a base esportiva do sistema e influencia diretamente a operação das partidas e o cálculo da classificação.

- `sports` representa a modalidade base do sistema, com identidade própria e uso transversal entre campeonatos.
- Regras operacionais e competitivas por contexto, como pontuação, critérios de desempate, suporte a cartões ou parciais, podem ser definidas na associação entre campeonato e modalidade.
- Essa associação ocorre em estruturas como `championship_sports`, que especializam a modalidade dentro de um campeonato específico.

---

### Time / Atlética

Base de participantes do sistema. Usada em jogos, chaveamento e eventos.

- `name`, `city`, `division`, `is_active`
- Times podem ser criados exclusivamente para uso em eventos da liga, sem participação em jogos.

`is_active` controla a disponibilidade prospectiva da atlética nos fluxos operacionais. Atléticas inativas mantêm histórico, mas deixam de aparecer em novos seletores de geração, criação de jogos e configuração de campeonatos.

---

### Jogo

Entidade operacional central. Conecta campeonato, modalidade, times, local e resultado.

- `championship_id`, `season_year`, `sport_id`, `naipe`
- `home_team_id`, `away_team_id`
- `location`, `court_name`, `scheduled_date`, `start_time`, `end_time`
- `status` — agendado, ao vivo, finalizado
- `home_score`, `away_score`
- `home_penalty_score`, `away_penalty_score` — placar da disputa de pênaltis somente quando um mata-mata empatado de Futebol Society, Beach Soccer ou Futsal exige vencedor; esses valores definem o vencedor oficial sem alterar os gols regulamentares.
- Sets e cartões podem ser registrados em estruturas associadas quando a modalidade exige.
- Em Handebol, também podem existir agregados como `blue_cards` e `two_minute_penalties` por time na partida.

---

### Classificação

Entidade **derivada**. Calculada automaticamente a partir dos jogos concluídos — não é inserida ou editada manualmente.

- `championship_id`, `season_year`, `sport_id`, `naipe`, `team_id`
- `played`, `wins`, `draws`, `losses`
- `goals_for`, `goals_against`, `goal_diff`
- `points`, `yellow_cards`, `red_cards`
- Para Handebol, agregados adicionais como `blue_cards` e `two_minute_penalties`

Recalculada ao finalizar ou excluir partidas. A ordenação aplica os critérios de desempate configurados no esporte.

A classificação não deve ser tratada como cadastro manual. Seu estado válido depende exclusivamente dos resultados persistidos e das regras aplicadas no domínio.

---

### Chave / Bracket

Estrutura **operacional e derivada**. Organizada em edição → grupos → confrontos.

- `championship_bracket_editions` — âncora da chave por campeonato e temporada
- `championship_bracket_groups` — grupos da fase de grupos com times, slots e classificados
- `championship_bracket_matches` — confrontos do mata-mata com referências a times ou posições de grupo
- `championship_bracket_location_templates` e tabelas auxiliares — catálogo global de locais e recursos reutilizável entre campeonatos

A fase de grupos é gerada pelo assistente de chaveamento. O mata-mata é gerado a partir da classificação dos grupos, com seeding serpentino. A progressão é automática conforme os resultados.

O setup da chave também persiste agenda, janelas reais de disponibilidade por modalidade e por atlética, sessões individuais, reservas de recurso e programação manual de finais. Os períodos globais continuam serializados apenas como camada de compatibilidade para payloads e rotinas legadas.

Nos confrontos de mata-mata, `championship_bracket_matches` também pode carregar agenda planejada no próprio slot, independentemente da existência de um `match_id` real. Esse planejamento suporta placeholders visíveis ao admin e ao público enquanto as equipes classificadas ainda não foram resolvidas.

Campos planejados relevantes incluem:

- `planned_scheduled_date`
- `planned_period`
- `planned_scheduled_slot`
- `planned_queue_position`
- `planned_start_time`
- `planned_end_time`
- `planned_location_group_id`
- `planned_court_group_id`
- `planned_location_name`
- `planned_court_name`

Quando o confronto passa a ter as duas equipes conhecidas, o `match` real herda essa agenda planejada em vez de ser redistribuído genericamente.

---

### Disponibilidade e agenda do campeonato

Estruturas operacionais usadas na geração do campeonato e no agendamento das modalidades.

- `competition_date_availability` — disponibilidade autoritativa por competição coletiva em cada data, com `mode = FULL_DAY | CUSTOM | UNAVAILABLE` e janelas opcionais
- `team_competition_date_availability` — disponibilidade autoritativa por atlética dentro de cada competição/data, no mesmo formato de janelas reais
- `championship_schedule_periods` ou estrutura equivalente no setup — períodos globais por dia, mantidos como compatibilidade temporária
- `championship_competition_period_availability` — fallback legado de disponibilidade por competição coletiva (`modalidade + naipe + divisão/null`)
- `championship_team_competition_availability` — fallback legado de disponibilidade por atlética dentro de cada competição
- `championship_bracket_location_templates` — catálogo global de locais com recursos/quadras e modalidades compatíveis
- `resource_locks` e estruturas derivadas do setup — reservas opcionais ou bloqueios duros por recurso, dia e período
- `knockout_program_blocks` — blocos manuais de `FINAL` por data, período, recurso, modalidade, escopo de divisão, sequência de naipes derivada automaticamente e ordem de exibição

Essas estruturas compõem a base da agenda gerada automaticamente, da redistribuição operacional e da prévia transacional do wizard. Para jogos coletivos, o backend prioriza as matrizes por data; o modelo por período só é consultado quando as janelas novas não estiverem presentes.

Jogos podem receber uma exceção operacional de agenda pelos campos `is_manual_schedule_override`, `manual_schedule_override_reason` e `manual_schedule_override_notes`. A exceção registra o motivo da realocação, protege data, local, quadra e horário contra sobrescrita automática e é auditada pelo log administrativo de alterações de jogos. A realocação pode antecipar `championship_bracket_days.start_time`; esse limite continua pertencendo à data, enquanto a reorganização imediata é restrita à quadra de destino.

Jogos aguardando nova decisão de agenda usam `is_pending_manual_relocation`, motivo, observação, autor/data, `pending_manual_relocation_previous_schedule` e `pending_manual_relocation_previous_label`. Enquanto a marca está ativa, os campos de programação do jogo permanecem nulos e o registro é excluído das consultas e da redistribuição operacional; modalidade, naipe e participantes não são alterados. A aplicação de uma realocação manual limpa esses campos na mesma transação.

O encaixe individual em slot não adiciona campos persistidos a `matches`. A prévia retorna identificadores opacos de slots calculados a partir da programação vigente; a aplicação recebe a revisão esperada, recalcula o slot e grava somente a partida selecionada e os jogos agendados posteriores que precisem ser reposicionados. Jogos selecionados recebem a mesma proteção de exceção manual da realocação emergencial e, se estavam aguardando realocação, têm a retenção limpa na transação.

---

### Modalidades individuais

Conjunto de entidades usado por Atletismo e Natação, separado do motor tradicional de partidas.

- `championship_individual_sessions` — sessão operacional única por modalidade, naipe e divisão quando aplicável
- `championship_individual_events` — provas oficiais vinculadas a uma sessão
- `championship_individual_event_entries` — registros por prova. Provas individuais referenciam atlética, atleta e raia; para campo, armazenam três tentativas e a melhor marca derivada.
- `championship_individual_event_entry_members` — quatro titulares efetivos de cada registro de revezamento
- `championship_individual_team_standings` — pontuação agregada por atlética dentro da modalidade individual
- `championship_award_players` — cadastro reutilizado pela modal operacional, limitado a 18 atletas por atlética, modalidade e naipe
- `championship_competition_team_disqualifications` — desclassificação irreversível de atlética por campeonato, temporada, modalidade, naipe e divisão; é compartilhada entre modalidades coletivas e individuais

Resultados de provas registram a métrica canônica por inscrição: milissegundos para provas cronometradas e três tentativas em centímetros para arremesso ou salto. A colocação e os pontos são derivados da métrica; W.O. e desclassificação não recebem colocação nem pontuação. Ao exceder quatro provas na mesma modalidade e naipe, o atleta é desclassificado de todas as participações, inclusive revezamento, e a classificação é recalculada. A desclassificação da atlética prevalece sobre novos cadastros e lançamentos; ao ser aplicada, invalida os registros existentes do recorte e preserva uma linha zerada na classificação. Sessões e provas oficiais são sincronizadas automaticamente ao salvar a configuração.

---

### Movimentação sazonal de divisões

Histórico administrativo que registra promoção, rebaixamento ou realocação de atléticas ao final da temporada.

- `championship_season_division_movements`
- `team_id`, `season_year`, `previous_division`, `next_division`
- `source_division`, `ranking_position`, `rule_code`
- `confirmed_by`, `confirmed_at`

Essa estrutura garante que o fechamento sazonal preserve histórico e não reescreva retroativamente classificações antigas.

---

### Usuário Administrativo e Perfil

Controla quem acessa o painel e com qual nível de permissão.

- `admin_profiles` — perfis administrativos disponíveis no sistema
- `admin_profile_permissions` — nível de acesso por aba e funcionalidade
- `admin_user_profiles` — associação entre usuário administrativo e perfil
- `user_roles` — papéis globais utilizados no controle de acesso

Perfis e permissões definem o nível de acesso ao painel e podem incluir restrições adicionais de edição conforme as regras de segurança implementadas no sistema.

---

### Evento da Liga

Representa eventos institucionais da liga além dos jogos.

- `name`, `event_type`, `organizer_type`, `date`, `location`
- `league_event_organizer_teams` — times associados como organizadores do evento

Alimenta diretamente o Calendário da Liga.

Feriados e datas especiais podem ser tratados em estruturas específicas de calendário, separadas da entidade de eventos da liga.

---

### Configurações Públicas

Entidade de **configuração operacional**. Controla a visibilidade do sistema para visitantes.

- `public_page_access_settings` — estrutura responsável por controlar bloqueios globais e por página
- `global_block` — bloqueia todo o acesso público
- `block_live`, `block_championships`, `block_agenda`, `block_calendar` — bloqueio por página
- `maintenance_message` — mensagem exibida quando uma página está bloqueada
- `announcement_message` — versão em texto simples do aviso global, preservada para compatibilidade
- `announcement_content` — conteúdo estruturado do aviso, com segmentos de texto e marcas de negrito, itálico e sublinhado
- `announcement_type` — tipo visual do aviso: `IMPROVEMENT`, `NOTICE` ou `PROBLEM`

Administradores autenticados contornam os bloqueios.

---

### Log Administrativo

Entidade de **auditoria**. Registra ações relevantes realizadas no painel.

- `action_type` — criação, edição, exclusão, acesso, alteração de senha, etc.
- `resource_type`, `resource_id` — recurso afetado
- `previous_data`, `new_data` — quando aplicável, registram o estado anterior e o estado resultante da operação
- `actor_user_id` — referência ao usuário autenticado responsável pela ação
- `created_at`

---

## Relacionamentos Principais

- Um **campeonato** possui múltiplos jogos, modalidades configuradas e uma ou mais edições de chave.
- A associação entre campeonato e modalidade (`championship_sports`) carrega regras próprias, como pontuação e desempate específicos por contexto competitivo.
- A **configuração sazonal** especializa o campeonato por temporada, definindo formato de divisões, critérios de fechamento e parâmetros da edição vigente.
- **Jogos** referenciam campeonato, ano de temporada, modalidade e dois times. O resultado dos jogos impacta diretamente a classificação.
- A **classificação** é derivada dos jogos concluídos. Não existe como entidade autônoma — depende integralmente do estado das partidas.
- O **bracket** depende da edição do campeonato. A fase de grupos gera confrontos; o mata-mata é gerado a partir da classificação dos grupos, com progressão automática.
- **Modalidades individuais** possuem trilha própria de sessões, provas, inscrições e standings, mas ainda alimentam a classificação oficial da temporada.
- **Eventos da liga** são independentes dos jogos e da estrutura de campeonatos, embora compartilhem o contexto institucional da liga.
- **Perfis e permissões** regulam o acesso ao painel. Cada usuário tem um perfil que define visibilidade e capacidade de edição por aba.
- **Logs administrativos** rastreiam alterações em todos os recursos críticos, com referência ao ator e ao estado anterior e posterior.

---

## Dados Derivados

A classificação e a chave são os principais exemplos de dados derivados no sistema:

- A **classificação** não é inserida manualmente. Ela é calculada com base nos resultados persistidos das partidas e nas regras de pontuação da modalidade. Ao encerrar uma partida, as estatísticas dos times envolvidos são recalculadas. Ao excluir uma partida, a classificação afetada é reconstruída.
- A **chave** parte de uma geração inicial (fase de grupos criada pelo assistente) e evolui conforme os jogos são concluídos. O mata-mata é gerado a partir da classificação dos grupos e não pode ser gerado enquanto houver empates pendentes de resolução.
- A **classificação efetiva do campeonato** pode combinar dados derivados de partidas coletivas e sessões individuais finalizadas.

Dados derivados não devem ser tratados como cadastro manual. A integridade desses dados está vinculada às regras de domínio aplicadas no banco via RPCs e funções SQL.

---

## Regras de Integridade

- Jogos devem referenciar campeonato, modalidade e times válidos e existentes no sistema.
- As regras da modalidade (pontuação, parciais, cartões) influenciam o que pode ser registrado em uma partida e como a classificação é calculada.
- A classificação deve refletir o estado persistido das partidas — atualizações manuais diretas na tabela não são o mecanismo esperado.
- A progressão da chave no mata-mata depende dos confrontos anteriores. Confrontos não concluídos bloqueiam a progressão.
- Permissões administrativas dependem do perfil associado ao usuário administrativo e são validadas no servidor a cada sessão.
- As configurações de acesso público afetam a disponibilidade das páginas para visitantes não autenticados.

---

## Versionamento e Evolução

O schema do banco é versionado por migrations em `supabase/migrations`. Cada alteração estrutural — criação de tabelas, colunas, funções ou políticas RLS — é registrada como um arquivo de migração sequencial.

A evolução do banco acompanha a evolução funcional do sistema. Quando entidades centrais mudarem, os diagramas ER e a documentação de arquitetura devem ser revisados para permanecerem alinhados com o estado real do código.

---

## Páginas relacionadas

- [Arquitetura do Sistema](./Arquitetura)
- [Fluxos do Sistema](./Fluxos-do-Sistema)
- [Requisitos do Sistema](./Requisitos-do-Sistema)
- [Histórias de Usuário](./Hist%C3%B3rias-de-Usu%C3%A1rio)
