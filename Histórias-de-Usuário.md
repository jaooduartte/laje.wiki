## Autenticação

### Acesso administrativo

**Como** administrador  
**Quero** acessar o painel usando meu identificador e senha  
**Para que** eu possa gerenciar campeonatos, jogos e configurações do sistema

**Critérios de aceite**

- O sistema solicita primeiro o identificador (e-mail ou usuário) e consulta o estado da conta antes de pedir a senha.
- Se a senha estiver ativa, o usuário informa a senha e o sistema autentica pelo backend dedicado.
- Se as credenciais forem inválidas, o sistema exibe mensagem de erro sem revelar detalhes de segurança.
- Após autenticação, o sistema valida no servidor se o usuário tem permissão de acesso ao painel.
- Caso o usuário não possua permissão, o acesso é negado, nenhuma informação administrativa é carregada e o usuário é redirecionado com mensagem de acesso negado.
- O acesso bem-sucedido é registrado para auditoria.

---

### Primeiro acesso e definição de senha

**Como** administrador recém-cadastrado com senha pendente  
**Quero** definir minha senha no primeiro acesso  
**Para que** eu possa ativar minha conta e acessar o painel com segurança

**Critérios de aceite**

- Ao informar identificador com senha pendente, o sistema abre o fluxo de criação de senha em vez de solicitar a senha atual.
- O usuário informa nova senha e confirmação; o sistema valida mínimo de caracteres e igualdade entre os campos.
- Após definir a senha corretamente, o usuário é autenticado automaticamente sem precisar repetir o acesso.
- O status da senha é atualizado para ativo.

---

## Área Pública

### Página Ao Vivo

**Como** torcedor  
**Quero** acompanhar em tempo real o que está acontecendo nos campeonatos  
**Para que** eu possa seguir as partidas e resultados sem precisar recarregar a página

**Critérios de aceite**

- A página prioriza a exibição de campeonatos na seguinte ordem: em andamento, em breve, em planejamento e, por fim, o primeiro disponível.
- Jogos são listados por estado: ao vivo, em breve e finalizados.
- Na aba Resumo, os próximos jogos seguem a sequência operacional do dia, intercalando as quadras conforme a posição programada de cada partida.
- Sessões de modalidades individuais também são exibidas como cards na programação pública e participam da mesma paginação cronológica dos jogos.
- É possível filtrar jogos por esporte/modalidade.
- A classificação do campeonato selecionado é exibida e pode ser filtrada por esporte e naipe.
- Quando houver fase de mata-mata em andamento, a chave do campeonato é exibida.
- Alterações de placar, status e classificação se refletem automaticamente na página sem recarregamento.
- O sistema possui suporte a presença online para contagem de visitantes.
- Caso não existam campeonatos em nenhum estado disponível, a página deve exibir estado vazio com mensagem apropriada.

---

### Página Campeonatos

**Como** torcedor  
**Quero** consultar classificação, chave e histórico de um campeonato  
**Para que** eu entenda a situação dos times na edição atual e em temporadas anteriores

**Critérios de aceite**

- É possível selecionar o campeonato e navegar entre temporadas por ano.
- A classificação é exibida segmentada por modalidade, naipe e divisão.
- A chave completa (fase de grupos e mata-mata) é exibida com times, resultados e vencedores.
- O histórico de resultados pode ser filtrado por time ou atlética.
- Quando o campeonato tiver fase de grupos, é possível filtrar por grupo.
- Informações de campeão são exibidas quando disponíveis para a temporada selecionada.

---

## Jogos

### Controle ao vivo de partida

**Como** operador de mesa  
**Quero** operar uma partida em tempo real  
**Para que** o público acompanhe placar, parciais e cartões atualizados durante o jogo

**Critérios de aceite**

- Apenas usuários com permissão de edição na aba de controle podem operar partidas; demais usuários só visualizam.
- É possível iniciar uma partida, alterando o status para ao vivo.
- Para modalidades baseadas em pontuação contínua, é possível atualizar o placar por time.
- Para modalidades por parciais, é possível registrar e atualizar cada parcial.
- Para modalidades com cartões, é possível registrar cartões amarelos e vermelhos por time.
- Todas as alterações são salvas automaticamente com atraso controlado (debounce), evitando múltiplas gravações em sequência.
- O sistema não exige confirmação manual para persistência das alterações.
- Em caso de falha na persistência, o sistema deve indicar erro e permitir nova tentativa.
- Ao encerrar a partida, o status muda para finalizado e o sistema recalcula classificação e progressão no chaveamento. Quando for a final, registra o vencedor e atualiza a chave sem tentar criar uma rodada posterior.
- As atualizações se propagam quase em tempo real por meio de eventos do sistema para as páginas públicas e para outros clientes conectados.
- Em cenários de alterações simultâneas, o sistema deve priorizar o último estado persistido, conforme comportamento do backend.
- A visão operacional deve mostrar todas as partidas ao vivo e no máximo dois jogos agendados por local e quadra; a fila completa paginada deve permanecer acessível sem perder os filtros aplicados.
- Um jogo agendado deve exibir apenas informações de fila, W.O. e início. Controles de placar, sets e cartões são disponibilizados somente depois que ele estiver ao vivo.
- No Voleibol do INTERLAJE, partidas fora da final são melhor de três sets; a final principal da chave é melhor de cinco e só pode ser encerrada em 3 × 0, 3 × 1 ou 3 × 2. A disputa de terceiro lugar segue a regra das demais partidas.
- Em mata-mata empatado de Futebol Society, Beach Soccer ou Futsal, o operador pode marcar que a decisão foi nos pênaltis e informar o placar de cada atlética. A disputa precisa definir vencedor; o resultado mantém o placar regulamentar, registra a vitória e derrota conforme a pontuação configurada e avança o vencedor na chave.

---

## Classificação

### Atualização automática de classificação

**Como** organizador de campeonato  
**Quero** que a tabela de classificação seja recalculada automaticamente ao final de cada partida  
**Para que** os dados estejam sempre atualizados sem intervenção manual

**Critérios de aceite**

- Ao concluir uma partida, o sistema atualiza as estatísticas de cada time: vitórias, empates, derrotas, gols pró, gols contra, saldo e pontos.
- Quando a modalidade utiliza cartões, eles também são computados na classificação.
- As regras de pontuação por vitória, empate e derrota seguem a configuração da modalidade.
- Os critérios de desempate (pontos, saldo, gols pró, confronto direto, cartões, etc.) seguem as regras definidas para cada modalidade.
- Ao excluir uma partida, a classificação afetada é reconstruída automaticamente.
- A classificação exibida deve refletir exatamente os dados persistidos no banco após cada atualização.
- Quando um mata-mata dessas modalidades for decidido nos pênaltis, o vencedor oficial recebe os pontos de vitória configurados e o perdedor os de derrota; os gols da disputa não entram em gols pró, contra ou saldo.
- Não deve existir divergência entre classificação pública e administrativa.
- A atualização da classificação ocorre de forma consistente com os dados persistidos no banco.
- Ao selecionar uma modalidade e um naipe com fase de grupos, a classificação é exibida em tabelas independentes por grupo.
- A classificação por grupos é calculada exclusivamente com jogos finalizados da fase de grupos; partidas de mata-mata não alteram pontos, saldo, cartões nem ordem dos classificados desse recorte.
- No Voleibol, as visões por grupos e geral da modalidade exibem as métricas de sets e pontos de rally da mesma fonte: `PC`, `SP`, `SV`, `PR`, `PA`, `SA` e `PTS`. `PR` fica à direita de `SV`, e `PA` é a razão entre pontos de rally vencidos e sofridos.
- No admin, os filtros de melhores primeiros e melhores segundos consultam exclusivamente jogos finalizados da fase de grupos. Neles, PTS exibe o valor proporcional entre grupos de tamanhos diferentes; após empate em pontos comparativos, saldo e os demais critérios oficiais permanecem brutos.
- Cada tabela de grupo inclui todas as atléticas participantes daquele recorte, inclusive as que ainda não disputaram partidas, com zero jogo e zero ponto quando aplicável.
- Sem filtro simultâneo de modalidade e naipe, ou sem grupos configurados, a classificação permanece em uma tabela única; não são incluídas atléticas fora do recorte selecionado.

---

## Chave

### Geração da chave do campeonato

**Como** organizador de campeonato  
**Quero** gerar a estrutura de grupos e mata-mata por meio de um assistente  
**Para que** o campeonato tenha chave, agenda e visualização pública configurados corretamente

**Critérios de aceite**

- O assistente guia o organizador por 13 etapas: formato da temporada, modalidades do campeonato, participantes, atléticas por modalidade, naipes, configuração de grupos, agenda, sessões das modalidades individuais, disponibilidade por modalidade, disponibilidade das atléticas, prioridade/reserva/programação das finais, sorteio dos grupos e revisão.
- Cada etapa possui validação própria com mensagens de erro claras.
- O sistema permite gerar uma prévia antes de confirmar a geração.
- O sistema permite configurar a temporada com divisões separadas ou unificadas, conforme a edição do campeonato.
- O sistema permite restringir disponibilidade por modalidade, por atlética e por recurso antes da geração.
- Sessões de Atletismo e Natação possuem slot oficial próprio, com dia, período e recurso definidos no wizard.
- O sistema permite programar blocos manuais de final por quadra, dia e período; a sequência de naipes é derivada automaticamente dos naipes ativos da modalidade e divisão, com feminino antes de masculino ou somente misto.
- Um bloco manual de final pode autorizar a final de uma modalidade em uma quadra mesmo quando ela não atende à compatibilidade padrão do recurso. Por ser uma reserva explícita do organizador, sua configuração não é apagada por uma indisponibilidade da etapa 9; conflitos operacionais continuam sendo informados antes da geração.
- Se houver conflito de horário, local, quadra, recurso reservado ou indisponibilidade operacional, o sistema informa e aguarda correção.
- Após confirmar, os grupos, jogos da fase de grupos e agenda são gerados e salvos.
- O mata-mata coletivo é pré-criado como árvore completa de placeholders agendados, com confrontos `A definir` até que os classificados sejam conhecidos.
- Quando um confronto eliminatório passa a ter as duas atléticas definidas, o jogo real herda exatamente a agenda planejada do placeholder.
- Para gerar o mata-mata, o sistema verifica se há empates pendentes de resolução; se houver, exige resolução antes de prosseguir.
- A visualização da chave é atualizada automaticamente quando resultados ou estrutura forem alterados.
- Times classificados para fases seguintes devem ser corretamente derivados dos resultados anteriores, sem reutilização indevida de participantes fixos.
- O lado estrutural de cada confronto é definido pelo modo de pareamento e pela classificação histórica da fase de grupos, nunca pelo horário, fila ou número exibido do jogo.
- Trocas de agenda entre jogos da mesma fase preservam slot, participantes e vínculos de progressão. Se uma correção encontrar jogo finalizado sem correspondência única com o slot esperado, ela é bloqueada e não reescreve resultado nem participantes.

---

## Modalidades Individuais

### Controle ao vivo de sessão individual

**Como** operador do campeonato  
**Quero** registrar provas e resultados de Atletismo e Natação em uma sessão única por modalidade  
**Para que** a pontuação oficial dessas modalidades seja consolidada corretamente no campeonato

**Critérios de aceite**

- Cada sessão individual é configurada por modalidade, naipe e divisão quando aplicável.
- O operador acessa uma sessão geral, não uma sequência de partidas tradicionais entre duas atléticas.
- Dentro da sessão, o operador abre uma modal por prova e informa atlética, atleta, raia, situação e resultado. Quando necessário, cadastra somente o nome do atleta na própria modal.
- Provas cronometradas usam o menor tempo; salto e arremesso recebem três tentativas e usam a maior marca. W.O. e desclassificação não pontuam.
- Cada atlética pode ter até três registros em prova individual de Natação, revezamento tem um registro por atlética e pontuação dobrada, e Atletismo exige ao menos duas atléticas confirmadas.
- O sistema limita a 18 atletas por atlética, modalidade e naipe e desclassifica automaticamente o atleta que exceder quatro provas, inclusive no revezamento. Documentos e punições disciplinares permanecem na conferência da súmula física.
- Um usuário com permissão de edição de Classificação pode desclassificar uma atlética antes ou durante o campeonato, no recorte de modalidade, naipe e divisão. A ação está disponível em revisão, em andamento e encerrado e não pode ser revertida pela interface.
- Uma atlética desclassificada não aparece para cadastro de atleta nem lançamento no Controle ao Vivo. Se já houver resultados naquele recorte, eles passam a `DSQ`, não pontuam e as demais posições são recalculadas.
- A atlética permanece visível em último lugar, com zero ponto e selo de desclassificada, tanto na classificação administrativa quanto na pública.
- A pontuação parcial da sessão pode ser acompanhada antes do encerramento oficial.
- A pontuação é recalculada ao confirmar cada prova e permanece consultável na classificação do admin e no painel público.
- A classificação geral passa a considerar as modalidades individuais junto das modalidades coletivas.

---

## Painel Administrativo

### Gestão de usuários e permissões

**Como** administrador do sistema  
**Quero** gerenciar usuários administrativos e controlar o que cada um pode acessar  
**Para que** apenas pessoas autorizadas operem as áreas corretas do painel

**Critérios de aceite**

- É possível listar usuários com nome, identificador de acesso, perfil, status da senha (pendente ou ativo) e data do último acesso.
- É possível criar usuários com identificador, nome, senha opcional e perfil; usuários sem senha definida passam pelo fluxo de primeiro acesso.
- É possível editar nome, identificador e redefinir senha, com opção de marcar como pendente para forçar novo primeiro acesso.
- É possível associar perfis de sistema (administrador, mesa, eventos) ou perfis customizados.
- Perfis customizados permitem configurar nível de acesso por aba: nenhum, visualizar ou editar.
- Perfis críticos de sistema possuem restrições de edição.

---

## Auditoria

### Consulta a registros de ações administrativas

**Como** administrador  
**Quero** consultar o histórico de ações realizadas no painel  
**Para que** eu possa rastrear alterações, acessos e operações sensíveis

**Critérios de aceite**

- O painel exibe uma aba de registros com histórico de ações administrativas.
- São registradas: criação, edição e exclusão de jogos, times, modalidades, campeonatos, eventos e usuários; alterações de configurações de acesso público; acessos ao sistema; e alterações de senha.
- Cada registro contém: tipo de ação, recurso afetado, identificador do registro, dados anteriores e novos, usuário responsável e data/hora.
- Para partidas, o registro exibe o placar anterior e o novo quando houver alteração.
- É possível filtrar por tipo de ação, recurso, usuário responsável e período.
- Registros de auditoria seguem as regras de integridade definidas no backend.
- Os registros devem ser exibidos ordenados por data/hora em ordem decrescente.
