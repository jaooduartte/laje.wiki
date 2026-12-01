# Requisitos do Sistema

## Requisitos Funcionais

### Autenticação e acesso administrativo

- O sistema solicita o identificador de acesso antes da senha, resolvendo o estado da conta antes de prosseguir.
- Se a senha estiver ativa, o usuário é direcionado para a etapa de senha e autenticado pelo mecanismo definido no backend dedicado.
- Se a senha estiver pendente, o sistema abre o fluxo de criação de senha com confirmação antes de autenticar.
- Após autenticação, o sistema valida no servidor se o usuário possui permissão real de acesso ao painel.
- Usuários autenticados sem permissão de painel são bloqueados e redirecionados com mensagem de acesso negado.
- O encerramento de sessão invalida a sessão ativa e limpa os dados do usuário na interface.
- Cada acesso bem-sucedido ao painel é registrado para fins de auditoria.

---

### Acesso público e disponibilidade

- O sistema permite bloquear o acesso público globalmente, impedindo visitantes de acessar qualquer página pública.
- O bloqueio pode ser aplicado individualmente por página: Ao Vivo, Campeonatos, Agenda e Calendário da Liga.
- Quando uma página está bloqueada, visitantes não autenticados visualizam uma mensagem de manutenção configurável.
- Administradores autenticados contornam qualquer bloqueio e acessam normalmente as páginas públicas.
- Na página inicial, links para páginas bloqueadas aparecem desabilitados com indicação visual de manutenção para visitantes não autenticados.

---

### Páginas públicas

**Home**
- Exibe links de navegação para Ao Vivo, Campeonatos, Agenda, Calendário da Liga e painel administrativo.
- Respeita configurações de bloqueio público, desabilitando links de páginas indisponíveis para visitantes.

**Ao Vivo**
- Destaca como contexto padrão o campeonato priorizado pelo status atual do sistema.
- Lista jogos segmentados por estado: ao vivo, em breve e finalizados.
- Na aba Resumo, ordena os próximos jogos pela programação operacional do dia, intercalando as quadras conforme a posição de cada partida.
- A paginação da programação reúne jogos definidos, partidas eliminatórias ainda a definir e sessões de modalidades individuais antes de separar as páginas.
- Sessões individuais são exibidas como cards da programação, tanto em Ao Vivo quanto na Agenda.
- Exibe a tabela de classificação associada ao campeonato e contexto esportivo selecionado.
- Exibe a chave do campeonato quando houver fase de mata-mata em andamento.
- Em cada posição da chave, equipes, horário e número do jogo vêm da mesma partida vinculada. Trocas de programação não alteram o lado estrutural definido para a partida na chave.
- Permite filtrar jogos por modalidade.
- Permite filtrar a classificação por esporte e naipe.
- Atualiza jogos, placar e classificação em tempo real sem recarregamento da página.
- Pode exibir informações de presença online em contextos monitorados pelo sistema.

**Campeonatos**
- Permite selecionar campeonato e navegar entre temporadas por ano.
- Exibe tabela de classificação segmentada por modalidade, naipe e divisão.
- Exibe chave completa (fase de grupos e mata-mata) com times, resultados e vencedores.
- Lista próximos jogos e resultados de jogos realizados, com filtro por time ou atlética.
- Permite filtrar por grupo quando o campeonato tiver fase de grupos.
- Exibe informações consolidadas da temporada, como campeão, quando disponíveis.

**Agenda**
- Lista jogos e sessões individuais agendadas organizados por data.
- Exibe para cada item agendado: campeonato, modalidade, naipe, divisão quando aplicável, times ou sessão individual, local, recurso/quadra, horário e placar quando disponível.
- Permite filtrar por campeonato, time, modalidade e grupo.
- Permite adicionar partidas e sessões futuras com horário confirmado ao calendário, assinando atualizações de um item, modalidade e naipe ou atlética dentro da edição do campeonato exibida. A alternativa de download `.ics` permanece disponível para dispositivos que não abrirem assinaturas `webcal`.

**Calendário da Liga**
- Lista eventos da liga organizados por mês e ano.
- Exibe para cada evento: nome, tipo, data, local e atléticas organizadoras quando houver.
- Permite filtrar por atlética organizadora, tipo de evento e pesquisa textual por nome.

**Links Públicos**
- Exibe seções e links ativos configurados no painel administrativo.
- Links podem ser globais ou filtrados por campeonato e ano; links globais continuam visíveis quando há filtros selecionados.
- A página respeita as configurações de bloqueio público.

---

### Jogos

- O sistema permite criar, editar e excluir partidas com campeonato, temporada, modalidade, naipe, divisão, times, local, quadra, data/hora de início e término previstos.
- O status da partida segue o ciclo: agendado → ao vivo → finalizado.
- O placar é registrado por pontos ou por parciais conforme a regra da modalidade.
- Quando a modalidade utiliza parciais, é possível registrar e atualizar cada parcial individualmente.
- Quando a modalidade suporta cartões, é possível registrar cartões amarelos e vermelhos por time.
- No Handebol, o sistema também permite registrar cartões azuis e penalidades de 2 minutos por time.
- Ao finalizar uma partida, a tabela de classificação e a progressão na chave são atualizadas automaticamente.
- Ao excluir uma partida, os dados derivados afetados são reconstruídos.
- A geração automática de agenda valida conflitos de horário, local e quadra, informando o administrador sobre eventuais conflitos.

---

### Classificação

- A tabela de classificação é calculada automaticamente ao finalizar partidas, sem intervenção manual.
- Ao excluir uma partida, a classificação dos times afetados é reconstruída.
- A classificação é segmentada por campeonato, temporada, modalidade, naipe e divisão.
- As regras de pontuação por vitória, empate e derrota seguem a configuração da modalidade.
- A ordenação aplica a regra de desempate definida para a modalidade no contexto do campeonato.
- Quando a modalidade suporta cartões, eles são computados nas estatísticas de classificação.
- A classificação geral oficial pode consolidar modalidades coletivas e modalidades individuais na mesma temporada.
- No filtro `Todas` do Interlaje, a classificação geral é atualizada a cada alteração das classificações de modalidade e soma os pontos efetivos exibidos em cada modalidade, incluindo a equalização de chaves com tamanhos diferentes, ao bônus de abertura; colocações finais não são adicionadas ao total.
- A classificação geral do Interlaje considera somente atléticas ativas inscritas na edição da temporada e pode ter a ordem de empates positivos definida manualmente.
- O indicador de desempate geral pendente é exibido apenas quando todas as partidas estão finalizadas e todas as sessões individuais estão finalizadas ou canceladas; se não houver empate positivo não resolvido, ele não é exibido.
- Em temporadas `UNIFIED`, o filtro de divisão não é exibido e a consulta não é restringida por divisão. Em temporadas `SEPARATED`, exibe apenas `Divisão Principal` e `Divisão de Acesso`, aplicando o recorte escolhido. Ao trocar campeonato ou temporada, o filtro é normalizado para uma opção válida.
- A prévia de movimentação de divisões fica disponível apenas para administradores após o encerramento do campeonato e quando a temporada tem política de movimentação configurada. Abrir a prévia é somente consulta; confirmar é a única ação que atualiza as divisões das atléticas e registra o histórico sazonal.
- Para Handebol, a ordenação oficial pode considerar cartões azuis e penalidades de 2 minutos conforme a regra da modalidade.

---

### Chave / Bracket

- A fase de grupos é gerada por um assistente em 13 etapas: formato da temporada, modalidades do campeonato, participantes, atléticas por modalidade, naipes, configuração de grupos, agenda, sessões das modalidades individuais, disponibilidade por modalidade, disponibilidade das atléticas, prioridade/reserva/programação das finais, sorteio dos grupos e revisão.
- O formato sazonal da temporada define se o campeonato opera com divisões separadas ou unificadas.
- O sistema valida conflitos de horário, local, recurso, quadra, disponibilidade e reserva antes de confirmar a geração.
- Na revisão final, a programação exata é calculada somente por ação manual do administrador. A criação do campeonato fica bloqueada até existir uma prévia exata válida para o payload atual e sem pendências impeditivas.
- A prévia exata é processada por um job durável, em lotes curtos e retomáveis. Fechar ou recarregar a aba não cancela o processamento; ao retornar, o administrador acompanha o estágio, o dia atual e o percentual já processado.
- Na revisão final, a prévia exata usa a mesma hierarquia visual da prévia local: dias recolhíveis, com horário, contagem de locais e quadras no cabeçalho antes da expansão, cards de local e quadra e badges de jogo, naipe, fase e divisão. Jogos da fase de grupos usam o badge “Fase de grupos”, sem badge do grupo específico. Nos jogos de grupos já concluídos pelo job, o minicard exibe as duas atléticas definidas; confrontos eliminatórios ainda sem participantes usam suas origens. Janela livre, reserva e intervalo exibem um único título, sem repetir o marcador técnico. Quando a prévia estiver desatualizada, o card superior é o único aviso exibido; o resumo não repete numeração ou fonte técnica do job. Os detalhes da cronologia continuam sob demanda ao expandir o dia; se a consulta do status não retornar dados ou o resumo agregado, os dias continuam visíveis e carregam seus detalhes ao serem expandidos. Os totais agregados do job não são exibidos como uma grade separada acima da programação.
- Em uma quadra com partidas eliminatórias, a cronologia não exibe cartões de janela livre. As origens dos classificados são apresentadas em português, como “1º do Grupo A”, “3º melhor 2º” e “Vencedor do jogo 12”. O card não exibe um aviso adicional quando a final foi programada manualmente.
- A cronologia da prévia exata deve representar uma única grade física por quadra e reproduzir os blocos configurados nas etapas anteriores: jogos, intervalos do dia, reservas de recurso, sessões individuais, blocos manuais de finais e janelas livres. Ao distribuir os jogos, deve respeitar as metas de modalidade por dia e quadra, a modalidade preferencial e o agrupamento configurado por naipe ou divisão, sem ignorar as disponibilidades reais de competições e equipes.
- O agendador exato deve respeitar `sport_match_targets` como limite de jogos da modalidade em cada quadra e dia. Entre modalidades com meta disponível no mesmo horário físico, `preferred_sport` deve ser usado como critério de prioridade, sem permitir que a ordem técnica dos identificadores decida a ocupação.
- O rascunho guarda apenas o identificador do job, as assinaturas criptográficas, a versão do algoritmo, o estado, a validade e a quantidade total de jogos. A cronologia completa permanece em tabelas privadas temporárias e cada dia é carregado somente quando expandido.
- O cálculo exato aceita somente um job ativo por campeonato e temporada. Cliques repetidos reutilizam o job equivalente, e uma alteração no payload invalida a prévia anterior.
- A revisão final mantém o resumo do job após conclusão, falha ou cancelamento, incluindo início, término e duração. O histórico mantém o início, todas as transições de etapa e a falha ou conclusão; quando o job muda para “Reorganizando slots estruturais”, registra uma única vez o horário exato da entrada nessa etapa.
- Durante a reorganização, o histórico mostra somente cada redução da quantidade de pendências, como de 4 para 3. Movimentações internas de jogos já encaixados e encaixes da programação inicial não são exibidos nessa lista.
- Jobs concluídos expiram após sete dias; jobs cancelados ou com falha preservam o diagnóstico por 24 horas. O administrador pode cancelar uma execução ativa e iniciar outra quando necessário.
- Um job com falha deve retornar um diagnóstico por jogo não alocado com confronto, modalidade, naipe, grupo, rodada e motivo técnico legível. A tela deve mostrar essas pendências mesmo quando o job não possuir `summary` final.
- Ao criar o campeonato, o banco valida novamente payload, dependências externas, versão e validade do job, copia a programação armazenada sem executar o redistribuidor pesado e confirma a assinatura final na mesma transação. Qualquer divergência causa rollback integral; repetir a criação de um job já consumido retorna a mesma edição.
- Na etapa de sorteio, cada card de modalidade, naipe e divisão começa com os grupos recolhidos; o administrador pode expandi-los individualmente sem perder o acesso ao botão de sorteio.
- Na revisão final, as prévias de cada dia começam recolhidas e podem ser expandidas individualmente pelo administrador para consultar quadras, jogos, intervalos e reservas.
- Na etapa de programação, a numeração visual dos jogos pode seguir por quadra, por modalidade e naipe, ou somente por modalidade. A sequência inclui os jogos projetados da fase eliminatória. No modo somente por modalidade, a sequência continua ao alternar entre os naipes da mesma modalidade, inclusive quando os jogos ocorrem em quadras diferentes.
- O mata-mata é gerado a partir da classificação dos grupos conforme a configuração da chave.
- O sistema pré-cria a árvore completa do mata-mata coletivo como placeholders agendados, mesmo antes de as duas atléticas de cada confronto estarem definidas.
- Quando um confronto eliminatório ainda não tem as duas atléticas conhecidas, ele permanece visível como slot `A definir` no admin e na agenda pública.
- Quando o confronto passa a ter as duas atléticas definidas, o jogo real herda a agenda planejada do placeholder sem redistribuição genérica.
- A geração do mata-mata exige que empates pendentes de resolução sejam resolvidos antes de prosseguir; a tela só considera pronto um contexto com ao menos duas atléticas distintas, e a API rejeita listas menores, inválidas ou repetidas antes de consultar o banco.
- Atualizações automáticas dos empates pendentes preservam as ordens manuais ainda não salvas enquanto a edição e os participantes selecionados continuarem válidos; falhas temporárias de consulta mantêm os últimos dados válidos.
- A progressão na chave é automática conforme os resultados das partidas são registrados.
- A chave pode incluir disputa de terceiro lugar ou outras configurações conforme o regulamento do campeonato.
- A visualização da chave é atualizada em tempo real quando resultados ou estrutura são alterados.
- A etapa de prioridade e reserva também pode programar blocos manuais de final por quadra, dia e período; a ordem entre blocos é explícita, e os naipes de cada bloco são derivados automaticamente da modalidade e divisão.
- Em `Agrupar por naipe`, com exatamente dois naipes ativos, a quadra pode alternar a prioridade depois de uma fase eliminatória exclusiva: a fase de grupos mantém a prioridade base, e a próxima fase compartilhada começa pelo outro naipe. A ordem alternada segue no mata-mata, enquanto blocos manuais de final permanecem prioritários.
- Na etapa de atléticas por modalidade, cada modalidade começa recolhida e pode ser expandida individualmente para selecionar suas atléticas.
- Na etapa de naipes, cada modalidade começa recolhida e pode ser expandida individualmente para selecionar atléticas em cada naipe.
- Os cards de dia da etapa de prioridade e reserva começam recolhidos e podem ser expandidos individualmente para configurar as quadras, metas e preferências daquele dia. O cabeçalho consolidado informa se o dia está sem pendências ou quantas pendências operacionais precisam de revisão, além da quantidade de jogos definida por modalidade em cada quadra.
- Blocos manuais de final são reservas explícitas: uma indisponibilidade configurada na etapa 9 não os remove do rascunho. Conflitos operacionais permanecem visíveis para correção antes da geração.
- A exceção de compatibilidade de quadra vale somente para `FINAL`: uma modalidade pode usar a quadra na final se houver bloco manual, mesmo sem estar habilitada ali para fase de grupos, mata-mata comum ou semifinal.
- Modalidades individuais habilitadas geram sessões próprias com slot oficial, sem depender do motor tradicional de partidas entre dois times.
- Na etapa de disponibilidade por modalidade, cada combinação de modalidade, naipe e divisão começa recolhida e pode ser expandida individualmente para configurar dias e janelas de horário.
- Na etapa de disponibilidade das atléticas, as atléticas começam recolhidas e, ao expandi-las, cada modalidade pode ser aberta individualmente para configurar seus naipes e dias disponíveis.
- Na etapa de agenda, cada dia cadastrado começa recolhido e novos dias são adicionados no cabeçalho, junto à opção de replicar os dados anteriores. Ao expandi-lo, os horários ficam em uma coluna à esquerda e os locais, quadras e bloqueios ficam à direita em telas largas; as quadras podem ocupar até três colunas e os horários de cada bloqueio são configurados verticalmente.

---

### Modalidades, times e campeonatos

- Modalidades são configuradas por campeonato em `championship_sports`, com regras de resultado, pontuação, desempate, cartões e duração padrão de partida.
- Em modalidades com resultado por sets, o W.O. configura separadamente os pontos de cada set e a quantidade de sets concedidos ao vencedor. O padrão compatível é um set; no Interlaje Voleibol, `21` pontos e `2` sets produzem W.O. de `2×0`.
- A configuração da modalidade afeta diretamente a operação ao vivo, o cálculo de classificação e a exibição pública.
- O cadastro de times e atléticas aceita nome, cidade informada livremente e divisão principal, de acesso ou sem divisão. Eles também podem ser editados, ativados e inativados. No deployment AWS, criar, editar e alterar o status usa as rotas autenticadas `POST /api/v1/teams`, `PUT /api/v1/teams/{teamId}` e `PATCH /api/v1/teams/{teamId}/active` da laje-api.
- Times podem ser criados exclusivamente para uso em eventos da liga, sem participação em jogos.
- Campeonatos possuem ciclo de vida controlado por status: planejamento, em breve, em andamento e encerrado.
- O sistema mantém a temporada corrente do campeonato, permitindo histórico por ano sem duplicar entidades.
- O formato sazonal de divisões é configurado por temporada e pode diferir entre edições do mesmo campeonato.
- Atléticas inativas permanecem no histórico, mas saem dos fluxos operacionais de criação, geração e seleção futura.

---

### Modalidades individuais

- Atletismo e Natação operam em trilha própria de provas, atletas, inscrições, sessões e classificação por modalidade.
- O cadastro de atletas é simples por campeonato, modalidade, naipe, divisão quando aplicável e atlética.
- O resultado oficial de prova é baseado em colocação final, sem exigir tempo bruto ou distância bruta nesta versão.
- As sessões individuais têm um slot oficial por dia, período e recurso, definido no wizard.
- A configuração sazonal das modalidades individuais permite definir por modalidade quantas colocações pontuam e qual pontuação cada colocação recebe.
- Apenas sessões finalizadas consolidam a pontuação oficial das modalidades individuais na classificação geral.

---

### Eventos da liga

- O sistema permite criar, editar e excluir eventos com nome, tipo, data, local e tipo de organizador.
- Eventos podem ser organizados pela LAJE ou por atléticas; quando o evento é organizado por atléticas, o sistema permite múltiplas atléticas vinculadas.
- Eventos aparecem automaticamente no Calendário da Liga em ordem cronológica após o cadastro.

### Links públicos

- Usuários com permissão de edição em Links Públicos podem criar, editar, ordenar, ativar, inativar, duplicar e excluir seções e links externos.
- Cada link aceita URL absoluta HTTP ou HTTPS e pode ser global ou associado a um ou mais pares completos de campeonato e ano.
- Seções com links dependentes não podem ser excluídas; a exclusão de um link remove também seus filtros.
- No deployment AWS, a administração de links usa as rotas da `laje-api`; no deployment Supabase, usa os RPCs legados equivalentes.

---

### Administração, usuários e auditoria

- O painel exibe apenas as abas que o perfil do usuário tem permissão de acessar.
- O nível de acesso por aba é configurável em três graus: nenhum, visualizar ou editar.
- Operações de criação, edição e exclusão são restritas a usuários com nível de edição na aba correspondente.
- O ciclo do campeonato é Em breve, Configurando campeonato, Em revisão, Em andamento e Encerrado.
- Depois da geração dos jogos, o campeonato passa automaticamente para Em revisão. Nesse estado, Jogos e Controle de jogos são visíveis para conferência, mas não permitem iniciar ou encerrar partidas, lançar placar, W.O. ou operar sessões individuais.
- Conferência de Súmula, Sorteios e Classificação só aparecem quando o campeonato está em andamento ou encerrado.
- A reprogramação da agenda só pode ser aplicada em Em revisão e exige prévia dos jogos afetados; cancelar não altera dados e uma confirmação desatualizada é recusada.
- O sistema permite criar, editar e excluir usuários administrativos com identificador, nome, perfil e senha opcional.
- Usuários criados sem senha passam pelo fluxo de primeiro acesso no próximo acesso ao sistema.
- É possível redefinir a senha de um usuário e marcar como pendente para forçar novo fluxo de primeiro acesso.
- Perfis customizados podem ser criados com configuração de nível de acesso por aba.
- Perfis críticos de sistema possuem restrições de edição.
- O painel de registros exibe o histórico de ações administrativas com tipo de ação, recurso, dados anteriores e novos, usuário responsável e data/hora.
- Os registros podem ser filtrados por tipo de ação, recurso afetado, usuário responsável e período.
- A aba de Provas Individuais permanece disponível também em preparação prévia do campeonato, pois atende cadastro de atletas, inscrições, correções e sessões individuais.

---

### Tempo real e presença

- Alterações em partidas ao vivo — placar, parciais, cartões e status — são propagadas em tempo real para as páginas públicas e outros clientes conectados.
- A tabela de classificação reflete mudanças em tempo real após o encerramento de partidas.
- A visualização da chave é atualizada em tempo real quando resultados ou estrutura são modificados.
- Alterações em campeonatos e eventos da liga são propagadas automaticamente para os clientes conectados.
- O sistema registra presença de visitantes online em contextos monitorados e pode exibir essas informações na interface.

---

## Requisitos Não Funcionais

### Arquitetura e qualidade interna

- O projeto segue organização em camadas, separando páginas por rota, componentes de interface, hooks de domínio, repositórios de acesso a dados e utilitários.
- Regras críticas de negócio — como geração de chave, validação de acesso e recalculo de classificação — devem ficar concentradas no backend dedicado.
- Todo o código utiliza tipagem estática com TypeScript, com tipos de domínio centralizados.
- Alterações de schema do banco relacional devem ser versionadas por migrations.
- Constantes, enumerações e regras de modalidade são centralizadas em módulos específicos de domínio.
- A arquitetura futura considera frontend em React com publicação na `Vercel`, backend dedicado em `Node.js + Express`, banco `PostgreSQL` e infraestrutura operacional própria para API, banco e observabilidade.

---

### Segurança

- A autenticação deve ser gerenciada pelo backend dedicado, com armazenamento seguro de credenciais.
- A autorização ao painel deve ser verificada no servidor após autenticação.
- O nível de permissão por aba deve ser resolvido e validado no backend durante o acesso ao painel e não pode ser manipulado pela interface.
- O acesso aos dados deve respeitar as regras de permissão definidas para cada perfil.
- Ações administrativas relevantes devem ser registradas em logs com ator, recurso, dados anteriores e novos e data/hora.

---

### Performance e escalabilidade

- Assinaturas ou mecanismos de atualização em tempo real devem ser escopados por campeonato e temporada, evitando que clientes recebam eventos de contextos que não estão visualizando.
- Eventos Realtime em rajada devem ser consolidados por recurso e recorte ativo, com atualização visual em até um segundo e sem consultas concorrentes para a mesma chave.
- Operações de placar e controle ao vivo aplicam intervalo de espera antes de persistir, reduzindo o volume de escritas durante operação contínua.
- Consultas e atualizações devem ser sempre filtradas por campeonato, temporada, modalidade ou naipe conforme o contexto ativo.
- A classificação coletiva permanece derivada do resultado das partidas, mas sua persistência deve atualizar apenas linhas efetivamente alteradas; alterações operacionais que não afetam o resultado não podem reconstruí-la.
- A evolução de performance deve acompanhar escritas em classificação, duração das atualizações de partidas, latência das RPCs críticas e falhas do cron, sem aumentar limites de conexão ou mascarar saturação com timeouts.
- O build de produção do frontend deve ser compatível com publicação na `Vercel`, enquanto backend e banco devem operar em infraestrutura dedicada e estável.
- Cada página deve carregar apenas os dados necessários para seu contexto, sem consultas globais de todo o campeonato.

---

### Usabilidade e experiência

- O sistema fornece feedback visual consistente nas principais operações: estados de carregamento, mensagens de erro compreensíveis e confirmações de ação.
- Estados vazios são tratados adequadamente em listagens e visualizações de dados.
- A interface é responsiva e se adapta a diferentes tamanhos de tela.
- O tema claro/escuro é aplicado automaticamente conforme a preferência do sistema operacional do usuário.
- A navegação entre páginas públicas e painel administrativo é coerente e reflete o estado de autenticação do usuário.
- Formulários incluem validação de campos com mensagens claras por campo.

---

### Consistência de dados

- A tabela de classificação e a chave são dados derivados — seu estado correto depende do estado persistido das partidas, não de inserção manual.
- A integridade relacional é garantida pelo schema do banco: jogos referenciam times, modalidades e campeonatos válidos.
- Operações administrativas e exibição pública consomem a mesma fonte de dados, garantindo coerência entre o que o operador vê no painel e o que o torcedor vê nas páginas públicas.
- A progressão da chave e a classificação devem refletir o estado real das partidas concluídas, sem defasagem manual.

---

## Observação

Os requisitos desta página devem permanecer alinhados à implementação real do sistema e ao direcionamento técnico futuro documentado para o Portfólio. Mudanças funcionais relevantes — novas modalidades, alterações no fluxo de chaveamento, novos perfis de acesso — exigem revisão correspondente desta documentação.

Requisitos normativos e institucionais, como critérios disciplinares e regras específicas de regulamentos esportivos, complementam esta página mas nem todos estão automaticamente aplicados pelo sistema. Consulte a página [Regras do Sistema](./Regras-do-Sistema) para a distinção entre regras implementadas e referências normativas.

---

*Complementar a esta página: [Funcionalidades do Sistema](./Funcionalidades-do-Sistema) · [Regras do Sistema](./Regras-do-Sistema) · [Arquitetura do Sistema](./Arquitetura)*
