## Visão Geral

Os fluxos representam o comportamento do sistema sob diferentes cenários de uso.

Eles conectam:

- usuário
- interface
- regras de negócio
- dados

---

## Fluxo de Login

### Descrição

Processo de autenticação e validação de acesso administrativo, começando pela resolução do estado da conta e terminando na checagem de permissão no painel.

### Etapas

1. Usuário acessa tela de login
2. Informa identificador
3. Sistema resolve o estado da conta
4. Se a senha estiver ativa, informa senha e autentica
5. Se a senha estiver pendente, define nova senha
6. Sistema valida a permissão de acesso ao painel
7. Redireciona para o painel admin

---

### Primeiro acesso

1. Usuário informa identificador
2. Sistema detecta senha pendente
3. Solicita criação de senha
4. Usuário é autenticado automaticamente

---

```mermaid
flowchart TD
  A([Acessa tela de login]) --> B{Já autenticado?}
  
  B -->|Sim| Z([Acesso ao painel])
  B -->|Não| C[Informa identificador]

  C --> D[Verifica estado da conta]

  D --> E{Estado da conta}

  E -->|Não encontrado| E1([Erro exibido])
  E -->|Senha pendente| F[Define nova senha]
  E -->|Senha ativa| G[Informa senha]

  F --> H[Finaliza configuração de senha]
  H --> I[Autentica automaticamente]

  G --> J{Credenciais válidas?}

  J -->|Não| J1([Erro exibido])
  J -->|Sim| I

  I --> K[Registra login]
  K --> L[Carrega permissões]

  L --> M{Possui acesso ao painel?}

  M -->|Não| M1([Acesso negado])
  M -->|Sim| Z
```

---

## Fluxo de Jogo ao Vivo

### Descrição

Controle em tempo real de partidas.

### Etapas

1. Admin inicia jogo
2. Sistema muda o status da partida para em andamento
3. Operador atualiza placar, sets e cartões
4. Sistema salva as alterações automaticamente
5. As páginas públicas recebem atualização em tempo real
6. Jogo é finalizado
7. Classificação e chaveamento são atualizados

### Desempenho da aba

Os cards operacionais de jogos agendados, jogos ao vivo e sessões individuais usam uma superfície leve, sem efeito de desfoque. Durante a rolagem, apenas os cards visíveis são renderizados integralmente. Jogos ao vivo continuam destacados por borda e fundo vermelho suave.

Ao abrir a aba, a fila recebe uma única atualização. As atualizações posteriores continuam ocorrendo pelas ações do operador e pelos eventos em tempo real.

---

```mermaid
flowchart TD
  A([Acessa Controle ao Vivo]) --> B[Carrega partidas do campeonato]
  B --> C[Seleciona partida]
  C --> D{Possui permissão de edição?}
  D -->|Não| D1([Visualização apenas])
  D -->|Sim| E[Inicia partida]
  E --> F[Atualiza status para Em andamento]
  F --> G[Atualiza placar sets e cartões da partida]
  G --> H[Salvamento automático]
  H --> I[Persiste dados no banco]
  I --> J[Dispara atualização em tempo real]
  J --> K([Páginas públicas são atualizadas])
  G --> L{Encerrar partida?}
  L -->|Não| G
  L -->|Sim| M[Atualiza status para Finalizado]
  M --> N([Classificação e chaveamento são atualizados])
```

---

## Fluxo de Classificação

### Descrição

Atualização automática da tabela.

### Etapas

1. Jogo finalizado
2. Sistema recalcula estatísticas
3. Aplica regras de pontuação
4. Aplica critérios de desempate
5. Atualiza classificação

---

```mermaid
flowchart TD
  A([Jogo finalizado]) --> B[Resultado salvo no banco]
  B --> C[Atualiza classificação]
  C --> D[Filtra por campeonato temporada esporte e naipe]
  D --> E[Aplica pontuação por modalidade]
  E --> F[Aplica critérios de desempate]
  F --> G[Classificação atualizada]
  G --> H[Dispara atualização em tempo real]
  H --> I([Página pública atualizada])
  H --> J([Tela de campeonatos atualizada])
```

---

## Fluxo de Geração de Chave

### Descrição

Criação da estrutura de campeonato.

### Etapas

1. Definir participantes
2. Configurar grupos
3. Distribuir times
4. Gerar jogos
5. Definir classificados
6. Gerar fase eliminatória

---

```mermaid
flowchart TD
  A([Acessa configuração de chaveamento]) --> B[Define participantes e modalidades]
  B --> C[Distribui times nos grupos]
  C --> D[Configura agenda e locais]
  D --> E[Inicia job durável de pré-visualização]

  E --> E1[Worker processa lotes curtos]
  E1 --> E2{Job concluído?}
  E2 -->|Não| E1
  E2 -->|Sim| F

  F{Existe conflito?}

  F -->|Sim| F1([Exibe erro])
  F1 --> D

  F -->|Não| G[Materializa a programação armazenada]

  G --> H{Existe empate pendente?}

  H -->|Sim| H1[Administrador resolve empate]
  H1 --> H

  H -->|Não| I[Gera fase eliminatória]

  I --> J[Dispara atualização em tempo real]
  J --> K([Chave publicada])
```

---

## Fluxo de Administração

### Descrição

Fluxo geral de acesso e operação dentro do painel administrativo, considerando permissões de visualização e edição.

### Ações principais

- gerenciar jogos
- gerenciar usuários
- configurar sistema
- consultar logs

---

```mermaid
flowchart TD
  A([Usuário autenticado]) --> B[Carrega perfil e permissões]

  B --> C{Possui acesso ao painel administrativo?}

  C -->|Não| C1([Acesso negado])
  C -->|Sim| D[Exibe abas disponíveis]

  D --> E[Seleciona aba e executa ação]

  E --> F{Nível de acesso}

  F -->|Visualizar| G([Exibe dados])
  F -->|Editar| H[Salva alterações no sistema]

  H --> I[Dispara atualização em tempo real]
  I --> J([Interface atualizada])

  J --> D
```

---

## Fluxo de Acesso Público

### Descrição

Fluxo geral de navegação pública, considerando regras de manutenção, bloqueio de páginas e atualização dos dados exibidos.

### Etapas

1. Acessa site
2. Navega entre páginas
3. Visualiza jogos/eventos
4. Recebe atualizações em tempo real

---

```mermaid
flowchart TD
  A([Visitante acessa a página inicial]) --> B[Carrega configurações de acesso público]

  B --> C{Sistema em manutenção?}

  C -->|Sim| D{Usuário é administrador autenticado?}
  D -->|Não| D1([Exibe tela de manutenção])
  D -->|Sim| E[Seleciona página]

  C -->|Não| E

  E --> F{Página está bloqueada?}

  F -->|Sim| G{Usuário é administrador autenticado?}
  G -->|Não| G1([Acesso indisponível])
  G -->|Sim| H[Exibe conteúdo]

  F -->|Não| H

  H --> I[Consulta dados do sistema]
  I --> J[Dispara atualização em tempo real]

  J --> K([Página pública exibida])
  J --> L([Presença de usuário registrada])
```
