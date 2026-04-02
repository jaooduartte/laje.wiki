A **LAJE** é uma plataforma web para gestão administrativa e divulgação pública de campeonatos, jogos, classificações, chaveamentos e calendário da liga.

Esta Wiki é a **fonte principal de documentação do projeto**. O objetivo é permitir que qualquer pessoa entenda o sistema, sua arquitetura, suas regras principais e sua operação sem depender da leitura direta do código-fonte.

---

## Objetivo do sistema

O sistema foi desenvolvido para apoiar a operação da **Liga das Atléticas de Joinville**, centralizando em um único ambiente:

- gestão de campeonatos e temporadas
- organização de modalidades, naipes e divisões
- cadastro e acompanhamento de jogos
- controle ao vivo das partidas
- classificação automática e chaveamento
- agenda e calendário da liga
- painel administrativo com permissões e logs

---

## Público-alvo

O sistema atende principalmente os seguintes perfis:

- **Público geral e torcedores**  
  acompanham jogos, agenda, classificação, campeonatos e calendário da liga.

- **Operadores de mesa / operação de evento**  
  utilizam o sistema para apoio à condução dos jogos, acompanhamento de fila, representação e controle operacional.

- **Administradores e perfis operacionais**  
  gerenciam campeonatos, esportes, jogos, eventos, usuários, permissões, status do sistema e configurações gerais.

---

## Principais módulos

### Área pública
- **Home**
- **Ao Vivo**
- **Campeonatos**
- **Agenda**
- **Calendário da Liga**

### Painel administrativo
- **Jogos**
- **Controle ao Vivo**
- **Atléticas / Times**
- **Modalidades / Esportes**
- **Eventos da Liga**
- **Logs**
- **Usuários**
- **Minha Conta**
- **Status do Campeonato**
- **Configurações**

---

## Campeonatos atualmente suportados

Atualmente o sistema suporta os seguintes campeonatos/eventos:

- **CLV**
- **Society**
- **Interlaje**

---

## Tecnologias principais

A solução foi construída com a seguinte base tecnológica:

- **React 18**
- **TypeScript**
- **Vite**
- **Tailwind CSS**
- **shadcn/ui**
- **Supabase**
- **React Query**
- **Vercel**

---

## Estrutura da documentação

A Wiki está organizada por contexto, para facilitar navegação, manutenção e onboarding técnico.

### Núcleo do sistema
Documentação estrutural e conceitual do sistema:

- [Núcleo do sistema](https://github.com/jaooduartte/laje/wiki/N%C3%BAcleo-do-sistema)
- [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura)
- [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados)
- [Fluxos do Sistema](https://github.com/jaooduartte/laje/wiki/Fluxos-do-Sistema)

### Produto e funcionalidades
Documentação orientada ao que o sistema entrega e como se comporta:

- [Funcionalidades](https://github.com/jaooduartte/laje/wiki/Funcionalidades)
- [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema)
- [Histórias de Usuário](https://github.com/jaooduartte/laje/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)

### Regras oficiais
Documentação das regras institucionais e esportivas que impactam o sistema:

- [Regras oficiais](https://github.com/jaooduartte/laje/wiki/Regras-oficiais)

### Desenvolvimento e operação
Documentação voltada para setup, execução local, deploy e manutenção técnica:

- [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente)

---

## Como navegar nesta Wiki

A ordem recomendada de leitura é:

1. **Home**  
   para entender o objetivo geral do sistema.

2. **Núcleo do sistema**  
   para compreender a estrutura central da aplicação.

3. **Arquitetura / Modelagem / Fluxos**  
   para aprofundar a visão técnica.

4. **Funcionalidades / Requisitos / Histórias de Usuário**  
   para entender o comportamento esperado do produto.

5. **Regras oficiais**  
   para alinhar o sistema às regras da liga e dos campeonatos.

6. **Setup e Configuração do Ambiente**  
   para rodar, configurar e manter o projeto localmente.

---

## Princípios desta documentação

Esta Wiki foi organizada com os seguintes objetivos:

- servir como documentação principal e navegável do projeto
- consolidar conteúdos que antes estavam dispersos no `README` e em `docs/`
- reduzir contradições entre documentação e comportamento real do sistema
- registrar a visão de produto, arquitetura e operação em páginas independentes
- facilitar onboarding técnico e evolução do sistema

---

## Escopo atual da documentação

A Wiki cobre atualmente:

- visão geral do sistema
- arquitetura
- modelagem de dados
- fluxos principais
- módulos e funcionalidades
- requisitos e histórias de usuário
- regras oficiais
- setup e configuração do ambiente

Sempre que necessário, páginas da Wiki podem apontar para documentos mais detalhados do repositório.

---

## Observações importantes

- O idioma padrão da documentação é **português**
- Esta Wiki prioriza **clareza, organização e navegação**
- O `README` do repositório deve funcionar apenas como porta de entrada rápida
- A documentação detalhada do sistema deve permanecer centralizada nesta Wiki

---

## Próximos passos da documentação

Os próximos complementos esperados nesta Wiki são:

- diagrama **C4** completo
- documentação detalhada de deploy
- documentação de integrações e serviços externos
- detalhamento de regras operacionais por módulo
- consolidação das regras específicas de campeonatos e modalidades