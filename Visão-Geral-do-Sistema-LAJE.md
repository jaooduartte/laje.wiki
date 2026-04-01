# Visão Geral do Sistema LAJE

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

## Como navegar nesta Wiki

A documentação está organizada por assunto. Comece pelas páginas abaixo:

- [[Requisitos Funcionais e Não Funcionais]]
- [[User Stories e Critérios de Aceitação]]
- [[Arquitetura e Diagrama C4]]
- [[Deploy e Operação]]

---

## Princípios desta documentação

Esta Wiki foi organizada com os seguintes objetivos:

- servir como documentação principal e navegável do projeto
- consolidar conteúdos que antes estavam dispersos no `README` e em `docs/`
- reduzir contradições entre documentação e comportamento real do sistema
- registrar a visão de produto, arquitetura e operação em páginas independentes

---

## Escopo atual da documentação

A Wiki cobre:

- visão geral do sistema
- requisitos e histórias de usuário
- arquitetura e fluxos principais
- operação e deploy
- alinhamento com a estrutura real do projeto

Sempre que necessário, páginas da Wiki podem apontar para documentos mais detalhados do repositório.

---

## Observações importantes

- O idioma padrão da documentação é **português**
- Esta Wiki prioriza **clareza e navegação**, e não a cópia integral de documentos técnicos
- O `README` do repositório deve funcionar como porta de entrada rápida, enquanto esta Wiki concentra a documentação principal

---

## Próximos passos da documentação

Os próximos complementos esperados nesta Wiki são:

- diagrama **C4** do sistema
- documentação de **deploy**
- alinhamento final entre Wiki, `README` e `docs/`
- expansão das páginas de regras de negócio e fluxos operacionais