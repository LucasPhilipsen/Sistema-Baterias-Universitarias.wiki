# Sistema de Gestão de Baterias Universitárias

**Processo de Desenvolvimento de Software · Professora Fabíola · Grupo 14**

Esta Wiki acompanha o desenvolvimento do nosso sistema. O registro inicial corresponde à versão disponível na `main` em **06/11/2026**, após a entrega do backend de autenticação. A tela de acesso está em desenvolvimento; ensaios e estoque ainda serão implementados.

## Proposta

Vamos reunir a gestão de integrantes, instrumentos, ensaios, confirmações, presença, empréstimos e manutenções em uma aplicação web. A funcionalidade central será comparar, por tipo de instrumento, a demanda prevista para um ensaio com o estoque atualmente disponível.

Uma confirmação representa intenção de participação e demanda por um tipo de instrumento. Ela não reserva uma unidade física. Instrumentos emprestados ou em manutenção não entram na contagem disponível. Esses módulos fazem parte do escopo planejado e ainda não foram entregues nesta versão.

## Documentação

- [Arquitetura](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Arquitetura): componentes, classes e fluxo de autenticação implementado.
- [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local): instalação, banco, API, interface inicial e testes.
- [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas): estado das funcionalidades, evidências e próximos trabalhos.

## Versão atual

| Área | Situação em 06/11/2026 |
| --- | --- |
| Backend e banco | Base Express e pool PostgreSQL implementados; endpoint de saúde consulta o banco |
| Usuários e perfis | Modelo, scripts e contas fictícias de Diretoria e Integrante implementados |
| Autenticação da API | Login, consulta de sessão, logout e middlewares de permissão implementados e testados |
| Frontend | Base React, navegação, componentes e cliente HTTP implementados |
| Tela de acesso integrada | Em desenvolvimento na SCRUM-24 |
| Ensaios, estoque e demais funcionalidades | Pendentes de implementação e integração |

O fluxo completo de acesso pela interface será validado após a entrega da SCRUM-24. Os resultados atuais dos testes do backend não substituem essa verificação.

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

A Sprint 1 organizou repositório, tecnologias, escopo e backlog. Na **Sprint 2, de 04 a 11/11/2026**, selecionamos acesso ao sistema, ensaios e estoque. As histórias só serão concluídas depois da integração entre interface, API e banco e da conferência dos critérios de aceite.

- [Repositório](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias).
- [Quadro e backlog no Jira](https://pds20262-g14.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog).
- [Orientações de contribuição](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/CONTRIBUTING.md).

A Wiki será atualizada conforme as entregas forem integradas. Os estados operacionais das tarefas continuam sendo acompanhados no Jira.