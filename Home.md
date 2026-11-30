# Sistema de Gestão de Baterias Universitárias

**Processo de Desenvolvimento de Software · Professora Fabíola · Grupo 14**

Esta Wiki reúne o relatório final do sistema e as evidências das quatro Sprints. A versão documentada foi consolidada em **30/11/2026**, com a regressão final integrada à `main` no commit [`63e9665`](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/commit/63e9665116df90e3130c02bb2c4c3f6c5239674d).

## Proposta

O sistema reúne integrantes, instrumentos, ensaios, confirmações, presenças, empréstimos e manutenções. O painel compara, por tipo de instrumento, as confirmações de um ensaio com o estoque disponível no momento da consulta.

A confirmação registra a intenção de participar com um tipo de instrumento. A diretoria registra quem compareceu pela lista de presença. Empréstimos e manutenções alteram a disponibilidade das unidades, e o painel conta apenas as unidades disponíveis.

## Documentação

A [Arquitetura](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Arquitetura) descreve os componentes, as classes e os fluxos. A página de [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local) reúne os passos de instalação e teste. A página de [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas) registra as funcionalidades e suas evidências.

## Versão atual

| Área | Entrega integrada |
| --- | --- |
| Acesso | Login, logout, restauração de sessão e permissões por perfil |
| Integrantes | Diretoria cadastra, consulta e edita integrantes |
| Agenda | Diretoria administra ensaios. Usuários consultam e gerenciam a própria confirmação por tipo de instrumento. |
| Estoque e empréstimos | Tipos, unidades e disponibilidade. Diretoria registra retiradas e devoluções. Integrantes consultam o próprio histórico. |
| Demanda | Diretoria compara confirmados, disponíveis e falta por tipo de instrumento |
| Presença | Diretoria consulta o histórico e marca comparecimento ou ausência por integrante e ensaio. |
| Manutenção | Diretoria abre e encerra manutenções por unidade. O estoque reflete a situação e o histórico é preservado. |

## Tecnologias

| Parte | Escolha do grupo |
| --- | --- |
| Linguagem | JavaScript com módulos ES |
| Frontend | React 19, Vite 8, React Router e CSS Modules |
| Backend | Node.js 24 LTS e Express 5 |
| Persistência | PostgreSQL 18 e pacote `pg` |
| Comunicação | HTTP com JSON |
| Testes | `node:test`, `node:assert/strict`, testes HTTP e integração com PostgreSQL |
| Organização | GitHub, Jira e Wiki |

As justificativas estão no [documento de tecnologias](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/tecnologias.md).

## Equipe

| Integrante | Responsabilidade no desenvolvimento |
| --- | --- |
| Pedro Batista Ribeiro | Frontend dos módulos, componentes e navegação |
| Giovani de Oliveira Lopes | Backend de autenticação, perfis e integrantes; acompanhamento da integração, permissões e organização da Wiki |
| Felipe Miranda Morais | Backend de instrumentos, estoque e cálculo de demanda/disponibilidade |
| Lucas Borges Philipsen | Backend de empréstimos e manutenção, infraestrutura compartilhada e apoio aos testes |
| Vitor Eduardo Gonçalves | Backend de ensaios, confirmações e presença |

Cada responsável acompanha a integração da sua área com Pedro e contribui com a documentação. A organização da Wiki não concentra toda a produção do relatório em uma pessoa.

## Desenvolvimento

A Sprint 1 organizou repositório, tecnologias, escopo e backlog. A Sprint 2 integrou acesso ao sistema, ensaios e estoque. A Sprint 3 integrou integrantes, confirmações, empréstimos e demanda. A Sprint 4 entregou presença, manutenção e a regressão do fluxo completo. As evidências das quatro Sprints estão em [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas).

- [Repositório](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias).
- [Quadro e backlog no Jira](https://pds20262-g14.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog).
- [Orientações de contribuição](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/CONTRIBUTING.md).

O [relatório da regressão final](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/63e9665116df90e3130c02bb2c4c3f6c5239674d/docs/scrum-62-validacao.md) reúne o fluxo pela API e a demonstração no navegador com PostgreSQL real.