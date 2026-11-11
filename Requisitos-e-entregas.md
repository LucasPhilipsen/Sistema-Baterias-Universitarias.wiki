# Requisitos e entregas

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Arquitetura](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Arquitetura) · [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local)

**Referência: 11/11/2026, `main` em `48ebf6c`.** A conferência da Sprint 2 usou React/Vite, a API Express e PostgreSQL 18 reais em instância local descartável. Os estados operacionais continuam no Jira.

## Funcionalidades

| História | Resultado | Situação da implementação |
| --- | --- | --- |
| [SCRUM-10 — Acesso](https://pds20262-g14.atlassian.net/browse/SCRUM-10) | Entrar por perfil, manter e encerrar sessão e respeitar permissões | Implementado e validado na interface, API e banco |
| [SCRUM-11 — Integrantes](https://pds20262-g14.atlassian.net/browse/SCRUM-11) | Cadastrar, consultar e editar integrantes | Planejado; modelo compartilhado de usuário disponível |
| [SCRUM-12 — Ensaios](https://pds20262-g14.atlassian.net/browse/SCRUM-12) | Criar, editar, consultar e cancelar ensaios | Implementado e validado; integrantes consultam e diretoria administra |
| [SCRUM-13 — Instrumentos e estoque](https://pds20262-g14.atlassian.net/browse/SCRUM-13) | Tipos, unidades, filtros e disponibilidade | Implementado e validado; situações somente para consulta nesta entrega |
| [SCRUM-14 — Confirmações](https://pds20262-g14.atlassian.net/browse/SCRUM-14) | Confirmar participação por instrumento sem duplicidade | Planejado |
| [SCRUM-15 — Presença](https://pds20262-g14.atlassian.net/browse/SCRUM-15) | Registrar comparecimento separado da confirmação | Planejado |
| [SCRUM-16 — Empréstimos](https://pds20262-g14.atlassian.net/browse/SCRUM-16) | Retirada, devolução e histórico | Planejado |
| [SCRUM-17 — Manutenção](https://pds20262-g14.atlassian.net/browse/SCRUM-17) | Abertura, encerramento e atualização da disponibilidade | Planejado |
| [SCRUM-18 — Demanda e disponibilidade](https://pds20262-g14.atlassian.net/browse/SCRUM-18) | Comparar confirmações com unidades disponíveis | Planejado |

O painel futuro calcula a falta por tipo como `max(0, demanda - disponíveis)`. Confirmação não reserva uma unidade física. Empréstimos e manutenções foram representados por situações fictícias no banco de testes, sem antecipar suas operações de Sprints futuras.

## Entregas integradas

| Entrega | Evidência |
| --- | --- |
| Organização inicial, tecnologias e equipe | [PR #2](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/2) e [PR #3](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/3) |
| Base Express e PostgreSQL — SCRUM-20 | [PR #4](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/4) |
| Usuários e perfis — SCRUM-22 | [PR #5](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/5) |
| Base React — SCRUM-21 | [PR #6](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/6) |
| Autenticação e autorização — SCRUM-23 | [PR #7](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/7) |
| Acesso e sessão na interface — SCRUM-24 | [PR #9](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/9) |
| API de estoque — SCRUM-31 | [PR #10](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/10) |
| API de ensaios — SCRUM-27 | [PR #12](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/12) |
| Agenda — SCRUM-28 | [PR #13](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/13) |
| Interface de estoque — SCRUM-32 | [PR #14](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/14) |
| Validação de ensaios, estoque e integração — SCRUM-29, 33 e 34 | [Commit 48ebf6c](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/commit/48ebf6c) e [roteiro com resultados](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/integracao-sprint-2.md) |

## Validação da Sprint 2

Ambiente: Node.js 24.19.0, Chrome e PostgreSQL 18.3. Foram aplicados os scripts `001` a `004` e as contas fictícias somente no banco descartável. A preparação da instância e da publicação de destino é independente desta conferência local.

| Verificação | Resultado e limite |
| --- | --- |
| Backend, `npm test` | 56 aprovados; 3 integrações opcionais ignoradas na suíte padrão |
| Frontend, `npm test` | 33 aprovados |
| Frontend, `npm run build` | Aprovado |
| Navegador com opt-in PostgreSQL, desktop e celular | 115 aprovados; 1 caso exclusivo de menu móvel ignorado no desktop |
| Ensaios com API e PostgreSQL reais | 4 cenários: cadastro, edição, cancelamento, recarga, SQL e permissões |
| Estoque com API e PostgreSQL reais | 8 cenários: tipos, unidades, duplicidades, situações, filtros, recarga, SQL e permissões |
| Integração complementar | 16 cenários: sessão, perfil, navegação, logout, unicidade global, vínculo com tipo e contagens |

### SCRUM-29 — ensaios

Diretoria cadastra, edita e cancela pela interface; nova consulta e SQL confirmam persistência. Cancelamento repetido é aceito e edição de cancelado é recusada. Integrantes consultam, filtram e recebem `403` nas tentativas diretas de alteração, sem mudar o registro. Datas são apresentadas em São Paulo e conferidas também com navegador em outro fuso.

### SCRUM-33 — estoque

Identificação é única entre todos os tipos. Vínculo com tipo inexistente é recusado, sem criar unidade. Somente `DISPONIVEL` entra na disponibilidade; contagens das três situações coincidem com o SQL e tipos sem unidades aparecem zerados. Integrantes consultam e não alteram. Unidades emprestadas ou em manutenção mantêm a situação e não podem trocar de tipo pelo cadastro.

### SCRUM-34 — integração

Os dois perfis navegam entre ensaios e estoque, restauram sessão após recarga e encerram a sessão persistida. Durante o envio de edição em cada módulo, a expiração, a revogação ou a perda de perfil são provocadas no PostgreSQL. A requisição segue para a API real, que responde `401` ou `403`; a interface exige login ou retira os controles administrativos, não anuncia sucesso e o registro permanece intacto.

O teste retém somente o envio até a alteração no banco, sem fabricar a resposta HTTP. O perfil fictício é restaurado depois de cada cenário. Cada conferência SQL tem seu pool separado.

Os 18 cenários de falhas da agenda e os 24 de falhas do estoque continuam explicitamente simulados. Não comprovam falhas reais provocadas no banco. Os registros e limites de cada entrega permanecem nos documentos das SCRUM-28 e SCRUM-32.

Os cenários automatizados ficam em `frontend/e2e/`; capturas e rastros locais ficam em `frontend/test-results/`, fora do Git. Os comandos para repetir estão na [execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local) e no [README do frontend](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/frontend/README.md).

## Próximas Sprints

Gestão de integrantes, confirmações, presença, empréstimos, manutenção e comparação de demanda continuam nas histórias correspondentes. A SCRUM-19 reúne a validação e a preparação da entrega final; a Sprint 2 não substitui essa etapa.
