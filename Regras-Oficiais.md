## Objetivo

Esta página centraliza as regras institucionais e operacionais que impactam o comportamento do sistema LAJE.

Parte dessas regras já está implementada diretamente no software — como cálculo de classificação, controle de status de campeonato, geração de chave e permissões de acesso. Outra parte funciona como referência normativa: orienta decisões de produto e evolução futura, mas ainda não está integralmente automatizada no sistema.

A distinção entre os dois casos está explícita ao longo desta página.

---

## Fontes de Regra

### Regulamento CLV

O Regulamento da Copa Laje de Verão define a estrutura competitiva da principal edição do campeonato: modalidades participantes, formato de grupos, critérios de classificação, regras de pontuação por esporte e políticas de desempate.

As definições desse regulamento são a origem direta das configurações de modalidade, pontuação e critérios de desempate disponíveis no sistema. A estrutura de grupos, o formato do mata-mata e as regras de progressão refletem as decisões registradas nesse documento.

> Parte dessas regras está implementada como comportamento automatizado. Outra parte — como regras específicas de WO ou punições pontuais por edição — pode existir como norma vigente sem estar integralmente modelada no sistema.

---

### Regimentos e regulamentos esportivos aplicáveis

Cada modalidade praticada no campeonato pode ter regras específicas derivadas de regulamentos esportivos próprios (beach soccer, beach tennis, futevôlei, vôlei de praia). Essas regras influenciam:

- o formato de pontuação (pontos ou parciais)
- o uso de sets e parciais
- a aplicação de cartões
- critérios de desempate específicos por esporte

O sistema permite configurar essas regras por modalidade via `championship_sports`. A fidelidade da configuração ao regulamento esportivo oficial é responsabilidade do operador que configura o campeonato.

---

### Regimento Interno

O Regimento Interno da LAJE define condutas, penalidades, WOs e regras disciplinares aplicáveis às atléticas e atletas participantes.

> Essas regras são referência normativa. O sistema não possui, atualmente, um módulo autônomo de gestão disciplinar ou aplicação automática de penalidades. Registros relacionados a condutas ou punições específicas são tratados fora do sistema ou refletidos manualmente nos dados quando aplicável.

---

### Estatuto LAJE

O Estatuto define a estrutura organizacional da liga, os papéis institucionais, as responsabilidades das atléticas e os mecanismos de governança.

> O Estatuto é base normativa institucional. Seu conteúdo não está diretamente modelado como entidades ou comportamentos automatizados no sistema — ele orienta decisões sobre quem pode administrar o sistema, como os campeonatos são organizados e quais atléticas participam.

---

## Regras já refletidas no sistema

### Campeonatos

- O campeonato possui um ciclo de vida controlado por status: **planejamento**, **em breve**, **em andamento** e **encerrado**.
- O status determina quais campeonatos aparecem como ativos nas páginas públicas e quais operações estão disponíveis no painel.
- Campeonatos podem usar ou não divisões, o que afeta a segmentação de times e a exibição de classificação.
- A temporada é representada por `season_year` dentro do campeonato e dos jogos, permitindo histórico por edição sem duplicar entidades.

---

### Modalidades e configuração competitiva

- Cada modalidade é configurada por campeonato na entidade `championship_sports`, podendo ter regras distintas entre edições.
- A regra de resultado pode ser por **pontos** (gols) ou por **parciais** (sets), definindo como o placar é registrado e como a classificação é calculada.
- Quando a modalidade usa parciais, o sistema permite registrar e atualizar cada parcial individualmente durante a operação ao vivo.
- O suporte a **cartões amarelos e vermelhos** é configurável por modalidade e afeta o registro durante a partida e o cálculo de classificação.
- A pontuação por resultado (vitória, empate, derrota) é definida por modalidade e aplicada automaticamente no cálculo de classificação.
- Os **critérios de desempate** seguem a regra definida para a modalidade no contexto do campeonato (pontos, saldo, gols pró, confronto direto, cartões, etc.).
- A duração padrão da partida é usada na geração automática de agenda.

---

### Jogos

- Todo jogo deve estar vinculado a um campeonato, temporada, modalidade, naipe e dois times.
- O naipe é obrigatório e afeta a segmentação da classificação e da chave.
- A divisão é usada quando o campeonato opera com divisões, diferenciando confrontos e classificações por nível.
- O status da partida segue o ciclo: **agendado → ao vivo → finalizado**.
- O placar é registrado por pontos ou por parciais conforme a regra da modalidade.
- Cartões são registrados por time quando a modalidade suporta.
- Ao finalizar uma partida, a classificação é recalculada automaticamente e a progressão na chave é atualizada.
- Ao excluir uma partida, os dados derivados afetados são reconstruídos.
- A geração automática de agenda valida conflitos de horário, local e quadra, exibindo mensagens de conflito ao administrador.

---

### Classificação

- A classificação é **derivada** dos resultados das partidas. Não é inserida manualmente.
- É recalculada automaticamente ao finalizar ou excluir partidas.
- É segmentada por campeonato, temporada, modalidade, naipe e divisão.
- As regras de pontuação e os critérios de desempate seguem a configuração da modalidade no campeonato.
- A ordenação respeita a regra de desempate aplicada à modalidade no campeonato.
---

### Chave / Bracket

- A estrutura da chave é gerada a partir da configuração do campeonato por um assistente em etapas.
- A **fase de grupos** define times, grupos, agenda, locais e quadras. O sistema valida conflitos antes de confirmar a geração.
- O **mata-mata** é gerado a partir da classificação dos grupos conforme a configuração da chave. Empates pendentes de resolução bloqueiam a geração.
- A chave progride automaticamente conforme os resultados das partidas são registrados.
- A configuração da chave pode incluir disputa de terceiro lugar ou outras definições conforme o regulamento do campeonato.
- A visualização da chave é atualizada em tempo real quando resultados ou estrutura são alterados.

---

### Acesso e operação administrativa

- O acesso ao painel exige autenticação válida via Supabase Auth e confirmação de permissão real no servidor.
- Usuários com senha pendente passam pelo fluxo de primeiro acesso antes de acessar o painel.
- Cada usuário tem um perfil com permissões por aba: **nenhum**, **visualizar** ou **editar**.
- Apenas abas com nível diferente de "nenhum" aparecem para o usuário.
- Operações sensíveis — como alterar placar ao vivo, encerrar partidas e editar configurações públicas — exigem nível de edição na aba correspondente.
- O contexto de permissões é validado pelo backend durante o acesso ao painel.

---

### Acesso público

- O acesso às páginas públicas pode ser bloqueado **globalmente** ou **por página** (Ao Vivo, Campeonatos, Agenda, Calendário da Liga).
- Visitantes não autenticados em páginas bloqueadas visualizam uma mensagem de manutenção configurável.
- Administradores autenticados contornam os bloqueios e acessam normalmente as páginas públicas.
- As configurações de bloqueio são gerenciadas na aba de Configurações do painel, restrita a usuários com permissão de edição.

---

### Eventos da liga

- Eventos podem ser organizados pela **LAJE** ou por **atléticas**; quando o evento é do tipo organizado por atléticas, o sistema permite múltiplas atléticas vinculadas ao evento.
- Cada evento tem tipo, data, local e organizador definidos.
- Eventos aparecem no Calendário da Liga em ordem cronológica.
- Times podem ser cadastrados exclusivamente para fins de organização de eventos, sem participação em jogos.

---

## Regras normativas ainda não totalmente automatizadas

Nem toda norma institucional está integralmente modelada no sistema como comportamento automatizado. As seguintes categorias existem como referência normativa, mas sua aplicação pode depender de intervenção manual ou de evolução futura do sistema:

- **Punições disciplinares** — cartões e infrações registrados em partidas impactam a classificação quando configurados. Punições administrativas mais complexas, suspensões ou penalidades por conduta fora de jogo não possuem módulo autônomo no sistema atual.
- **WOs específicos** — o sistema controla o status das partidas, mas critérios detalhados de WO (como tempo de tolerância, ausência mínima de jogadores por esporte) não estão automatizados como validação de sistema.
- **Regulamentos esportivos muito específicos** — regras técnicas muito granulares de cada modalidade (como regras de serviço no beach tennis ou formação mínima no futevôlei) são referência do regulamento oficial, não validação automática do sistema.
- **Governança e elegibilidade** — critérios de elegibilidade de atletas, vínculos com atléticas e regras de participação definidos no Regimento Interno ou Estatuto são responsabilidade operacional da liga, não verificação automatizada do sistema.

---

## Impacto no Sistema

As regras descritas nesta página afetam diretamente os seguintes comportamentos do sistema:

- **Geração de jogos** — configuração de modalidade, naipe, divisão, agenda e validação de conflitos.
- **Classificação** — cálculo automático por modalidade com pontuação e desempate configurados.
- **Chave** — geração de grupos, mata-mata e progressão conforme regulamento do campeonato.
- **Permissões** — quem pode acessar o painel, quais abas visualiza e quais operações pode executar.
- **Eventos da liga** — organização, tipos de evento e vinculação de atléticas.
- **Visibilidade pública** — bloqueio global ou por página com mensagem de manutenção.
- **Comportamento operacional do admin** — restrições de edição em operações sensíveis como controle ao vivo e encerramento de partidas.

---

## Princípio de Consistência

O sistema deve refletir as regras oficiais aplicáveis ao campeonato em operação. A lógica implementada não deve divergir da norma vigente — quando houver atualização regulatória, tanto a documentação quanto a configuração do sistema devem ser revisadas em conjunto.

Configurações de modalidade, pontuação e critérios de desempate são o ponto de entrada para alinhar o sistema ao regulamento de cada edição. Alterações no regulamento que impactem a estrutura de dados ou o comportamento automatizado do sistema devem ser tratadas como evoluções funcionais, com as devidas migrações e testes.

---

Complementar a esta página: *Complementar a esta página: [Requisitos Funcionais e Não Funcionais](./Requisitos-Funcionais-e-Nao-Funcionais) · [Funcionalidades do Sistema](./Funcionalidades-do-Sistema)*