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

Processo de autenticação de usuário administrativo.

### Etapas

1. Usuário acessa tela de login
2. Informa identificador e senha
3. Sistema valida credenciais
4. Redireciona para painel admin

---

### Primeiro acesso

1. Usuário informa identificador
2. Sistema detecta senha pendente
3. Solicita criação de senha
4. Usuário é autenticado automaticamente

---

> Inserir fluxograma de login

![Fluxo Login](./assets/fluxo-login.png)

---

## Fluxo de Jogo ao Vivo

### Descrição

Controle em tempo real de partidas.

### Etapas

1. Admin inicia jogo
2. Sistema muda status para "ao vivo"
3. Operador atualiza placar/sets/cartões
4. Sistema propaga mudanças em tempo real
5. Jogo é finalizado

---

> Inserir fluxograma de jogo ao vivo

![Fluxo Jogo](./assets/fluxo-jogo.png)

---

## Fluxo de Classificação

### Descrição

Atualização automática da tabela.

### Etapas

1. Jogo finalizado
2. Sistema recalcula estatísticas
3. Aplica regras de pontuação
4. Aplica critérios de desempate
5. Atualiza standings

---

> Inserir fluxograma de classificação

![Fluxo Classificação](./assets/fluxo-standings.png)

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
6. Gerar mata-mata

---

> Inserir fluxograma da chave

![Fluxo Chave](./assets/fluxo-chave.png)

---

## Fluxo de Administração

### Descrição

Operação geral do sistema pelo admin.

### Ações principais

- gerenciar jogos
- gerenciar usuários
- configurar sistema
- consultar logs

---

> Inserir fluxograma administrativo

![Fluxo Admin](./assets/fluxo-admin.png)

---

## Fluxo de Acesso Público

### Descrição

Interação do usuário final.

### Etapas

1. Acessa site
2. Navega entre páginas
3. Visualiza jogos/eventos
4. Recebe atualizações em tempo real

---

> Inserir fluxograma público

![Fluxo Público](./assets/fluxo-publico.png)