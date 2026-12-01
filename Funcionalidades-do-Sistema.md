## Área Pública

### Home

Porta de entrada do sistema. Apresenta a navegação principal e respeita integralmente as regras de acesso público configuradas pelo admin.

- Exibe links de navegação para Ao Vivo, Campeonatos, Agenda, Calendário da Liga e painel administrativo.
- Páginas bloqueadas por manutenção aparecem com links desabilitados e indicação visual do estado para visitantes não autenticados.
- Administradores autenticados visualizam todos os links ativos, independentemente do bloqueio configurado.
- Indica o estado de sessão do usuário no cabeçalho.
- Exibe os melhores desempenhos pela pontuação oficial acumulada no histórico do campeonato selecionado, incluindo bônus gerais que componham a classificação.
- O ranking de atléticas com mais jogos contabiliza partidas cadastradas no histórico, nos estados agendado, ao vivo e encerrado.
- Nos destaques históricos, a maior diferença em vitória informa ano, campeonato e modalidade; sua unidade acompanha a regra da modalidade, como pontos no basquete, sets no vôlei e gols nas demais partidas por gols.

---

### Ao Vivo

Principal vitrine operacional do sistema durante a realização de partidas. Agrega em um único lugar o que está acontecendo no campeonato em tempo real.

- Destaca o campeonato com status ativo como contexto padrão da visualização.
- Lista jogos segmentados por status: ao vivo, em breve e finalizados.
- Exibe classificação associada ao campeonato e contexto esportivo selecionado.
- Exibe chaveamento relacionado quando o campeonato tiver fase de mata-mata em andamento.
- Permite filtrar jogos por modalidade e naipe.
- Permite filtrar a classificação por esporte e naipe.
- Atualiza jogos, placar e classificação em tempo real sem necessidade de recarregar a página. No backend AWS, a página consulta a lista filtrada de partidas ao vivo a cada 30 segundos e reutiliza esse payload quando detecta uma mudança; sem mudança, mantém os dados atuais. Mudanças de placar atualizam os cards ao vivo, enquanto entradas ou saídas do estado ao vivo também atualizam a agenda, o contexto operacional e o chaveamento. O chaveamento mantém uma atualização de segurança a cada 90 segundos.
- Exibe contagem de visitantes online quando a funcionalidade de presença estiver ativa.

---

### Campeonatos

Visão institucional e histórica de cada campeonato. Permite acompanhar a edição vigente e consultar temporadas anteriores.

- Permite selecionar campeonato e navegar entre temporadas por ano.
- Exibe classificação segmentada por modalidade, naipe e divisão conforme o campeonato.
- Na classificação por grupos, após selecionar modalidade e naipe, considera somente partidas da fase de grupos. A classificação geral da modalidade soma os pontos das partidas concluídas na fase de grupos e nas eliminatórias.
- Exibe chaveamento completo (fase de grupos e mata-mata) com times, resultados e vencedores por temporada.
- Lista próximos jogos agendados e resultados de jogos já realizados.
- Permite filtrar resultados e classificação por time ou atlética.
- Permite filtrar por grupo quando o campeonato tiver fase de grupos.
- Exibe informações de campeão e vice quando disponíveis para a temporada selecionada.
- A aba **Campeões** mostra somente os pódios concluídos da temporada atual do campeonato; se ainda não houver final concluída nessa temporada, exibe o estado sem campeões mesmo que temporadas anteriores tenham resultados.
- A aba pública **Cartões** fica entre **Classificação** e **Campeões** e apresenta o histórico individual por atleta e partida, incluindo cartões amarelos, vermelhos diretos e situação disciplinar. Ela permite filtrar por temporada, modalidade, naipe, divisão quando a temporada usa divisões separadas, atlética, atleta e somente suspensos, além de ordenar por nome, cartões ou suspensão. As opções de modalidade, naipe e atlética são formadas somente pelos registros individuais de cartões existentes no recorte selecionado.
- Na Agenda pública, a troca de modalidade ou de outro filtro preserva cabeçalho, abas e controles visíveis; somente a área dos cards de jogos e sessões exibe skeleton durante a atualização do recorte. Os filtros usam largura mínima responsiva e ocupam o espaço livre da linha quando algum controle não se aplica ao campeonato.

---

### Agenda

Organiza os jogos do calendário competitivo para facilitar o planejamento do público e da operação.

- Lista jogos e sessões individuais agendadas organizados por data.
- Exibe para cada item: campeonato, modalidade, naipe, divisão quando aplicável, times ou sessão individual, local, recurso/quadra, horário previsto e placar quando disponível.
- Permite filtrar por campeonato, time, modalidade e grupo.
- Ao filtrar por atlética, uma sessão individual de Atletismo ou Natação só aparece quando a atlética ainda é participante elegível no mesmo recorte de modalidade, naipe e divisão. Atléticas desclassificadas não veem a sessão daquele recorte, tanto na Agenda pública quanto na lista administrativa de jogos.
- Considera a divisão dos times quando o campeonato utiliza divisões.

### Reprogramar agenda (Admin)

- A área administrativa é organizada em Agenda, Sessões individuais, Classificação para o mata-mata, Prioridades de quadra e Prioridades do mata-mata.
- A aba **Reprogramar agenda** só é exibida quando o campeonato está **Em revisão**; em qualquer outro status, ela não aparece na navegação administrativa.
- As abas usam o mesmo indicador deslizante de seleção do painel administrativo.
- A aba Agenda reproduz a distribuição da etapa 7 de Agenda: em cada dia expansível, a coluna lateral concentra início, fim e os campos de início e fim do intervalo geral, que permanecem visíveis mesmo sem intervalo configurado; não há ação para incluir um novo intervalo geral. Os horários são exibidos e editados em `HH:mm`, sem segundos. Os intervalos específicos ficam dentro do card da respectiva quadra, em uma grade de até três colunas. O cabeçalho inteiro alterna a expansão e, recolhido, resume os horários em `HH:mm` e os intervalos configurados. Dias, locais e quadras não podem ser incluídos ou removidos nessa etapa; o botão para salvar os horários e intervalos ocupa toda a largura da coluna e fica no rodapé dela, alinhado às ações de locais e quadras. Os nomes de local e de suas quadras são globais para a edição e só podem ser alterados pelo ícone de edição, em modal que replica a alteração para todos os dias que usam o local, sem recriar a estrutura do local ou das quadras. A replicação considera o mesmo local e a posição de cada quadra em todos os dias da edição, inclusive em agendas antigas que gravaram identificadores de grupo diferentes por dia. Os nomes persistidos nos jogos gerados, nas reservas projetadas e nos campos planejados do mata-mata também são sincronizados, para que os cards administrativos, o controle ao vivo e as telas públicas exibam a mesma identificação da agenda. Essa atualização é apenas nominal: não gera prévia, não redistribui jogos e não altera data, horário, slot ou a revisão da agenda.
- A Agenda recupera os intervalos gerais da configuração do dia e os bloqueios manuais específicos por quadra definidos na configuração inicial, preservando como prioridade os intervalos já persistidos para a reprogramação.
- Em revisão, cada alteração que possa redistribuir jogos calcula uma prévia sem persistir dados, informa os jogos afetados e exige confirmação para aplicar.
- No ajuste operacional da programação futura do mata-mata, se o recálculo colocar uma atlética em jogo consecutivo na mesma quadra, a prévia informa os jogos posteriores cuja representação será forçada para CO. Essa conversão não bloqueia a confirmação, preserva representações CO já definidas e é gravada junto com os novos horários; conflitos de descanso, ocupação, reserva e uma prévia desatualizada continuam impeditivos.
- Em Prioridades de quadra, a prévia consolidada identifica local e modalidade, todas as datas abrangidas, a prioridade anterior e a nova, e a quantidade de quadras com sequenciamento protegido. Quando houver impacto, informa os jogos que terão posição, horário ou quadra recalculados; sem impacto, confirma que a prioridade será atualizada sem redistribuir jogos. As quadras protegidas mantêm a configuração definida na montagem do campeonato.
- A aba Prioridades de quadra lista apenas modalidades coletivas que tenham jogos agendados na respectiva data e mostra as quadras configuradas para aquela modalidade, inclusive quando houver apenas uma quadra disponível.
- Em cada local e modalidade, as opções de prioridade são exibidas em grade responsiva e a distribuição é apresentada abaixo, em cards por data, para facilitar a comparação das quadras elegíveis nos dias em que há jogos.
- As opções de revezamento por naipe ou divisão só são exibidas quando houver ao menos duas quadras elegíveis para distribuir a modalidade; sem essa condição, a aba informa que não há distribuição entre quadras a configurar. A ordem de preferência por naipe segue Feminino e depois Masculino, igual à regra aplicada na agenda.
- A Agenda permite inverter, em massa, a ordem dos jogos agendados de uma ou mais quadras em uma data configurada. Todas as quadras da data começam selecionadas, mas o administrador pode ajustar a seleção antes de calcular a prévia. A inversão move cada jogo para a posição, horário inicial, horário final, slot e ordem global espelhados da mesma quadra; em sequências ímpares, o jogo central permanece no lugar. Sessões individuais, intervalos e slots sem jogo não são alterados. Depois da inversão, o primeiro jogo de cada quadra fica com representação CO e os demais passam a usar automaticamente o confronto do jogo anterior na nova ordem. A operação só fica disponível para quem pode reprogramar enquanto o campeonato está Em revisão, valida integralmente a agenda, a disponibilidade e o descanso das atléticas, inclusive a regra reduzida entre modalidades, e bloqueia toda a operação se houver conflito real. A prévia devolve os bloqueadores para revisão no diálogo, sem aplicar nenhuma alteração. Na confirmação, as partidas ficam separadas por local e quadra, ordenadas pela posição atual, e cada item identifica o número visual real da partida, modalidade, naipe, atléticas e as posições anterior e nova. As posições apresentadas são sequenciais dentro da própria quadra e não usam o slot global da agenda. O número da partida segue a configuração de numeração do campeonato e não se confunde com a posição diária da quadra. A confirmação reapura a proposta com bloqueio transacional, registra posições antes e depois no log administrativo e é invalidada por qualquer alteração posterior de agenda nos jogos.
- A confirmação usa a versão atual da agenda; uma prévia desatualizada é recusada. Depois de Em andamento, a área é somente leitura.
- A aba principal **Locais e intervalos** reutiliza a permissão de Agenda e fica disponível em **Em revisão** e **Em andamento**. Ela lista os locais e as quadras configurados na data, permite incluir, editar ou remover intervalos gerais ou de uma ou mais quadras e sempre exige uma prévia antes de confirmar. A alteração permanece limitada ao mesmo dia e às quadras afetadas: a sequência é recalculada sem mover partidas para outra data, inclusive para partidas agendadas, ao vivo ou encerradas, preservando status, placar, súmula, participantes e chaveamento. A prévia identifica os horários anteriores e resultantes, os slots de mata-mata planejados, bloqueios por ocupação física, sessão individual ou reserva rígida e eventual extensão do fim do dia; a extensão precisa de aceite explícito. Como o intervalo preserva a ordem da sequência em cada quadra, uma representação já existente não bloqueia esse ajuste. A confirmação é atômica, verifica a revisão da agenda e registra intervalos e grade antes/depois no log administrativo.

---

### Calendário da Liga

Agenda institucional da liga que vai além dos jogos, reunindo todos os eventos relevantes do calendário.

- Exibe eventos da liga organizados por mês e ano.
- Na lista mensal, eventos anteriores ao dia atual ficam recolhidos por padrão e podem ser exibidos pelo link de eventos passados; ao trocar de mês, a lista volta ao estado recolhido.
- Mostra para cada evento: nome, tipo, data, local e atléticas organizadoras quando houver.
- Permite filtrar por atlética organizadora e por tipo de evento.
- Permite pesquisa textual por nome de evento.
- Integra feriados e pontos facultativos quando disponíveis no calendário.
- Permite focar em eventos da liga, feriados ou exibir ambos simultaneamente.

---

### Links Públicos

Página pública para reunir links externos organizados em seções, com visibilidade e filtros administrados pelo painel.

- Exibe somente seções e links ativos.
- Links globais aparecem independentemente do campeonato e da temporada selecionados.
- Links vinculados a campeonato e ano aparecem quando o filtro público corresponde a pelo menos um dos vínculos cadastrados.
- Se não houver filtro público selecionado, links globais e vinculados permanecem visíveis.
- A página respeita as regras de bloqueio público e continua acessível para administradores autenticados durante a manutenção.

---

## Acesso ao Sistema

### Entrada e Autenticação

Fluxo de autenticação em duas etapas que resolve o estado do usuário antes de solicitar credenciais.

- O usuário informa o identificador de acesso (e-mail ou usuário).
- O sistema consulta o estado do usuário e determina o fluxo adequado.
- Se o usuário não for encontrado, exibe mensagem de erro sem revelar detalhes de segurança.
- Se a senha estiver ativa, solicita a senha e autentica pelo backend dedicado.
- Se a senha estiver pendente (primeiro acesso), abre o fluxo de criação de senha com confirmação antes de autenticar.
- Após autenticação bem-sucedida, o sistema valida no servidor se o usuário tem permissão real de acesso ao painel.
- A validação de permissões ocorre após a confirmação da sessão pelo mecanismo de autenticação, evitando concorrência no armazenamento local da sessão.
- Usuários autenticados sem perfil adequado são bloqueados e redirecionados com mensagem de acesso negado.
- O encerramento de sessão limpa os dados do usuário na interface.

### Controle de Acesso

- O painel administrativo é acessível apenas a usuários autenticados com permissão de acesso confirmada pelo servidor.
- Cada usuário tem um perfil que define quais abas do painel são visíveis e com qual nível de acesso: nenhum, visualizar ou editar.
- Apenas abas com nível de acesso diferente de "nenhum" aparecem na interface do usuário.
- Operações de edição (salvar, excluir, alterar status) são restritas a usuários com nível de edição na aba correspondente.
- O contexto de permissões é resolvido no servidor a cada sessão e não pode ser manipulado pela interface.

---

## Painel Administrativo

### Jogos

Gerenciamento completo das partidas do calendário competitivo.

- Cadastro, edição e exclusão de jogos com seleção de campeonato, temporada, modalidade, naipe e divisão.
- Definição dos times mandante e visitante com validação de existência no sistema.
- Configuração de local, quadra, data/hora de início e término previstos.
- Controle de status da partida: agendado, ao vivo ou finalizado.
- Integração automática com o chaveamento: jogos associados à fase de grupos ou mata-mata refletem resultados na estrutura da chave.
- Impacto automático na classificação ao finalizar ou excluir uma partida, com recalculação das tabelas de classificação afetadas.
- Suporte à geração de agenda com validação de conflitos de horário, local e quadra, com mensagens de conflito apresentadas ao administrador.
- A ação **Trocar jogo** lista somente partidas agendadas da mesma modalidade, naipe e quadra. Antes de exibir ou confirmar uma opção, o sistema simula a troca e valida a agenda configurada, disponibilidade de modalidade e atléticas, intervalos, compatibilidade do recurso, descanso e representação. A troca move o slot operacional completo entre os dois jogos — data, horário, slot e posição da fila — para que os cards e a sequência de representação permaneçam consistentes. A modal mostra data, horário, número visual da fila da quadra e confronto; quando a elegibilidade usa o intervalo reduzido entre modalidades, a opção recebe o badge `Descanso reduzido: outra modalidade`.
- A ação em lote **Realocar jogos** atende exceções operacionais, como chuva, atraso ou indisponibilidade de quadra. Ela aceita somente jogos agendados, permite escolher outra quadra em um dia já configurado e inseri-los no início ou no fim da fila. Antes da confirmação, exibe os horários anteriores e previstos, os jogos e slots de mata-mata ainda **A definir** que serão deslocados, a timeline resultante e os novos limites do dia. Opcionalmente, um novo horário inicial pode antecipar permanentemente o início configurado da data e reorganizar os itens planejados da quadra de destino. A confirmação é atômica, exige motivo e pode ampliar permanentemente o fim daquele dia. A exceção ignora disponibilidades de modalidade e atlética, mas mantém compatibilidade da quadra, ocupação física e descanso das atléticas. Jogos realocados ficam protegidos contra alterações automáticas de agenda; placeholders deslocados atualizam somente sua agenda planejada, sem materializar uma partida.
- A ação em lote **Guardar para realocação** retira somente jogos agendados da programação ativa, preservando modalidade, naipe, atléticas, criação e a referência `Jogo anterior N`. Os itens ficam na subaba administrativa **Aguardando realocação**, separados da **Programação ativa**, identificados por contador e agrupados visualmente por modalidade e naipe. Eles não têm data, local, quadra ou horário ativos e não aparecem na agenda pública, controle operacional, timelines, prévias ou redistribuições automáticas. A CO pode selecioná-los nessa subaba e usar a mesma prévia de **Realocar jogos**; a confirmação devolve cada jogo à programação e remove a retenção de forma atômica.
- A ação **Realocar jogos selecionados**, disponível para jogos selecionados em **Aguardando realocação**, monta uma agenda temporária de todas as quadras do local na mesma data. A abertura do diálogo mostra o resumo dos jogos escolhidos e recebe dia, local, quadra-base compatível, antecipação opcional do início do dia, motivo e política de intervalo. Ao usar **Montar cronograma**, a CO vê uma bandeja com todos os jogos guardados e uma coluna cronológica por quadra, com jogos reais, placeholders de mata-mata **A definir**, reservas, bloqueios e intervalos mantidos. Cada jogo da bandeja deve ser arrastado para um ponto elegível da quadra-base antes da confirmação; itens móveis agendados e placeholders também podem ser reordenados apenas dentro da própria quadra. Intervalos mantidos, reservas, bloqueios, jogos ao vivo, encerrados e protegidos não podem ser arrastados. Depois de cada soltura, os horários, filas e slots posteriores são recalculados; as demais quadras continuam sob otimização automática para cumprir descanso entre atléticas do mesmo naipe e eliminar lacunas evitáveis. Conflitos mostram o card em vermelho com o jogo, quadra e horário relacionados, e bloqueiam a confirmação. A prévia só permite confirmar quando todos os jogos inicialmente escolhidos estiverem posicionados, não houver bloqueio ou conflito e a revisão da agenda ainda for atual. O campo opcional **Novo horário de início do dia** serve apenas para antecipar a abertura da data, sem fixar o horário de um jogo realocado.
- Quando existir um intervalo geral configurado para o dia, a reorganização permite **Manter antes do mata-mata**, conservando sua duração e reposicionando-o imediatamente antes do primeiro jogo eliminatório, ou **Remover intervalo**, liberando somente essa janela geral para a programação. Para um intervalo específico da quadra-base, **Manter na sequência da quadra** conserva a duração e move a janela para depois dos jogos selecionados que forem encaixados antes dela; os itens seguintes daquela quadra são calculados depois do intervalo. A prévia o mostra como um slot próprio na coluna da quadra. A opção **Remover intervalo** libera somente essa janela da quadra-base. A escolha é exibida junto com o horário de início do dia e o motivo. A confirmação atualiza ou remove somente o intervalo selecionado, mantém os demais intervalos e bloqueios, pode antecipar o início ou ampliar o encerramento do dia e invalida prévias antigas pela revisão da agenda. A operação não possui campo de observação.
- O menu contextual de um jogo agendado oferece **Encaixar em horário livre** tanto na programação ativa quanto na subaba de jogos aguardando realocação. A CO escolhe dia, local e quadra, busca cards cronológicos de pontos elegíveis e confirma uma prévia antes de aplicar. O encaixe pode ocupar uma lacuna ou reposicionar jogos agendados e slots planejados posteriores da mesma quadra; jogos ao vivo, encerrados e reservas manuais são âncoras. Opções posteriores a jogo ao vivo são identificadas como projeção do término previsto e são recalculadas na confirmação.
- Ao editar um jogo, as atléticas já vinculadas permanecem visíveis mesmo quando o jogo legado não tiver divisão gravada. Nesse caso, a modal indica `Sem divisão` e não restringe as opções por divisão. A modal limita sua altura à área disponível da tela e mantém o formulário com rolagem vertical interna, preservando as ações de cancelar e salvar acessíveis no rodapé. Os horários disponíveis são carregados conforme a data, local, quadra, modalidade, naipe e atléticas selecionados; falhas no carregamento encerram o estado de espera e informam o erro ao administrador. Quando o jogo foi realocado manualmente para um horário fora da grade regular, a modal também apresenta o `start_time` persistido como o horário atual, sem tratá-lo como vaga reutilizável. Nesse caso, o ajuste isolado de representação da CO grava somente o override de representação e preserva a agenda manual.
- A listagem administrativa de jogos possui filtro de data com todos os dias cadastrados na configuração do campeonato. Ela também apresenta slots de mata-mata ainda **A definir** quando data, local, quadra, modalidade, naipe e divisão correspondem aos filtros. Para perfis com edição em Jogos e fora da conferência de súmula, o menu do slot oferece **Trocar jogo**: ele aceita outro slot ou um confronto eliminatório já materializado e agendado, da mesma edição, modalidade e quadra lógica, inclusive entre naipes e divisões. A troca move data, horários e posições da fila de forma atômica, preserva a árvore e os participantes e nunca inclui jogos da fase de grupos, byes, partidas ao vivo ou encerradas. Os cards deixam de aparecer quando há filtro por atlética ou grupo. A ordem segue a mesma timeline da agenda pública, e o rótulo `Jogo N` do mata-mata continua, por modalidade, após toda a sequência prevista da fase de grupos, inclusive jogos guardados aguardando realocação ou sem slot ativo.
- Em campeonatos **Em revisão** ou **Em andamento**, o menu de um slot **A definir** ou jogo eliminatório agendado também oferece **Ajustar programação futura** para quem pode editar Jogos e não está em conferência de súmula. A operação reúne apenas os itens futuros de mata-mata da mesma data e quadra lógica, permite selecionar vários deles, aplicar uma duração excepcional comum e recalcular a sequência futura daquela quadra sem alterar modalidade padrão, participantes, resultados ou a árvore do chaveamento. A prévia identifica cada item por modalidade, naipe, divisão quando aplicável e estado do confronto, além de mostrar os horários anteriores e propostos, todos os itens deslocados, conflitos de descanso ou representação, o intervalo antes/depois e eventual ampliação do fim do dia; só pode ser confirmada sem bloqueios e com a revisão da programação ainda atual.
- O ajuste operacional permite manter, remover ou criar/editar um intervalo geral do dia ou específico da quadra. Ao editar um intervalo geral legado, ele é convertido para o modelo de intervalos normalizado preservando o horário e o escopo; a remoção de um intervalo geral libera a janela para todas as quadras, mas antecipa automaticamente somente a quadra ajustada. A confirmação atualiza reservas do mata-mata, campos planejados e jogos materializados agendados, inclusive o horário planejado exibido nos cards administrativos e públicos, registra a operação no log administrativo e bloqueia jogos/slots envolvidos para revalidar a agenda antes da gravação. Jogos já iniciados, ao vivo, encerrados, cancelados, byes, fase de grupos e operações sem permissão permanecem indisponíveis.
- Os filtros da aba administrativa **Jogos** usam largura mínima responsiva e ocupam o espaço livre da linha quando algum filtro condicional não se aplica à temporada. A listagem não oferece criação manual de jogo; a programação é gerada pelo fluxo do campeonato.
- No Handebol, suporte a cartões azuis e penalidades de 2 minutos com reflexo na classificação oficial. Os cards administrativos e públicos (Ao Vivo, Agenda e Campeonato) exibem o indicador de cartão azul por equipe, inclusive quando a contagem está zerada.

---

### Conferência de Súmula e Disciplina

Revisão administrativa dos jogos encerrados.

- Permite filtrar jogos encerrados por modalidade, data, naipe, divisão, grupo, local, quadra e atlética.
- Permite marcar ou desmarcar em lote os jogos filtrados como revisados.
- A revisão individual abre somente quando houver vínculo a registrar: autores de gol em partidas sem W.O. de Futebol Society da Copa Laje Society com premiações individuais, ou ocorrência disciplinar em modalidade com cartões habilitados. Nos demais casos, inclusive Vôlei sem eventos disciplinares, a ação individual e em lote marca o jogo diretamente como conferido.
- Autores dos gols são obrigatórios exclusivamente no Futebol Society elegível e só são exibidos nessa modalidade. Em qualquer modalidade configurada com cartões, cada cartão amarelo, vermelho ou azul exige um atleta responsável. As vagas acompanham exatamente os totais registrados na partida; o salvamento e a revisão em lote não podem contornar vínculos pendentes. No Handebol, penalidades de 2 minutos permanecem somente como contagem da equipe no jogo e não exigem atleta nem abrem a revisão individual.
- A aba **Disciplina** usa a mesma permissão de Conferência de Súmula e a aba pública **Cartões** consolida atleta, equipe, amarelos históricos e vigentes, vermelhos diretos, situação disciplinar, próxima partida e histórico expansível por jogo. A expansão é identificada por ícone e, no desktop, distribui o histórico à esquerda e a situação disciplinar à direita. Cada partida do histórico informa a mesma numeração visual usada na listagem de Jogos, data, horário, confronto, fase e somente os cartões efetivamente recebidos, com os mesmos ícones amarelo e vermelho dos cards de jogos. Os rótulos do histórico são exibidos em português e o status de suspensão usa badge cinza, preservando o vermelho para cartões. A área administrativa permite filtrar temporada, modalidade, naipe, atlética, atleta e somente suspensos, além de ordenar por nome, cartões ou situação disciplinar; o filtro de divisão só é exibido em temporadas com divisões separadas.
- Exceto no Handebol, vermelho direto e cada par de amarelos na mesma equipe, modalidade, naipe, divisão e temporada geram suspensão informativa para a próxima partida. O acúmulo de dois amarelos é exibido exclusivamente como motivo da suspensão e não como cartão vermelho, nem altera o total vermelho lançado para a equipe na súmula. Se as duas causas ocorrerem no mesmo jogo, há uma única suspensão com ambos os motivos.
- No Handebol, amarelos e vermelhos diretos permanecem disponíveis no histórico individual, sem cartões em vigor, pendência, próxima partida ou histórico de suspensão cumprida. A identificação não bloqueia geração, edição, início ou encerramento de jogos; eventual consequência de cartão azul permanece fora deste fluxo.
- A configuração de reset só pode ser alterada na Configuração do Campeonato ou em Reprogramar agenda enquanto a temporada estiver Em revisão e não houver partida iniciada. Se a fase selecionada não existir para uma chave, o reset é aplicado na próxima fase eliminatória disponível; sem mata-mata, não há reset.
- O indicador da aba mostra os jogos encerrados ainda não revisados no campeonato e temporada selecionados. Ele é carregado independentemente da abertura das abas Jogos e Conferência de Súmula e é atualizado em tempo real quando um jogo é alterado.

---

### Sorteios

Resolução administrativa dos empates que ainda afetam vagas ou classificação para a próxima fase.

- Lista somente empates de chaves já encerradas que continuam pendentes para a progressão do mata-mata.
- O administrador pode ordenar as atléticas manualmente ou sortear uma ordem e salvar o desempate individualmente ou confirmar os desempates pendentes para gerar o mata-mata.
- No ambiente AWS, o salvamento e a geração da edição passam pela API. Após validar a edição do campeonato, a API processa suas competições e sincroniza o status da chave na mesma transação.
- A API rejeita com erro de validação o salvamento de uma ordem sem pelo menos duas atléticas distintas com identificadores válidos.
- Atualizações automáticas e em tempo real atualizam os empates pendentes sem apagar as escolhas locais ainda não salvas. Falhas temporárias de consulta mantêm os últimos contextos válidos na tela. Seleções de participantes que deixaram o contexto são limpas; mudar a edição descarta os rascunhos da edição anterior.

### Controle ao Vivo

Operação em tempo real das partidas. Destinado a operadores de mesa e administradores com permissão de edição na aba.

- Em celulares, os seletores de divisão, naipe, grupo, local e quadra são exibidos em linhas individuais para preservar a leitura e o toque.
- Nos controles móveis de cartões e penalidades, cada atlética mantém o campo numérico ampliado e os botões de diminuir/aumentar na própria coluna; os botões ficam juntos abaixo do número e os rótulos são centralizados.
- Nos cards de partidas agendadas e ao vivo que usam cartões, o alerta **Atletas suspensos para esta partida** mostra somente os nomes pendentes para aquele confronto, separados entre mandante e visitante. O aviso é informativo, não exibe atletas liberados ou motivos disciplinares e não bloqueia controles operacionais.

- A visão operacional padrão sempre mostra partidas e sessões individuais ao vivo, independentemente da data programada. Para itens agendados, mostra somente os da data atual no fuso de São Paulo e, em cada combinação de local e quadra, o próximo jogo do dia. Em empate de slot, o horário programado define a próxima partida antes da posição de fila. Jogos sem quadra formam uma fila própria dentro do local.
- Os cards de partidas agendadas e ao vivo exibem badges de naipe, divisão quando informada na partida e fase do chaveamento quando disponível, usando os rótulos e cores padronizados do sistema.
- Enquanto a fila operacional inicial está carregando, a tela mantém o skeleton; a mensagem de fila vazia só é exibida após a conclusão dessa consulta. Sem itens na visão operacional, a mensagem centralizada informa `Nenhum jogo agendado para hoje.`.
- A ação **Ver fila completa** recupera a listagem paginada, com os mesmos filtros, para consulta de todas as datas da programação; **Voltar à visão operacional** retorna à fila reduzida do dia atual.
- Permite iniciar uma partida, alterando o status para ao vivo.
- Uma partida ao vivo pode voltar para agendada mediante confirmação. A ação limpa placar, parciais, cartões, W.O., desempates e os horários reais, preservando logística, posição e horário programado; o horário programado é mantido separadamente para não se confundir com o início real.
- Com a API dedicada configurada, início, autosave de placar/cartões/parciais, finalização, W.O. e retorno ao agendamento usam um comando HTTP administrativo único e auditado; o Supabase permanece somente como fallback temporário dos ambientes legados.
- Uma quadra física comporta apenas um jogo coletivo ao vivo por data. A ocupação é definida pela combinação de data programada, local e nome da quadra, independentemente da modalidade; enquanto ocupada, as próximas partidas dessa mesma quadra não podem ser iniciadas.
- Atualização de placar por pontos para modalidades que utilizam essa regra.
- Atualização de sets e parciais para modalidades que utilizam sets como critério de resultado.
- Ao encerrar um set, o sistema registra sua parcial, atualiza o placar principal com os sets vencidos e inicia a parcial do próximo set em `0 × 0`.
- Durante o encerramento de set, a finalização da partida ou o W.O., o card indica `Processando`, bloqueia interações concorrentes e só libera a operação após a gravação e a atualização da partida.
- Enquanto o novo set está sendo registrado, o painel **Detalhamento por sets** exibe um indicador de carregamento com o número da parcial pendente, inclusive no primeiro set.
- Registro de cartões amarelos e vermelhos por time quando a modalidade suporta.
- No Handebol, cartões amarelos, vermelhos, azuis e penalidades de 2 minutos são registrados por time no mesmo painel disciplinar; cartões azuis e penalidades de 2 minutos permanecem como contagens independentes. Na edição de jogo encerrado, cartões azuis e penalidades de 2 minutos usam controles de diminuir e aumentar para cada equipe.
- Alterações são salvas automaticamente com intervalo de espera, sem necessidade de confirmação manual a cada ação.
- Encerramento da partida com atualização de status para finalizado, disparando recalculo de classificação e progressão no chaveamento.
- Atualizações propagadas em tempo real para as páginas públicas e para outros clientes conectados ao painel.
- Atualizações em tempo real do chaveamento, disciplina e desempates são agrupadas por até um segundo e reutilizam uma única consulta por campeonato, temporada e edição ativa. A operação mantém a atualização imediata ao salvar ações administrativas, reduzindo consultas redundantes durante picos de eventos.
- Usuários sem permissão de edição na aba de controle só visualizam, sem acesso às ações de operação.
- Os filtros reúnem modalidades coletivas e individuais, naipe, divisão quando a temporada usa divisões separadas, grupo, local e quadra. A lista de modalidades respeita `enabled_sport_ids` da edição ativa e permanece filtrada mesmo sem jogo ou sessão no dia atual; competições geradas são fallback para edições legadas sem essa configuração. Os controles de grupo, local e quadra permanecem visíveis na visão operacional mesmo sem itens no dia. As opções de naipe são calculadas a partir das modalidades habilitadas ou dos jogos e sessões existentes, portanto um naipe sem modalidade habilitada não é exibido.
- Sessões individuais de Atletismo e Natação aparecem na mesma lista visual dos jogos coletivos. Na visão operacional, sessões ao vivo aparecem independentemente da data programada; entre as agendadas, aparece a próxima sessão do dia por local e quadra. A fila completa mantém a paginação conjunta para consulta de todas as datas.
- Cards agendados são compactos e exibem equipes, modalidade, local, posição na fila, W.O. e início. Placares, sets, cartões e rascunhos são criados somente para cartões ao vivo.
- A data da sessão é exibida em `dd/MM/aaaa`. A modal de classificação abre imediatamente; eventuais consultas de participantes elegíveis e posições são carregadas dentro dela, sem substituir a fila operacional por skeleton. Ao trocar de prova, a modal preserva sua altura e exibe apenas o spinner vermelho no conteúdo.
- Uma sessão com agendamento completo inicia em qualquer data quando o campeonato está em andamento. Enquanto está ao vivo, pode voltar para agendada mediante confirmação, preservando os resultados não encerrados; seu encerramento também exige confirmação explícita e preserva os resultados já registrados. Uma sessão encerrada pode ser reaberta. Sessões pendentes de agenda não disponibilizam ações operacionais.
- O registro de classificação abre em uma modal da sessão, com uma aba para cada prova. A aba da prova que já possui classificação ou W.O. registrado exibe um indicador visual. A grade da prova ativa mostra da 1ª até a última posição configurada para a modalidade em três colunas verticais. Cada posição recebe uma atlética elegível; a mesma atlética pode aparecer em mais de uma posição e posições vazias não pontuam. Atletas, raias, tempos, tentativas, titulares de revezamento e desempates não são cadastrados nesse fluxo.
- O W.O. é registrado somente por prova, remove a atlética das posições daquela prova e vale zero ponto. Não há contagem automática de W.O., retirada automática ou W.O. da modalidade inteira. A desclassificação da modalidade continua na aba Classificação, preserva as colocações das demais atléticas e zera os registros da desclassificada sem promover posições. Em revisão, início, retorno, encerramento, W.O. e registro de resultados permanecem bloqueados também no banco.
- A aba Jogos apresenta essas sessões ao final da listagem de jogos coletivos. Para sessões agendadas, o menu **Editar sessão** permite reprogramar data, horário, local, quadra e reserva exclusiva com a mesma validação da agenda; sessões ao vivo, encerradas ou canceladas não podem ser editadas.
- Na edição de partida coletiva encerrada, o seletor de W.O. permite corrigir a atlética ausente, aplicar W.O. duplo ou removê-lo. A alteração recalcula o resultado conforme a modalidade, limpa sets, disciplina e dados individuais de súmula, remove a marca de revisão e atualiza classificação e chaveamento. W.O. duplo registra derrota para as duas atléticas, sem pontos e sem receber multiplicadores de equalização entre grupos. Sem W.O., partidas que não são de mata-mata permanecem encerradas em `0 × 0`; mata-mata exige resultado válido e não permite essa remoção direta.
- Em revisão, a aba Jogos permite editar partidas para perfis com permissão de edição. Controle de jogos permanece disponível somente para conferência, sem iniciar ou encerrar partidas, lançar placar, W.O. ou operar sessões individuais.
- Em revisão, Classificação e Conferência de Súmula também ficam disponíveis para consulta, sem controles de edição. Sorteios permanece oculto até o campeonato entrar em andamento.

---

### Modalidades Individuais

Não existe aba administrativa separada. Ao concluir a configuração do campeonato, as provas oficiais e sessões são sincronizadas automaticamente. A logística é editada em **Jogos**, a operação acontece no **Controle ao Vivo** e a consulta fica em **Classificação**, no admin e no público. Resultados novos registram somente atlética e posição final; registros legados com atleta e métricas continuam consultáveis. Pela área de Classificação, usuários com edição podem desclassificar uma atlética por modalidade, naipe e, apenas em temporadas separadas, divisão, em revisão, em andamento ou encerrado. Nas modalidades individuais, essa decisão bloqueia a atlética no Controle ao Vivo, zera seus registros do mesmo recorte e a mantém com zero ponto, em último e identificada como desclassificada nas classificações administrativa e pública, sem reposicionar automaticamente as demais atléticas. A desclassificação por recorte não marca a atlética como desclassificada na classificação geral do Interlaje.

A classificação por prova não cadastra nem limita atletas, participantes de revezamento ou raias. A súmula física permanece obrigatória para documentos, elegibilidade, critérios técnicos de desempate e demais punições disciplinares.

---

### Atléticas / Times

Base de participantes do sistema. Usada em jogos, chaveamento e eventos da liga.

- Cadastro de atléticas e times com nome, cidade informada livremente e divisão principal, de acesso ou sem divisão. Eles também podem ser editados, ativados e inativados. No deployment AWS, criar, editar e alterar o status usa as rotas autenticadas `POST /api/v1/teams`, `PUT /api/v1/teams/{teamId}` e `PATCH /api/v1/teams/{teamId}/active` da laje-api.
- Definição de divisão quando o campeonato utiliza divisões (principal, acesso ou sem divisão).
- Times cadastrados ficam disponíveis para seleção na criação de jogos e na configuração de chaveamento quando estiverem ativos.
- Suporte a times criados exclusivamente para fins de eventos da liga, sem participação em jogos.
- Atléticas inativas saem dos seletores operacionais, mas mantêm histórico em jogos, classificações e campeonatos já existentes.

---

### Modalidades / Esportes

Configuração das regras esportivas que impactam diretamente a operação de partidas e o cálculo de classificação.

- Para modalidades por sets, a configuração de W.O. define os pontos de cada set e a quantidade de sets concedidos ao vencedor. O Controle ao Vivo e a desclassificação administrativa aplicam a mesma configuração; partidas normais continuam com sua finalização operacional inalterada.

- Cadastro e manutenção de modalidades com nome e configuração por campeonato.
- Definição do modo de naipe: masculino, feminino, misto ou combinação.
- Configuração da regra de resultado: por pontos (gols) ou por sets.
- Habilitação de sets com registro de parciais quando a modalidade utilizar.
- Configuração de suporte a cartões amarelos e vermelhos.
- Para Handebol, suporte também a cartões azuis e penalidades de 2 minutos como critérios oficiais adicionais.
- No Voleibol do INTERLAJE, há cartões amarelos e vermelhos com identificação individual na súmula; vermelho direto ou dois amarelos suspendem o atleta para a próxima partida do mesmo recorte.
- O Voleibol do INTERLAJE é melhor de três sets: partidas encerram somente em 2×0 ou 2×1, inclusive W.O. em 2×0. A classificação concede 3 pontos ao vencedor de 2×0, 2 ao vencedor de 2×1, 1 ao perdedor de 1×2 e 0 ao perdedor de 0×2.
- Definição de pontuação por resultado: pontos por vitória, empate e derrota.
- Configuração da ordem de critérios de desempate (pontos, saldo, gols pró, confronto direto, cartões, etc.).
- Definição de duração padrão de partida para uso na geração de agenda.
- Na versão AWS com estas rotas publicadas, duração padrão, horário estimado nos cards e configuração de W.O. são salvos pela `laje-api` com permissão de edição de Modalidades. A duração padrão é sincronizada com as configurações dos campeonatos antes da redistribuição da agenda. O horário estimado usa a duração e a fila operacional da edição; ao salvar a preferência, as modalidades são recarregadas para atualizar os cards administrativos. A pontuação de W.O. por resultado vale ao vencedor; em modalidades por sets, configuram-se os pontos e a quantidade de sets. O recálculo de W.O.s encerrados é limitado à temporada atual e depende de confirmação explícita.
- As regras configuradas afetam diretamente a exibição na tela de controle ao vivo, o cálculo de classificação e a ordenação da tabela.
- No Interlaje, Atletismo e Natação usam fluxo próprio de provas e sessões, mas continuam sendo configuradas como modalidades oficiais do campeonato. Na Natação, as provas oficiais exibidas são 50m crawl, 50m costas, 50m borboleta, 50m peito e 50m revezamento.

---

### Configurar Campeonato

Assistente administrativo em múltiplas etapas para montar a edição sazonal do campeonato antes da geração dos jogos.

- Permite configurar formato da temporada, modalidades ativas, participantes, vínculos por modalidade, naipes, grupos, agenda, disponibilidades, reservas de recursos, sorteio e revisão. A etapa de sessões individuais só aparece quando Atletismo ou Natação estiver ativa entre as modalidades selecionadas.
- O formato sazonal pode ser separado por divisões ou unificado. A configuração de promoção e rebaixamento entre divisões é exclusiva do INTERLAJE.
- Com a API dedicada configurada, a gravação da configuração sazonal, a abertura da próxima temporada e a remoção de jogos/chaveamento para nova configuração usam contratos administrativos HTTP; o caminho direto no Supabase é restrito à compatibilidade legada.
- Cada avanço ou retorno de etapa grava o snapshot JSON do assistente em `championship_bracket_editions.payload_snapshot` pela API dedicada. Enquanto a navegação salva e muda de etapa, o botão acionado exibe carregamento e os controles de navegação ficam bloqueados para evitar cliques duplicados. Se a gravação remota falhar, o assistente mantém o backup local, avisa o administrador e não muda de etapa; ao recarregar, snapshots legados armazenados como string JSON são interpretados sem apagar dados locais válidos. Os logs de avanço e salvamento também usam a API dedicada e são gravados em `admin_action_logs`; `Supabase.rpc` permanece somente no modo legado.
- Na criação pela API AWS, a preferência de exibição do horário estimado nos cards de Beach Soccer é enviada junto com a prévia aprovada e persistida na mesma transação que materializa o chaveamento. O modo legado salva essa preferência pelo Supabase.
- Os filtros de modalidade de jogos, controle de jogos, disciplina, classificação, agenda, ao vivo e página pública de campeonatos respeitam `enabled_sport_ids` no snapshot da edição, inclusive quando a lista está vazia. As competições geradas são usadas como fallback para edições sem essa configuração. Em consultas de todas as temporadas, são consideradas as modalidades ativas em cada edição disponível.
- A geração pela prévia exata registra em `admin_action_logs` a criação do chaveamento e dos jogos na mesma transação da API. Se uma etapa posterior à criação falhar, o assistente informa que os jogos já foram salvos, atualiza a visão do painel e impede uma segunda tentativa de criação nessa instância.
- **Salvar rascunho** só fica habilitado quando os campos editáveis da etapa aberta diferem dos últimos dados persistidos; mudanças em outras etapas e estados derivados não alternam o botão.
- A agenda usa catálogo global de locais e recursos, reutilizável entre campeonatos. No deployment AWS, listar, salvar, editar e excluir locais e quadras usa a laje-api autenticada; o acesso direto ao Supabase permanece apenas para o modo legado.
- Sessões de Atletismo e Natação recebem slot oficial próprio com dia, período e recurso.
- A etapa de sessões individuais permite configurar a pontuação por modalidade com quantidade customizável de colocações pontuadas e tabela explícita de pontos por posição em navegação horizontal, facilitando a revisão de muitas colocações na mesma tela.
- A mesma etapa destaca o status do slot oficial de cada sessão no cabeçalho do card e avisa quando não há recurso compatível para a modalidade no dia selecionado.
- As etapas de disponibilidade das modalidades e das atléticas usam grade de datas em três colunas com janelas reais por dia (`FULL_DAY`, `CUSTOM`, `UNAVAILABLE`), preservando `MATUTINO`/`VESPERTINO` apenas como compatibilidade temporária do payload e de fluxos manuais.
- Na disponibilidade das atléticas, a tela agora agrupa cada modalidade por abas de naipe (`Feminino`/`Masculino`), com busca e filtro por atlética para reduzir a rolagem da página.
- A disponibilidade das atléticas só mostra datas ainda liberadas para a competição na etapa anterior; a edição da atlética acontece sobre a interseção `agenda do dia × modalidade × atlética`.
- Na etapa de prioridade e programação, modalidades coletivas compatíveis com a quadra começam em modo Automático. A estimativa usa as atléticas participantes e os grupos configurados, mesmo antes do sorteio; ao escolher Manual, a seleção e a quantidade informada são mantidas no rascunho.
- Ao materializar partidas do mata-mata, a posição de fila é validada contra os jogos já existentes no mesmo campeonato, temporada, data, modalidade, naipe e divisão. Se a posição planejada estiver ocupada, a partida recebe a próxima posição livre e o chaveamento e sua reserva são sincronizados.
- Na etapa de sorteio, cada sorteio percorre visualmente as atléticas ainda não atribuídas à competição, escolhe uma opção aleatória e a atribui ao próximo grupo equilibrado. A ordem do grupo é atualizada junto com a atribuição; ao confirmar ou fechar o resultado, o rascunho é persistido. O resultado continua visível quando a última atlética é sorteada, e nomes longos quebram linha dentro do modal.
- A validação da etapa de prioridade considera as quantidades efetivas do modo Automático e exige ao menos um jogo previsto por modalidade coletiva na agenda inteira. Os outros dias podem ficar com zero jogos de grupos para reservar espaço ao mata-mata.
- O rascunho é reconciliado automaticamente entre etapas: se uma modalidade coletiva ficar sem janela jogável em um dia, as metas e preferências daquela modalidade na quadra são removidas; blocos manuais de final retiram os naipes indisponíveis e desaparecem quando nenhum naipe do escopo continua jogável. O sistema informa o ajuste e preserva os vínculos físicos da quadra e bloqueios manuais independentes.
- A revisão final apresenta, de forma resumida, a quantidade prevista de jogos coletivos por modalidade, naipe e divisão, considerando grupos, mata-mata e final, sem disputa de terceiro lugar. Modalidades individuais aparecem separadamente pela quantidade de sessões configuradas.
- A programação exata v8 trata `sport_match_targets` como metas rígidas da fase de grupos: além da soma por modalidade, cada combinação de data, quadra e modalidade precisa receber exatamente a quantidade configurada. O preflight também compara a duração solicitada com as janelas físicas depois de intervalos, reservas e demais bloqueios.
- A Etapa 13 é a prévia estrutural do campeonato inteiro. Além dos grupos, ela projeta a árvore eliminatória com as regras de classificados, melhores segundos, byes, pareamento, vencedor ou perdedor de confronto; programa todas as rodadas, incluindo quartas, semifinais, terceiro lugar e finais, respeitando as dependências temporais.
- Sem bloco manual de final correspondente, a projeção automática inclui a partida final nas metas em modo Automático e a distribui por quadras compatíveis, respeitando as janelas disponíveis e a capacidade. Quando há bloco manual correspondente, ele substitui essa projeção e determina escopo, sequência de naipes, ordem e duração, sem duplicar a final.
- Na prévia estrutural, os indicadores das quadras, badges e dados de cada bloco são centralizados em linhas separadas para manter a leitura em colunas estreitas; nomes de modalidade quebram linha sem truncamento.
- Na prévia exata, o cabeçalho de cada quadra centraliza e empilha o nome, a quantidade de jogos e os tempos disponíveis, reservados e livres. Cada badge e informação de partida ocupa sua própria linha, e os nomes dos confrontos, das modalidades e das origens dos classificados podem quebrar linha sem truncamento. O rascunho mantém somente a quantidade de jogos para revalidar uma prévia restaurada, sem persistir a cronologia; se o status do job voltar vazio, os dias ainda são reconstruídos da agenda local e carregam os jogos ao serem expandidos.
- Quando a classificação final ocupar menos vagas do que a próxima potência de dois, os BYEs reais são definidos na materialização da primeira rodada. Eles preservam a árvore e as reservas estruturais aprovadas, sem impedir o encerramento do último jogo de grupos.
- Após distribuir os grupos, a prévia compacta cada segmento físico jogável: uma janela vazia só pode permanecer depois do último jogo do segmento. A reorganização tenta antecipação, swap e cadeias de busca progressiva, preservando o descanso padrão de quatro jogos; a redução para três só vale para a partida pendente que esgotou sua busca estrita. As tentativas são registradas em telemetria privada por nível FAST, MEDIUM e DEEP.
- Blocos manuais de final são restrições autoritativas: escopo de divisão, sequência de naipes, ordem e duração configurada produzem partidas projetadas, em vez de uma reserva genérica. Se o bloco não comportar a final ou anteceder suas semifinais, a prévia falha com diagnóstico. Todos os dias de `schedule_days` aparecem na revisão, inclusive quando só possuem finais, intervalos, reservas ou sessões.
- Os diagnósticos operacionais permanecem abaixo do resumo para apontar indisponibilidades, bloqueios, conflitos e falta de espaço; a programação exata do backend continua sendo uma ação manual. A assinatura de geração incorpora grupos e mata-mata e a criação materializa as reservas eliminatórias derivadas da mesma prévia.
- Uma prévia concluída com zero partidas não libera a criação quando a revisão estrutural prevê jogos; nesse caso, a programação exata deve ser recalculada.
- A configuração da temporada define o reset disciplinar de cartões amarelos como sem reset, nas quartas de final ou na semifinal. A opção vale para todas as modalidades com cartões da edição.

---

### Eventos da Liga

Alimenta o Calendário da Liga com a agenda institucional além dos campeonatos.

- Cadastro, edição e exclusão de eventos com nome, data, local e tipo de evento.
- Definição do tipo de organizador (atlética, liga, externo, etc.).
- Associação de uma ou mais atléticas como organizadoras do evento.
- Eventos aparecem automaticamente no Calendário da Liga em ordem cronológica após o cadastro.
- No painel administrativo, eventos anteriores ao dia atual ficam recolhidos por padrão na listagem mensal e podem ser exibidos temporariamente pelo link de eventos passados.
- Suporte a eventos recorrentes e pontos institucionais da liga.
- O seletor anual exibe somente anos que possuam eventos cadastrados ou solicitações de reserva pendentes; a navegação não ultrapassa os anos disponíveis.

---

### Usuários

Gestão dos usuários administrativos e controle fino de quem acessa o quê no painel.

- Listagem de usuários com nome, identificador de acesso, perfil, status da senha (pendente ou ativo) e data do último acesso.
- Criação de usuários com identificador, nome, perfil e senha opcional; no fluxo AWS atualizado, disponível após a publicação conjunta do frontend e da `laje-api`, a criação usa `POST /api/v1/admin-runtime/users`, exige permissão de edição em Usuários e deixa a senha pendente para o primeiro acesso. No deployment Supabase, permanece o RPC legado equivalente.
- Exclusão individual ou em lote de usuários; no fluxo AWS atualizado, disponível após a publicação conjunta do frontend e da `laje-api`, usa `DELETE /api/v1/admin-runtime/users`, exige permissão de edição em Usuários, ignora a conta autenticada, remove credenciais e sessões associadas e registra auditoria. No deployment Supabase, permanece o RPC legado equivalente.
- Edição de nome, perfil de acesso e senha direta; no fluxo AWS atualizado, disponível após a publicação conjunta do frontend e da `laje-api`, usa `PATCH /api/v1/admin-runtime/users/{userId}`, exige permissão de edição em Usuários e aplica as alterações em uma transação. A troca de perfil sincroniza o papel de sistema, e a senha é armazenada com hash, ativa a conta e revoga as outras sessões. As ações registram auditoria. Alterações de login ainda usam RPC Supabase e não estão disponíveis nesse fluxo AWS.
- Redefinição de senha para o próximo acesso; no fluxo AWS atualizado, disponível após a publicação conjunta do frontend e da `laje-api`, usa `POST /api/v1/admin-runtime/users/password-setup/reset`, exige permissão de edição em Usuários, ignora a conta autenticada, remove o hash anterior, revoga sessões ativas e registra auditoria. No deployment Supabase, permanece o RPC legado equivalente.
- Associação de perfis de sistema (admin, mesa, eventos) ou perfis customizados.
- Criação e edição de perfis customizados com configuração de nível de acesso por aba (nenhum, visualizar, editar).
- As permissões de Provas Individuais e Configurar Campeonato são persistidas por perfil e seguem o nível efetivo de Jogos apenas para perfis legados que ainda não possuem uma configuração própria, mesmo quando o status atual não exibe a respectiva aba.
- Restrições de edição para perfis críticos de sistema (ex.: não é possível rebaixar o próprio perfil de admin).

---

### Minha Conta

Permite que o usuário logado gerencie os próprios dados de acesso sem depender da área de usuários.

- Exibição dos dados da conta autenticada: nome e identificador de acesso.
- Edição de nome e identificador de acesso, troca de senha e preferência de tema do sistema (automático, claro ou escuro).
- A preferência de tema é carregada na sessão autenticada e salva na própria conta nos ambientes Supabase e API dedicada.
- A troca de senha valida o tamanho mínimo definido pelo fluxo de autenticação; ao alterar a senha, as demais sessões são revogadas.

---

### Logs

Auditoria centralizada das ações administrativas realizadas no sistema.

- Registro automático de criação, edição e exclusão de jogos, times, modalidades, campeonatos, eventos da liga, usuários e configurações de acesso, além das alterações de bônus da abertura e penalidades por W.O.; os ajustes da classificação geral são identificados pelo recurso específico no título do log.
- Alterações de perfis administrativos identificam o perfil e registram o estado anterior e o novo de cada permissão modificada por aba; a criação do perfil é registrada como criação.
- Rastreio de eventos de acesso, encerramento de sessão e alteração de senha.
- Cada registro contém: tipo de ação, recurso afetado, identificador do registro, dados anteriores e novos, usuário responsável e data/hora da ocorrência.
- O ator é identificado pelo nome da conta; o perfil de acesso, como Admin, permanece registrado separadamente como papel.
- Os estados anterior e novo são armazenados como objetos JSON e apresentados com as diferenças dos campos alterados. Registros históricos armazenados como texto JSON são interpretados na consulta.
- Para partidas, exibe o placar anterior e o novo quando houver alteração.
- Nas penalidades por W.O., identifica cada atlética cuja contagem mudou, com os valores anterior e novo; uma remoção é apresentada como mudança para zero.
- Para reprogramação de partidas, exibe uma única alteração de número de jogo a partir do slot agendado; posições técnicas de fila e transições temporárias não são apresentadas.
- Filtros por usuário/ator, tipo de ação, recurso e período.

---

### Configurações

Controle centralizado da visibilidade pública do sistema. Permite ativar janelas de manutenção sem afetar o acesso administrativo.

- Habilitação e desabilitação do bloqueio global de acesso público ao site.
- Bloqueio individual por página pública: Ao Vivo, Campeonatos, Agenda e Calendário da Liga.
- Edição da mensagem de manutenção exibida para visitantes quando uma página estiver bloqueada.
- Edição de aviso global em linha única, com negrito, itálico e sublinhado; o aviso permanece animado horizontalmente quando não cabe na tela.
- Classificação visual do aviso como Melhoria (verde), Aviso (amarelo) ou Problema (vermelho), com Aviso como padrão para conteúdos legados.
- Administradores autenticados continuam acessando todas as páginas públicas mesmo com bloqueio ativo.
- Restrita a usuários com permissão de edição na aba de Configurações.

---

### Links Públicos

Área administrativa para organizar links externos exibidos na página pública.

- Usuários com permissão de visualização podem consultar as seções e links, inclusive os inativos; somente usuários com permissão de edição podem alterar os dados.
- Permite criar e editar seções com nome, descrição, ordem e estado ativo.
- Permite criar e editar links com nome de exibição, URL absoluta HTTP ou HTTPS, ordem e estado ativo.
- Cada link pode ser global ou vinculado a um ou mais pares de campeonato e ano. O modo global não grava filtros; o modo vinculado exige ao menos um par completo.
- Permite duplicar seções e links e mover links entre seções, preservando seus filtros.
- Uma seção só pode ser excluída quando não contém links; excluir um link também remove seus filtros associados.
- A ordem é normalizada dentro das seções após inclusão, edição, movimentação e exclusão.
- No deployment AWS, a página usa `GET /api/v1/public/links`; a administração lista por `GET /api/v1/public/links/admin` e grava pelas rotas autenticadas `/api/v1/public/link-sections` e `/api/v1/public/link-items` da `laje-api`. No deployment Supabase, permanecem os RPCs legados equivalentes.
- Falhas da API são apresentadas ao administrador e não fecham o diálogo de edição.

---

### Status do Campeonato

Controle do ciclo de vida de cada campeonato, com impacto direto sobre operação e visibilidade.

- Alteração de status entre: planejamento, em breve, em revisão, em andamento e encerrado.
- O status controla quais campeonatos aparecem como ativos nas páginas públicas e no contexto padrão das operações.
- Campeonatos em andamento são priorizados na página Ao Vivo e no contexto padrão do painel.
- A transição para encerrado indica que o campeonato não recebe mais alterações operacionais.
- Relacionado à geração de chaveamento e jogos, pois operações de criação de estrutura dependem do estado do campeonato.
- A temporada ativa também carrega configuração sazonal de divisões, usada para decidir se a edição opera com divisões separadas ou unificadas.
- Ao mudar de qualquer status diferente de Em breve para Em breve, o painel exige confirmação para reiniciar a edição da temporada atual. Cancelar mantém status e dados; escolher Em breve quando o campeonato já está nesse estado não executa o reset.
- A confirmação apaga, em uma única transação, jogos e resultados, cartões e registros de súmula, chaveamentos, desempates, classificações, configurações operacionais sazonais, eventos individuais e prévias de programação da temporada atual. O ano da temporada é mantido.
- Movimentações de divisão confirmadas são revertidas para a divisão anterior apenas quando a divisão atual da atlética ainda corresponde ao destino registrado. Se houver divergência, a operação inteira é cancelada.
- Não é permitido reiniciar diretamente um campeonato Encerrado. É necessário reabri-lo como Em andamento e, então, confirmar a volta para Em breve.
- Cadastros gerais do campeonato, equipes e modalidades, temporadas anteriores e logs de auditoria são preservados. O reset registra um log com usuário, temporada, status anterior e quantidades removidas.
- Filtros configurados nos links públicos por campeonato e ano são preservados para reutilização após a recriação dos dados da temporada.
- A API dedicada e o caminho Supabase executam a mesma regra transacional. Atualizações diretas do status para Em breve são bloqueadas para impedir que contornem o reset.

---

### Ajustes da Classificação Geral do INTERLAJE

Configuração sazonal exclusiva do INTERLAJE para administrar a pontuação por colocação, o bônus da cerimônia de abertura e as penalidades manuais por W.O.

- A aba exige a permissão independente `Ajustes da classificação geral`, com níveis de visualização e edição configuráveis por perfil; internamente, ela preserva a chave de permissão existente para manter os perfis já configurados.
- O bônus da abertura continua com pontuação inteira positiva, única por campeonato e temporada; alterar o valor recalcula o bônus de todas as atléticas já confirmadas.
- A pontuação por colocação possui vinte valores inteiros não negativos, do 1º ao 20º lugar, únicos por campeonato e temporada. A configuração inicial segue o regulamento: 24, 22, 20, 18, 16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2 e 1 ponto.
- Ao abrir uma nova temporada do INTERLAJE, a tabela de pontos por colocação é copiada da temporada anterior.
- A penalidade por W.O. possui um valor inteiro positivo, único por campeonato e temporada, e um contador manual por atlética ativa inscrita na edição.
- O desconto é calculado dinamicamente como `quantidade de W.O. × pontos descontados por W.O.`; contador zero remove a penalidade da atlética.
- Os valores globais e os contadores de W.O. podem ser alterados de Planejamento até Em andamento; em Encerrado, ficam disponíveis apenas para consulta.
- Cada alteração de pontuação, elegibilidade de bônus e contagem de W.O. registra no log administrativo o responsável, o contexto da edição e os valores anterior e novo.
- As atléticas podem ser marcadas ou desmarcadas apenas em Em revisão e Em andamento.
- As alterações de presença são selecionadas localmente e persistidas por um único comando de salvar; a lista e o atalho `Selecionar todas` incluem somente atléticas ativas inscritas na edição da temporada.
- Na aba Classificação, com modalidade e naipe selecionados, a subaba `Por grupos` apresenta os pontos efetivamente conquistados em cada chave. No admin, a separação usa sempre o chaveamento completo da temporada, inclusive quando não há partidas pendentes ou ao vivo no Controle ao Vivo. A subaba `Geral da modalidade` consolida todas as atléticas do recorte e as ordena pelos pontos de jogos e critérios oficiais de desempate, incluindo todas as fases já encerradas. Ela equaliza a pontuação de grupos com tamanhos diferentes pelo número máximo de jogos da modalidade: em grupos de três e quatro equipes, os pontos do grupo menor usam fator `1,5×`. A ordem das vagas de melhores primeiros e melhores segundos do mata-mata usa essa mesma pontuação equalizada, sem arredondamento. Em temporadas separadas, cada divisão possui sua própria classificação consolidada.
- A classificação geral do INTERLAJE soma os pontos atribuídos à posição de cada atlética na classificação geral da modalidade, do naipe e da divisão. A ordem da fase de grupos considera os pontos de partidas e os critérios de desempate configurados para a modalidade; posições após o 20º lugar recebem zero ponto. Um recorte sem resultado concluído ainda não concede pontos de colocação a nenhuma atlética. Atléticas desclassificadas naquele recorte permanecem identificadas na classificação, em último, mas recebem zero ponto de colocação e não influenciam a soma geral.
- Em chaves eliminatórias de quatro ou oito equipes, a classificação segue o encadeamento do chaveamento, sem ordenar os eliminados por pontos de campanha: campeão em 1º, vice em 2º, perdedor da semifinal do campeão em 3º e o outro semifinalista em 4º. Em uma chave de oito, os perdedores das quartas contra campeão, vice, 3º e 4º recebem, respectivamente, 5º, 6º, 7º e 8º. A disputa de terceiro lugar não altera essa ordem.
- Até a final, o sistema projeta a posição das equipes ainda vivas usando o resultado encerrado quando disponível e, nas partidas pendentes, a melhor campanha consolidada da fase de grupos. Essa projeção define os pontos de colocação da classificação geral e é confirmada ao término da final; ela não altera a ordem exibida na subaba `Geral da modalidade`, que segue pontos de jogos e desempates.
- O bônus de abertura é adicionado e as penalidades por W.O. são descontadas após a soma dos pontos de colocação, confirmados ou projetados. Os mesmos dados de classificação por modalidade ficam disponíveis no admin e na página pública.
- A classificação geral lista apenas as atléticas ativas inscritas na edição da temporada, inclusive sem pontuação ou bônus configurado, é atualizada após a gravação e sinaliza as atléticas com desempate geral pendente.
- Na classificação geral do INTERLAJE, no admin e no público, cada atlética pode exibir os badges `Bônus abertura +N pts` e `W.O. N · −M pts`.
- Esse sinal só é exibido no admin e na página pública após o encerramento de todas as partidas e sessões individuais da temporada, quando persistir um empate positivo sem ordem de desempate definida.
- Em revisão, as demais abas operacionais permanecem somente leitura; o bônus da abertura é a exceção de escrita para perfis com a permissão correspondente.

---

## Capacidades Transversais do Sistema

Funcionalidades que atravessam múltiplas páginas e módulos, sustentando a operação do sistema como um todo.

- **Atualização em tempo real** — jogos, tabelas de classificação, chaveamento, campeonatos e eventos da liga propagam alterações automaticamente para todos os clientes conectados sem necessidade de recarregar a página.
- **Controle de permissões por perfil e aba** — cada usuário admin acessa apenas o que seu perfil permite, com distinção entre visualizar e editar em cada módulo.
- **Histórico por temporada** — classificações, chaveamento e jogos são mantidos por temporada e campeonato, permitindo consulta histórica sem interferir nos dados da edição vigente.
- **Configuração sazonal por edição** — o formato da temporada, a política de divisões, disponibilidades e reservas operam por campeonato e ano, sem depender apenas do cadastro legado do campeonato.
- **Fase de grupos e mata-mata integrados** — a chave de um campeonato conecta automaticamente resultados da fase de grupos ao chaveamento eliminatório, com progressão automática de times conforme os resultados.
- **Filtros por contexto** — consultas e assinaturas são sempre filtradas por campeonato, temporada, modalidade, naipe, divisão, time ou grupo conforme o contexto ativo, evitando carregamento de dados desnecessários.
- **Regras por modalidade** — pontuação, sets, cartões e critérios de desempate são configurados por esporte e aplicados automaticamente na operação de partidas e no cálculo de classificação.
- **Classificação efetiva consolidada** — a pontuação oficial pode combinar resultados de partidas coletivas e sessões individuais na mesma temporada.
- **Integração entre operação e exibição** — ações realizadas no painel (iniciar jogo, atualizar placar, encerrar partida) refletem imediatamente nas páginas públicas sem intervenção adicional.
- **Presença de visitantes online** — a contagem de visitantes conectados pode ser exibida em áreas configuradas, como a página Ao Vivo.
- **Controle de manutenção granular** — o bloqueio de acesso público pode ser aplicado globalmente ou página a página, com mensagem customizável, sem afetar o acesso de administradores autenticados.
