# Modelagem de Dados

## Visão Geral

A modelagem do sistema LAJE é orientada ao domínio esportivo, com foco em:

- campeonatos
- jogos
- classificação
- usuários
- eventos

Os dados são altamente relacionais e derivados.

---

## Diagrama Entidade-Relacionamento

> Inserir diagrama ER completo

![Diagrama ER](./assets/er-diagram.png)

---

## Entidades Principais

### Campeonato

- id
- nome
- código
- status
- temporada atual
- uso de divisões

---

### Temporada

- ano
- campeonato_id

---

### Esporte

- nome
- tipo de pontuação (pontos / sets)
- regras de desempate
- suporte a cartões

---

### Time

- nome
- cidade
- divisão

---

### Jogo

- campeonato
- temporada
- esporte
- times
- data/hora
- local
- status

---

### Classificação (Standings)

Derivada de jogos:

- vitórias
- derrotas
- empates
- gols pró
- gols contra
- saldo
- pontos

---

### Chave (Bracket)

- grupos
- fases
- confrontos
- progressão automática

---

### Usuário

- nome
- identificador
- perfil
- permissões
- último acesso

---

### Evento

- nome
- tipo
- organizadores
- data
- local

---

## Relacionamentos

- Campeonato → Temporadas (1:N)
- Campeonato → Esportes (1:N)
- Jogo → Times (N:N)
- Jogo → Classificação (impacto indireto)
- Classificação → derivada de Jogos
- Chave → derivada de Classificação

---

## Regras de Integridade

- Jogos devem pertencer a campeonato + temporada
- Times devem existir antes de serem usados
- Classificação não é persistida manualmente (derivada)
- Chave depende da fase anterior

---

## Dados Derivados

### Classificação

- recalculada automaticamente ao finalizar jogos

---

### Chave

- recalculada conforme progressão dos jogos

---

## Versionamento

- alterações de schema via migrações
- controle de evolução do banco

---

## Observações

- Evitar duplicação de dados
- Centralizar regras no domínio
- Garantir consistência relacional