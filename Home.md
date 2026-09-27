# LAJE — Liga das Atléticas de Joinville
 
O **LAJE** é uma plataforma web para gestão administrativa e divulgação pública de campeonatos, jogos, classificações, chaveamentos e calendário da liga.
 
Esta Wiki é a **fonte principal de documentação do projeto**. Qualquer pessoa deve conseguir entender o sistema, sua arquitetura e sua operação sem precisar ler o código-fonte.

Para fins de Portfólio, as páginas de arquitetura, setup e requisitos consideram o **direcionamento técnico aprovado do software**, com frontend em React publicável na `Vercel`, backend dedicado em `Node.js + Express`, banco `PostgreSQL` e infraestrutura operacional própria para API, banco, observabilidade e deploy.
 
---
 
## Objetivo do sistema
 
O sistema centraliza em um único ambiente:

- gestão de campeonatos, suas edições e modalidades
- cadastro e acompanhamento de jogos
- controle ao vivo das partidas
- classificação automática e chaveamento
- agenda e calendário institucional da liga
- painel administrativo com permissões, logs e configurações
 
---
 
## Para quem é esta documentação
 
| Perfil | Por onde começar |
|--------|-----------------|
| Quer entender o que o sistema faz | [Funcionalidades do Sistema](https://github.com/jaooduartte/laje/wiki/Funcionalidades-do-Sistema) · [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema) |
| Quer entender a arquitetura técnica | [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura) · [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados) |
| Quer rodar ou configurar o projeto | [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente) |
| Quer manter ou evoluir o sistema | [Fluxos do Sistema](https://github.com/jaooduartte/laje/wiki/Fluxos-do-Sistema) · [Núcleo do Sistema](https://github.com/jaooduartte/laje/wiki/N%C3%BAcleo-do-Sistema) · [Regras Oficiais](https://github.com/jaooduartte/laje/wiki/Regras-Oficiais) |
 
---
 
## Acesso rápido
 
| Página | Descrição |
|--------|-----------|
| [Núcleo do Sistema](https://github.com/jaooduartte/laje/wiki/N%C3%BAcleo-do-Sistema) | Estrutura central da aplicação |
| [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura) | Stack, camadas e diagrama geral |
| [Migração do Supabase para AWS](https://github.com/jaooduartte/laje/wiki/Migra%C3%A7%C3%A3o-do-Supabase-para-AWS) | Inventário técnico e direcionamento da migração para AWS |
| [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados) | Entidades, relacionamentos e dados derivados |
| [Fluxos do Sistema](https://github.com/jaooduartte/laje/wiki/Fluxos-do-Sistema) | Fluxogramas dos principais fluxos operacionais |
| [Funcionalidades do Sistema](https://github.com/jaooduartte/laje/wiki/Funcionalidades-do-Sistema) | O que cada módulo e página fazem |
| [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema) | Requisitos funcionais e não funcionais |
| [Histórias de Usuário](https://github.com/jaooduartte/laje/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio) | Histórias e critérios de aceite por épico |
| [Regras Oficiais](https://github.com/jaooduartte/laje/wiki/Regras-Oficiais) | Regras institucionais e esportivas que impactam o sistema |
| [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente) | Como rodar e configurar o projeto localmente |

---

## Mapeamento para o Portfólio

As páginas abaixo atendem os artefatos documentais mínimos cobrados para a linha de Web App:

| Artefato | Página principal |
|--------|-----------|
| Requisitos funcionais e não funcionais | [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema) |
| Histórias de usuário e critérios de aceite | [Histórias de Usuário](https://github.com/jaooduartte/laje/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio) |
| Arquitetura e visão C4 ou equivalente | [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura) · [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados) |
| Setup, configuração e instruções de publicação | [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente) |

---
 
## Estrutura da documentação
 
### Núcleo do sistema
Documentação estrutural, arquitetural e conceitual do sistema.
 
- [Núcleo do Sistema](https://github.com/jaooduartte/laje/wiki/N%C3%BAcleo-do-Sistema)
- [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura)
- [Migração do Supabase para AWS](https://github.com/jaooduartte/laje/wiki/Migra%C3%A7%C3%A3o-do-Supabase-para-AWS)
- [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados)
- [Fluxos do Sistema](https://github.com/jaooduartte/laje/wiki/Fluxos-do-Sistema)
 
### Produto e funcionalidades
Documentação orientada ao comportamento funcional do sistema.
 
- [Funcionalidades do Sistema](https://github.com/jaooduartte/laje/wiki/Funcionalidades-do-Sistema)
- [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema)
- [Histórias de Usuário](https://github.com/jaooduartte/laje/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)
 
### Regras oficiais
Regras institucionais e esportivas que fundamentam o sistema.
 
- [Regras Oficiais](https://github.com/jaooduartte/laje/wiki/Regras-Oficiais)
 
### Desenvolvimento e operação
Setup, execução local e manutenção técnica.
 
- [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente)
 
---
 
## Leitura recomendada
 
**Onboarding técnico**
> [Núcleo do Sistema](https://github.com/jaooduartte/laje/wiki/N%C3%BAcleo-do-Sistema) → [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura) → [Modelagem de Dados](https://github.com/jaooduartte/laje/wiki/Modelagem-de-Dados) → [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente)
 
**Entendimento funcional**
> [Funcionalidades do Sistema](https://github.com/jaooduartte/laje/wiki/Funcionalidades-do-Sistema) → [Requisitos do Sistema](https://github.com/jaooduartte/laje/wiki/Requisitos-do-Sistema) → [Histórias de Usuário](https://github.com/jaooduartte/laje/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)
 
**Operação e manutenção**
> [Fluxos do Sistema](https://github.com/jaooduartte/laje/wiki/Fluxos-do-Sistema) → [Regras Oficiais](https://github.com/jaooduartte/laje/wiki/Regras-Oficiais) → [Setup e Configuração do Ambiente](https://github.com/jaooduartte/laje/wiki/Setup-e-Configura%C3%A7%C3%A3o-do-Ambiente) → [Arquitetura](https://github.com/jaooduartte/laje/wiki/Arquitetura)
 
---
 
## Princípios desta documentação
 
- **Centralização** — a Wiki é a fonte principal; o `README` do repositório serve apenas como entrada rápida.
- **Aderência ao produto** — o conteúdo preserva a base funcional do sistema e, nas páginas estruturais, registra o direcionamento técnico aprovado para a entrega do Portfólio.
- **Navegação** — cada página é autônoma e possui links cruzados para facilitar a leitura por qualquer ponto de entrada.
- **Clareza** — preferência por listas objetivas, títulos descritivos e sem repetição desnecessária entre páginas.
