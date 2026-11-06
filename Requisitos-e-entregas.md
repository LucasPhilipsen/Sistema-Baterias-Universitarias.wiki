# Requisitos e entregas

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Arquitetura](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Arquitetura) · [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local)

**Consulta de referência: 06/11/2026.** O quadro abaixo considera a implementação disponível na `main` e os estados consultados no Jira. Uma base técnica entregue não significa que a história funcional inteira esteja concluída.

## Funcionalidades

| História | Resultado esperado | Situação da implementação |
| --- | --- | --- |
| [SCRUM-10 — Acesso](https://pds20262-g14.atlassian.net/browse/SCRUM-10) | Entrar com perfil, manter sessão e respeitar permissões | Parcial: backend entregue; tela em desenvolvimento e validação integrada pendente |
| [SCRUM-11 — Integrantes](https://pds20262-g14.atlassian.net/browse/SCRUM-11) | Cadastrar, consultar e editar integrantes | Planejado; modelo compartilhado de usuário já existe |
| [SCRUM-12 — Ensaios](https://pds20262-g14.atlassian.net/browse/SCRUM-12) | Criar, editar, consultar e cancelar ensaios | Pendente |
| [SCRUM-13 — Instrumentos e estoque](https://pds20262-g14.atlassian.net/browse/SCRUM-13) | Cadastrar tipos e unidades e consultar disponibilidade | Pendente |
| [SCRUM-14 — Confirmações](https://pds20262-g14.atlassian.net/browse/SCRUM-14) | Confirmar/cancelar participação por instrumento, sem duplicidade | Planejado |
| [SCRUM-15 — Presença](https://pds20262-g14.atlassian.net/browse/SCRUM-15) | Registrar comparecimento separado da confirmação antecipada | Planejado |
| [SCRUM-16 — Empréstimos](https://pds20262-g14.atlassian.net/browse/SCRUM-16) | Registrar retirada, devolução e histórico | Planejado |
| [SCRUM-17 — Manutenção](https://pds20262-g14.atlassian.net/browse/SCRUM-17) | Registrar abertura e encerramento e atualizar disponibilidade | Planejado |
| [SCRUM-18 — Demanda e disponibilidade](https://pds20262-g14.atlassian.net/browse/SCRUM-18) | Comparar confirmações com unidades disponíveis por tipo | Planejado |

O painel previsto na SCRUM-18 calculará a falta por tipo como `max(0, demanda - disponíveis)`. Essa regra pertence ao escopo futuro; o painel ainda não está implementado.

## Entregas integradas à main

| Entrega | Evidência |
| --- | --- |
| Organização inicial do repositório e tecnologias | [PR #2](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/2) |
| Divisão da equipe e orientações da Sprint 2 | [PR #3](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/3) |
| Base Express, configuração e PostgreSQL — SCRUM-20 | [PR #4](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/4) |
| Usuários, perfis e dados fictícios — SCRUM-22 | [PR #5](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/5) |
| Base React, navegação e cliente HTTP — SCRUM-21 | [PR #6](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/6) |
| Autenticação e autorização da API — SCRUM-23 | [PR #7](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/7) |

A versão usada nesta documentação corresponde à `main` no commit `3aafadd`.

## Andamento da Sprint 2

| Cards | Responsável | Estado consultado no Jira |
| --- | --- | --- |
| SCRUM-20 — Base do backend | Lucas | Concluído |
| SCRUM-21 — Base do frontend | Pedro | Concluído |
| SCRUM-22 — Usuários e perfis | Giovani | Concluído |
| SCRUM-23 — Autenticação | Giovani | Concluído |
| SCRUM-24 — Tela de acesso | Pedro | Em andamento |
| SCRUM-25 — Testar acesso, sessão e permissões | Lucas | A fazer |
| SCRUM-26 a SCRUM-29 — Ensaios e validação | Vitor/Pedro, conforme cada card | A fazer |
| SCRUM-30 a SCRUM-32 — Modelo, backend e telas de estoque | Felipe/Pedro, conforme cada card | A fazer |
| SCRUM-33 — Validar estoque | Giovani | A fazer |
| SCRUM-34 — Contratos e integração entre módulos | Giovani | A fazer |
| SCRUM-35 — Wiki inicial | Giovani | Em andamento |

Os estados representam a consulta desta data, não uma atualização automática. O quadro do Jira continua sendo a referência operacional. A SCRUM-34 já pode avançar no alinhamento dos contratos; a verificação final depende das telas integradas.

## Testes e evidências

| Verificação | Resultado registrado | Limite da evidência |
| --- | --- | --- |
| `npm test` em `backend/` | 25 testes aprovados; um teste PostgreSQL ignorado na execução padrão | Contrato HTTP de autenticação usa repositórios em memória; saúde da API aceita `200` ou `503` |
| Integração PostgreSQL da autenticação, executada separadamente | Um teste aprovado em banco descartável com PostgreSQL 18 | Verifica a API e a persistência, sem tela de login |
| SQL de usuários da SCRUM-22 | Criação, dados fictícios e restrições conferidos em banco temporário | Verificação do modelo e dos scripts |
| `npm test` em `frontend/` | Quatro testes aprovados | Cliente HTTP com respostas controladas |
| `npm run build` em `frontend/` | Build concluído | Geração da interface; não comprova integração funcional |

Foram verificados credenciais corretas/incorretas, cookie de sessão, expiração, logout, troca de token, restrição de perfil e recusa de acesso a outro usuário. Na integração PostgreSQL, também foram conferidas persistência da sessão e alteração de perfil nas próximas requisições.

Essas verificações não concluem a SCRUM-25: a validação integrada pela interface depende da entrega da SCRUM-24. As operações administrativas dos próximos módulos precisarão aplicar e testar os middlewares de permissão.

## Próximas atualizações

- Registrar o resultado da integração da tela de acesso e os testes dos dois perfis.
- Acrescentar as implementações de ensaios e estoque, com evidências e resultados de validação.
- Atualizar a arquitetura quando novos módulos e tabelas forem integrados.
- Reunir as contribuições e conferir as instruções de execução com os responsáveis, incluindo Lucas na base do backend.

A [SCRUM-19](https://pds20262-g14.atlassian.net/browse/SCRUM-19) prevê consolidar testes, documentação e apresentação final. Esta documentação inicial será ampliada ao longo das Sprints.
