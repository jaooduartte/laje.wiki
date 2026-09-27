## Visão Geral
 
Para fins de Portfólio, o LAJE passa a ser documentado como uma aplicação web com frontend em React publicável na `Vercel`, backend dedicado em `Node.js + Express`, banco `PostgreSQL` no Amazon RDS e infraestrutura operacional própria para API, banco e observabilidade.
 
A arquitetura se organiza em quatro blocos principais:
 
- **Frontend web** — React 18 + TypeScript + Vite, responsável pela interface pública e pelo painel administrativo.
- **Backend dedicado (`laje-api`)** — API responsável por autenticação, autorização, regras de negócio e contratos do sistema.
- **Banco de dados** — PostgreSQL 17 relacional no Amazon RDS, com schema versionado por migrations e acesso exclusivo da API.
- **Infraestrutura operacional** — deploy e operação do frontend na `Vercel` e do backend/banco em provedor dedicado definido pela arquitetura final.
 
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
    VERCEL[Vercel\nHospedagem do frontend]
  end

  subgraph Backend
    API[API dedicada\nNode.js + Express]
  end

  subgraph Dados
    DB[(PostgreSQL)]
  end

  subgraph Infraestrutura
    CLOUD[Infraestrutura dedicada\nAPI, banco e observabilidade]
  end

  UP --> SPA
  ADM --> SPA
  VERCEL --> SPA
  SPA --> API
  API --> DB
  CLOUD --> API
  CLOUD --> DB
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

A arquitetura operacional aprovada considera:

- frontend publicável na `Vercel`;
- backend `laje-api` em provedor dedicado;
- Amazon RDS for PostgreSQL 17 como banco gerenciado transacional;
- operação desacoplada do `Supabase` como backend principal.

Além disso, a solução deve evoluir com:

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

Para a visualização de chaveamento, atualizações automáticas devem ser restritas ao campeonato e à temporada abertos pelo usuário. Alterações estruturais de outros campeonatos não podem disparar nova leitura da visão consolidada, que é uma resposta de grande volume.
 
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
- **Frontend independente do backend** — a hospedagem do frontend na `Vercel` não deve reintroduzir dependência estrutural do `Supabase` como backend principal.
- **Evolução controlada** — a arquitetura deve permitir futuras integrações, mecanismos de tempo real e crescimento técnico do produto.
