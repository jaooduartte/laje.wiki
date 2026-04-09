## Visão Geral
 
Para fins de Portfólio, o LAJE passa a ser documentado como uma aplicação web com frontend em React, backend dedicado em `Node.js + Express`, banco `PostgreSQL` e hospedagem em `AWS`.
 
A arquitetura se organiza em quatro blocos principais:
 
- **Frontend web** — React 18 + TypeScript + Vite, responsável pela interface pública e pelo painel administrativo.
- **Backend dedicado (`laje-api`)** — API responsável por autenticação, autorização, regras de negócio e contratos do sistema.
- **Banco de dados** — PostgreSQL relacional com schema versionado por migrations.
- **Infraestrutura** — hospedagem, deploy e operação em ambiente AWS.
 
O sistema atende dois contextos distintos:
 
- **Experiência pública** — torcedores e visitantes acompanham jogos ao vivo, classificação, chaveamento, agenda e calendário da liga pelas rotas públicas.
- **Operação administrativa** — administradores e operadores de mesa gerenciam partidas, campeonatos, times, usuários e configurações pelo painel `/admin`, com controle de acesso por perfil e aba.
 
---
 
## Diagrama Geral da Arquitetura
 
```mermaid
flowchart TD
  UP([Usuário público])
  ADM([Administrador / Operador])

  subgraph Frontend
    SPA[Frontend LAJE\nReact + TypeScript + Vite]
  end

  subgraph Backend
    API[API dedicada\nNode.js + Express]
  end

  subgraph Dados
    DB[(PostgreSQL)]
  end

  subgraph Infraestrutura
    AWS[AWS\nHospedagem e operação]
  end

  UP --> SPA
  ADM --> SPA
  SPA --> API
  API --> DB
  AWS --> SPA
  AWS --> API
  AWS --> DB
```
 
---
 
## Camadas do Sistema
 
### Frontend Web
 
Tecnologias previstas: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Radix UI e TanStack React Query.
 
O frontend continua sendo responsável por:
 
- rotas públicas e administrativas;
- renderização e estado de interface;
- consumo da API;
- navegação, feedback visual e experiência do usuário.
 
### Backend Dedicado
 
O backend previsto ficará em repositório próprio (`laje-api`) e concentrará:
 
- autenticação e autorização;
- regras de negócio;
- validações de domínio;
- APIs para frontend e integrações futuras;
- centralização dos contratos do sistema.
 
### Banco de Dados
 
A persistência principal passa a ser tratada como banco relacional `PostgreSQL`, mantendo integridade de dados, rastreabilidade e suporte às regras do domínio.
 
### Infraestrutura e Operação
 
A hospedagem planejada passa a ser em `AWS`, com evolução posterior de:
 
- deploy contínuo;
- observabilidade;
- análise estática;
- testes automatizados;
- documentação de operação.
 
---
 
## Comunicação entre os Componentes
 
### Fluxo padrão
 
1. O usuário interage com o frontend.
2. O frontend consome a API dedicada.
3. O backend aplica autenticação, autorização e regras de negócio.
4. O backend lê ou grava no PostgreSQL.
5. A resposta retorna ao frontend, que atualiza estado e interface.
 
### Atualização em tempo real
 
A atualização em tempo real permanece como capacidade importante do produto, mas a tecnologia definitiva ainda está em definição. A arquitetura futura deve preservar compatibilidade com esse tipo de comunicação.
 
---
 
## Segurança e Qualidade
 
- **Autenticação e autorização** — centralizadas no backend dedicado.
- **Regras de negócio** — concentradas fora do frontend, evitando dependência de lógica implícita na interface.
- **Controle de acesso** — aplicado tanto no backend quanto na persistência, conforme a modelagem final da solução.
- **Auditoria** — ações administrativas relevantes devem continuar registradas.
- **Qualidade técnica** — a solução deve evoluir com CI/CD, testes, análise estática e observabilidade.
 
---
 
## Princípios Arquiteturais
 
- **Separação clara de responsabilidades** — frontend, backend, banco e infraestrutura com papéis definidos.
- **Fonte única de verdade** — o estado persistido deve orientar classificação, chaveamento e exibição pública.
- **Regras no backend** — a lógica crítica do domínio não deve ficar espalhada no frontend.
- **Evolução controlada** — a arquitetura deve permitir futuras integrações, mecanismos de tempo real e crescimento técnico do produto.
