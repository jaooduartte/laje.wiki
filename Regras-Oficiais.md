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

### Regulamento Interlaje 2026

O Regulamento do Interlaje 2026 passou a orientar diretamente a configuração sazonal do campeonato, a definição das modalidades oficiais, os critérios de desempate e a trilha operacional das modalidades individuais.

As definições principais refletidas no sistema incluem:

- modalidades oficiais do Interlaje: **Basquetebol, Futsal, Handebol, Voleibol, Atletismo e Natação**
- configuração sazonal por temporada com divisões **separadas** ou **unificadas**
- políticas de movimentação entre divisões ao final da temporada
- trilha própria de sessões, provas e pontuação para **Atletismo** e **Natação**
- critérios específicos de desempate por modalidade, incluindo **cartões azuis** e **penalidades de 2 minutos** no Handebol
- comparação proporcional entre melhores segundos e terceiros de grupos com tamanhos diferentes, conforme Art. 8º
- classificação geral por colocação final de cada modalidade, naipe e divisão, conforme Art. 33

> Diferente das edições anteriores, parte relevante do regulamento do Interlaje 2026 deixou de depender de comportamento hardcoded e passou a ser modelada explicitamente no wizard, nas configurações sazonais e nas modalidades do campeonato.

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
- Campeonatos podem operar com divisões separadas ou unificadas por temporada, o que afeta segmentação de times, geração da chave e leitura da classificação.
- A temporada é representada por `season_year` dentro do campeonato e dos jogos, permitindo histórico por edição sem duplicar entidades.
- A movimentação sazonal entre divisões é exclusiva do INTERLAJE e ocorre no fechamento sazonal, preservando o histórico da classificação concluída.

---

### Modalidades e configuração competitiva

- Cada modalidade é configurada por campeonato na entidade `championship_sports`, podendo ter regras distintas entre edições.
- A regra de resultado pode ser por **pontos** (gols) ou por **parciais** (sets), definindo como o placar é registrado e como a classificação é calculada.
- Quando a modalidade usa parciais, o sistema permite registrar e atualizar cada parcial individualmente durante a operação ao vivo.
- O suporte a **cartões amarelos e vermelhos** é configurável por modalidade e afeta o registro durante a partida e o cálculo de classificação.
- No **Handebol**, o sistema também suporta **cartões azuis** e **penalidades de 2 minutos** como agregados disciplinares oficiais de desempate.
- A pontuação por resultado (vitória, empate, derrota) é definida por modalidade e aplicada automaticamente no cálculo de classificação.
- Os **critérios de desempate** seguem a regra definida para a modalidade no contexto do campeonato (pontos, saldo, gols pró, confronto direto, cartões, etc.).
- No Interlaje, a ordem regulamentar é resolvida no banco e a interface apenas apresenta a classificação retornada; empates que chegam ao sorteio ficam pendentes de decisão auditável da organização.
- A duração padrão da partida é usada na geração automática de agenda.
- No Interlaje, **Atletismo** e **Natação** usam configuração própria de prova e pontuação, sem depender do motor de partidas entre duas atléticas.

### Classificação e desempate do Interlaje

A política oficial é persistida em `championship_sports.classification_policy`, é somente leitura na administração e é retornada junto da classificação. Na aba **Modalidades**, o INTERLAJE exibe essa política persistida para cada modalidade, sem permitir edição. A interface não pode usar nome de atlética como critério esportivo; se todos os critérios forem esgotados, a classificação fica pendente até o sorteio ou decisão registrada.

| Modalidade | Ordem aplicada |
| --- | --- |
| Basquete | pontos, pontos average, confronto direto entre exatamente duas equipes, saldo, pontos pró, menos pontos sofridos, menos expulsões, sorteio |
| Futsal | pontos, confronto direto entre exatamente duas equipes, saldo, gols pró, menos vermelhos, menos amarelos, sorteio |
| Handebol | pontos, confronto direto entre exatamente duas equipes, saldo, menos gols sofridos, menos azuis, menos vermelhos, menos amarelos, menos penalidades de 2 minutos, sorteio |
| Voleibol | pontos, sets average, confronto direto entre exatamente duas equipes, sets vencidos, pontos de rally vencidos, menos sets perdidos, menos pontos de rally sofridos, menos vermelhos, menos amarelos, sorteio |

Em Basquete e Voleibol, o average é a razão entre produção e sofridos. Quando o divisor é zero e a produção é positiva, o valor é máximo. Os pontos de rally do Voleibol são métricas próprias, apuradas de `match_sets`, e não reutilizam campos de gol.

Para preencher e ordenar as sementes de uma chave eliminatória de Voleibol do Interlaje com grupos de tamanhos diferentes, a comparação entre grupos preserva a classificação interna de cada grupo e normaliza as métricas acumuladas pelo total programado de confrontos do grupo. A ordem entre primeiros, segundos ou demais posições comparáveis é: pontos proporcionais, saldo de pontos de rally proporcional, pontos de rally vencidos proporcionais, menos pontos de rally sofridos proporcionais, sets average, sets vencidos proporcionais, menos sets perdidos proporcionais, menos vermelhos proporcionais, menos amarelos proporcionais e sorteio. Os filtros administrativos de melhores primeiros e melhores segundos consultam essa mesma classificação e mostram essas métricas normalizadas; J, V, E e D permanecem como o registro real da fase de grupos. O modo de cruzamento configurado na competição apenas distribui essas sementes nos slots; horários, quadras, números dos jogos e caminhos de semifinal são preservados.

Na Natação, a menor marca de tempo classifica cada prova e um empate exige swim-off de 50 m na mesma categoria. No Atletismo, corrida usa o menor tempo e salto/arremesso a maior marca; empate de marca exige repetição até definir o primeiro colocado, e corrida pode ser resolvida por câmera e arbitragem. Esses critérios são apurados pela arbitragem e pela súmula física; o sistema recebe somente a colocação final das atléticas. Em ambas, revezamento vale em dobro e o desempate geral segue pontos, depois maior número de primeiros lugares, segundos lugares e assim sucessivamente até os vigésimos lugares.

Quando a política altera classificados de uma competição, a auditoria deve comparar as vagas atuais. Havendo jogo eliminatório ao vivo ou finalizado, a chave torna-se histórica: uma atlética que não participa desse eliminatório pode receber os W.O.s na fase de grupos sem regenerar o mata-mata; uma atlética participante não pode ser desclassificada por esse fluxo. A classificação pode ser atualizada sem modificar resultado ou programação já existente.

Uma desclassificação administrativa mantém os W.O.s e a nova classificação da fase de grupos. Enquanto todos os eliminatórios estiverem agendados, o sistema recalcula os classificados e os distribui nos mesmos slots conforme o modo de cruzamento configurado para a competição na temporada, preservando horários, quadras, números e caminhos de semifinal. Quando já houver eliminatório ao vivo ou finalizado, a chave não é regenerada; a regra só permite a desclassificação se a atlética não participar desses jogos históricos.

---

### Jogos

- Todo jogo deve estar vinculado a um campeonato, temporada, modalidade, naipe e dois times.
- O naipe é obrigatório e afeta a segmentação da classificação e da chave.
- A divisão é usada quando o campeonato opera com divisões, diferenciando confrontos e classificações por nível.
- O status da partida segue o ciclo: **agendado → ao vivo → finalizado**.
- O placar é registrado por pontos ou por parciais conforme a regra da modalidade.
- Cartões são registrados por time quando a modalidade suporta.
- Para modalidades com cartões, o cartão amarelo pode ser associado opcionalmente a um atleta durante a Conferência de Súmula. Cada cartão vermelho direto exige um atleta identificado. Os vínculos individuais nunca alteram os totais de cartões da equipe na partida e são removidos quando excedem o total amarelo corrigido na edição do jogo.
- Exceto no Handebol, dois cartões amarelos no mesmo contexto competitivo geram vermelho disciplinar derivado e uma suspensão para a próxima partida da equipe. Após a partida seguinte ser encerrada, o par é consumido para o novo ciclo; o histórico permanece consultável. A identificação é informativa nesta versão e não bloqueia fluxos operacionais.
- O reset de amarelos é único por campeonato e temporada: sem reset, quartas de final ou semifinal. Se a fase escolhida não existir em uma chave, aplica-se a próxima fase eliminatória disponível na ordem quartas, semifinal e final. Não há reset em campeonato sem mata-mata.
- Exceto no Handebol, cartão vermelho direto suspende o atleta na próxima partida. O reset de amarelos não cancela uma suspensão por vermelho direto. Vermelho direto e vermelho por acúmulo no mesmo jogo resultam em uma única suspensão, com os dois motivos registrados.
- No Handebol, cartões amarelos e vermelhos diretos permanecem no histórico individual, mas não acumulam pendência, não geram suspensão para a próxima partida e não exibem histórico de suspensão cumprida. A eventual consequência disciplinar de cartão azul continua fora da automação atual.
- Ao finalizar uma partida, a classificação é recalculada automaticamente e a progressão na chave é atualizada.
- Ao excluir uma partida, os dados derivados afetados são reconstruídos.
- A geração automática de agenda valida conflitos de horário, local e quadra, exibindo mensagens de conflito ao administrador.
- Na fase de grupos, o descanso da atlética é calculado entre jogos do **mesmo naipe**, independentemente da modalidade. Na mesma quadra, uma atlética que participou do jogo na posição 1 só pode voltar a jogar a partir da posição 5. A posição é a posição física do horário na sequência da quadra; janelas ainda vazias também contam como posições disponíveis. Quando os jogos estão em quadras diferentes, o intervalo mínimo equivale a quatro vezes a maior duração entre as duas partidas.
- Jogos de naipes diferentes não geram intervalo mínimo de descanso entre si. Conflitos físicos de ocupação da mesma quadra continuam bloqueados normalmente.
- Na troca manual de jogos, a simulação usa a mesma política da prévia exata: a alternativa precisa preservar a agenda e as disponibilidades configuradas, além do descanso das atléticas envolvidas. A troca permanece limitada à mesma modalidade, naipe e quadra; quando o descanso reduzido entre modalidades for necessário, a opção é identificada antes da confirmação.
- A realocação emergencial pode mover, em lote, somente jogos agendados para uma quadra compatível de um dia já configurado. A operação mostra uma prévia e exige motivo. Ela pode antecipar permanentemente o início configurado da data quando receber um horário anterior ao atual e, nesse caso, reorganiza os jogos agendados da quadra de destino; também pode ampliar o fim configurado do dia. Ela ultrapassa disponibilidades de modalidade e atlética, mas nunca permite sobreposição física na quadra nem reduz o descanso obrigatório. Uma realocação confirmada passa a ser reserva manual protegida para evitar que uma redistribuição automática a sobrescreva.
- Um jogo agendado pode ser guardado para realocação por decisão administrativa, com motivo obrigatório e observação opcional. A retenção não cancela o confronto: preserva participantes e a referência ao número anterior, remove sua logística atual e exige uma nova realocação explícita da CO para voltar à programação. Jogos ao vivo ou finalizados não podem ser guardados, e um lote inválido não é aplicado parcialmente.
- O encaixe individual em horário livre aceita um único jogo agendado e exige escolha explícita de um slot calculado para uma quadra compatível. A operação preserva jogos anteriores e pode reposicionar somente partidas agendadas posteriores até a próxima ocupação fixa. Ela mantém bloqueios de ocupação física, intervalos, descanso e permissão, revalida a revisão antes da aplicação atômica e só pode ampliar o fim da data de destino; o início do dia não é alterado.
- O ajuste operacional de intervalos usa a mesma data da agenda e pode afetar todas as quadras ou uma seleção delas. Nenhuma partida é transferida para outro dia; a pausa criada, editada ou removida recalcula exclusivamente a cronologia das quadras selecionadas. Jogos agendados, ao vivo e encerrados podem receber o novo horário programado, mas mantêm status, placar, súmula, participantes e resultado. A confirmação exige uma prévia atual, bloqueia colisões físicas, sessões individuais, reservas rígidas e representação e exige aceite explícito para ampliar o fim configurado do dia; a operação é registrada no log administrativo.
- Jogos de mata-mata não recebem essa restrição de descanso, pois sua sequência depende da progressão dos confrontos.

---

### Classificação

- A classificação é **derivada** dos resultados das partidas. Não é inserida manualmente.
- É recalculada automaticamente ao finalizar ou excluir partidas.
- É segmentada por campeonato, temporada, modalidade, naipe e divisão.
- As regras de pontuação e os critérios de desempate seguem a configuração da modalidade no campeonato.
- A ordenação respeita a regra de desempate aplicada à modalidade no campeonato.
- A classificação geral oficial da temporada pode consolidar modalidades coletivas e modalidades individuais finalizadas.
- No Interlaje, a classificação geral não soma pontos de partidas: cada colocação final confirmada de modalidade, naipe e divisão converte para a escala do Art. 33 (24 a 1 ponto). O bônus de abertura é lançado separadamente, com justificativa e auditoria.

---

### Modalidades individuais

- **Atletismo** e **Natação** operam por sessões únicas por modalidade, naipe e divisão quando aplicável.
- Cada sessão tem dia, período e recurso oficial definidos na configuração do campeonato.
- Provas individuais usam colocação final oficial como entrada de resultado.
- O admin registra somente a atlética de cada colocação apurada oficialmente em campo. A mesma atlética pode ocupar posições repetidas e posições não preenchidas não recebem pontuação; a conferência da súmula é manual.
- O W.O. é declarado por prova, vale zero ponto e não produz retirada automática da modalidade nem efeito cumulativo entre provas.
- A desclassificação da atlética na modalidade é uma decisão administrativa da aba Classificação: zera os registros dela e preserva as posições das demais atléticas.
- Tempos, distâncias, atletas, titulares de revezamento e critérios técnicos de desempate permanecem sob responsabilidade da arbitragem presencial.
- A pontuação das modalidades individuais é configurada no wizard por modalidade, em uma tabela explícita de colocações (`1º..Nº`) com pontos por posição.
- O preset inicial do Interlaje continua sendo **24, 22, 20, 18, 16, 15 ... até 1 ponto**, mas o operador pode ajustar a quantidade de colocações pontuadas e o valor de cada posição.
- O multiplicador de revezamento continua configurável por modalidade, com padrão **2x**.
- A consolidação oficial da pontuação só acontece após o encerramento da sessão individual.
---

### Chave / Bracket

- A estrutura da chave é gerada a partir da configuração do campeonato por um assistente em etapas.
- A **fase de grupos** define times, grupos, agenda, locais, recursos e restrições operacionais. O sistema valida conflitos antes de confirmar a geração.
- O **mata-mata** é gerado a partir da classificação dos grupos conforme a configuração da chave. Empates pendentes de resolução bloqueiam a geração.
- O mata-mata coletivo passa a existir como árvore completa de placeholders planejados, com slots `A definir`, antes da definição final de todas as equipes classificadas.
- Quando a quantidade de classificados diretos não fecha a chave, o Interlaje completa somente as vagas necessárias com melhores segundos ou, quando já há dois classificados por grupo, melhores terceiros. Em grupos de tamanhos distintos, essa comparação usa pontos proporcionais, saldo, gols marcados, menos amarelos, menos vermelhos e sorteio.
- A chave progride automaticamente conforme os resultados das partidas são registrados.
- A configuração da chave pode incluir disputa de terceiro lugar ou outras definições conforme o regulamento do campeonato.
- A visualização da chave é atualizada em tempo real quando resultados ou estrutura são alterados.
- O wizard do campeonato inclui etapas explícitas de formato sazonal, agenda, sessões individuais, disponibilidades, reservas de recurso, programação manual das finais, sorteio e revisão.
- A programação manual das finais define blocos fortes por quadra, dia e período, preservando a ordem dos naipes e impedindo interleaving de outra modalidade dentro do bloco.
- A exceção de compatibilidade de quadra vale apenas para esses blocos de `FINAL`: jogos normais continuam obedecendo a compatibilidade padrão do recurso.
- A prévia exata e a agenda definitiva usam a mesma regra central de descanso. Se o encaixe guloso deixar uma partida pendente, a prévia tenta realocar uma partida já programada para outro horário compatível antes de declarar falha.
- Na fase de grupos, todos os confrontos são montados pelo mesmo round-robin da agenda definitiva. Dentro de cada modalidade, naipe e grupo, uma rodada só pode começar depois que todos os jogos das rodadas anteriores terminarem. O backtracking deve mover uma rodada posterior quando for necessário abrir espaço para uma rodada anterior pendente.
- O encaixe inicial e as redistribuições automáticas usam somente slots cujo início e término estejam dentro do horário configurado para o dia. A única exceção é a realocação emergencial confirmada: ela pode ampliar permanentemente o encerramento da data de destino após prévia e validações.

---

### Acesso e operação administrativa

- O acesso ao painel exige autenticação válida via backend dedicado e confirmação de permissão real no servidor.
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
- **Secretaria e elegibilidade documental** — o fluxo de caderno, validação documental e conferência formal de elegibilidade de atletas ainda não é um módulo completo do sistema.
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

*Complementar a esta página: [Requisitos Funcionais e Não Funcionais](./Requisitos-do-Sistema) · [Funcionalidades do Sistema](./Funcionalidades-do-Sistema)*
