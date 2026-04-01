# Núcleo do Sistema

## Arquitetura

O sistema LAJE é estruturado em uma arquitetura web moderna baseada em:

- Frontend com componentes reutilizáveis e tipagem estática
- Backend integrado a banco relacional com regras de negócio
- Comunicação em tempo real para atualização de dados
- Separação clara entre:
  - camadas de apresentação
  - lógica de domínio
  - persistência de dados  [oai_citation:0‡Functional_and_non_functional_requirements.md](sediment://file_00000000be8c720eba0ff88e399100c4)

---

## Domínio do Sistema

### Entidades principais

- Campeonato
- Temporada
- Esporte
- Time
- Partida (Jogo)
- Evento da Liga
- Usuário Administrativo
- Classificação (Standings)
- Chave (Bracket)

---

### Relacionamentos

- Um campeonato possui múltiplas temporadas
- Um campeonato possui múltiplos esportes
- Jogos pertencem a campeonato + temporada + esporte
- Times participam de jogos e eventos
- Classificação é derivada dos jogos
- Chave é derivada da classificação e configuração

---

## Modelagem de Dados

### Estruturas principais

- Jogos:
  - times
  - placar / sets
  - status (agendado, ao vivo, finalizado)

- Classificação:
  - vitórias
  - derrotas
  - saldo
  - pontos

- Usuários:
  - perfil
  - permissões por módulo
  - histórico de acesso

---

## Regras de Negócio

### Classificação

- Atualização automática ao finalizar jogos
- Regras variam por modalidade
- Critérios de desempate configuráveis  [oai_citation:1‡Functional_and_non_functional_requirements.md](sediment://file_00000000be8c720eba0ff88e399100c4)

---

### Jogos

- Pode ser por pontos ou sets
- Pode incluir cartões
- Integra com standings e chave automaticamente

---

### Chave (Bracket)

- Gerada com base na fase de grupos
- Atualizada automaticamente com resultados
- Suporta mata-mata e terceiro lugar

---

## Princípios do Sistema

- Fonte única de verdade (dados derivados automaticamente)
- Regras centralizadas no domínio
- Separação entre domínio e interface
- Atualização em tempo real