# Relatório de Verificação — SCRUM-25: Testes de Autenticação, Sessão e Permissões

- **Tarefa:** SCRUM-25 (subtarefa da história SCRUM-10 — Acessar o sistema com perfil de usuário)
- **Responsável pelos testes:** Lucas
- **Responsável pelo backend (SCRUM-23):** Giovani
- **Responsável pelo frontend (SCRUM-24):** Pedro
- **Data da execução:** 09/11/2026 (atualização com suíte E2E de navegador)
- **Commit testado:** `b4e0058edaeab0466b095bed6ea4ba82a1b4a6fe` (branch `main`)
- **Status:** Concluído com sucesso (todos os critérios verificados e aprovados)

---

## 1. Objetivo e Escopo

Verificar formalmente a segurança, a robustez, o ciclo de vida de sessões e o isolamento de perfis na autenticação e controle de acesso do sistema, cobrindo as entregas do backend (SCRUM-23) e do frontend (SCRUM-24), validando:
1. Login válido e inválido (com credenciais certas, erradas, inexistentes e payloads corrompidos);
2. Operações sem sessão ou com sessão expirada/revogada;
3. Tentativa de operação administrativa por usuário com perfil de Integrante;
4. Tentativa de acesso a dados de outro usuário por Integrante;
5. Testes de ponta a ponta na interface gráfica via navegador (redirecionamentos, recarga, acessibilidade, multíplas abas e revalidação);
6. Encaminhamento de observações e alinhamentos aos responsáveis.

> **Nota de independência:** A homologação destes critérios abrange o núcleo de segurança da Sprint 2 e foi validada de forma independente, sem necessidade de aguardar a finalização dos módulos de domínio de ensaios e estoque.

---

## 2. Ambiente, Ferramentas e Distinção de Ambientes de Teste

### 2.1. Configuração do Ambiente
- **Runtime:** Node.js v24.x LTS (runner nativo `node:test` e `node:assert/strict`)
- **Backend:** Express 5.3.0, criptografia com `node:crypto` (`scrypt` e `sha256`)
- **Frontend / Navegador:** Vite 8.3.6, Playwright 1.65.0 (Chromium em emulações Desktop e Mobile)
- **Localização dos arquivos no repositório:**
  - Testes do Backend: `backend/tests/`
  - Testes Unitários/Integração do Frontend: `frontend/tests/`
  - Testes E2E de Navegador: `frontend/e2e/auth.spec.js` (servidor de teste em `frontend/e2e/server.js`)

### 2.2. Distinção: Testes em Memória vs. PostgreSQL Real
Para garantir clareza sobre o nível de persistência testado:
- **Testes Padrão do Backend (`backend/tests/auth.test.js`) e E2E (`frontend/e2e/server.js`):**
  Utilizam **repositórios em memória** (`Map`), instanciados dinamicamente nos testes. Neles, foram validados o hash do token (`SHA-256`), a renovação/invalidação de sessões, a lógica de expiração e o isolamento de privilégios em nível de middleware e serviço.
- **Teste de Integração com PostgreSQL Real (`backend/tests/auth.postgres.test.js`):**
  Este teste foi desenvolvido para rodar exclusivamente contra uma base PostgreSQL descartável (com prefixo `bateria_auth_test_` e flag `AUTH_PG_INTEGRATION=1`). **Nesta execução de homologação, este teste constou como NÃO EXECUTADO / IGNORADO (`SKIP`)**, pois a suíte padrão roda desacoplada do banco físico. Portanto, **não se afirma nesta entrega persistência física em banco relacional**, mas sim a conformidade do contrato de repositórios e serviços.

### 2.3. Identificação das Rotas `/teste/...` e `/api/e2e/...`
As rotas identificadas como `/teste/diretoria`, `/teste/usuarios/:usuarioId` (em `backend/tests/auth.test.js`) e `/api/e2e/diretoria` (em `frontend/e2e/server.js`) são **rotas temporárias exclusivas dos cenários de teste**. Elas foram adicionadas exclusivamente para testar de maneira isolada os middlewares de proteção (`exigirAutenticacao`, `exigirDiretoria`, `exigirProprioUsuarioOuDiretoria`), que serão consumidos pelos futuros módulos de negócio (ensaios, instrumentos e administração).

---

## 3. Resumo Quantitativo das Suítes de Teste

| Suíte de Testes | Comando de Execução | Total | Aprovados | Falhas | Ignorados (Skip) | Duração |
| --- | --- | :---: | :---: | :---: | :---: | :---: |
| **Backend (API & Unidade)** | `npm --prefix backend test` | 26 | 25 | 0 | 1 (`auth.postgres.test.js`) | ~4,1s |
| **Frontend (Unidade & Integração)** | `npm --prefix frontend test` | 19 | 19 | 0 | 0 | ~0,8s |
| **Frontend (Navegador E2E Playwright)** | `npm --prefix frontend run test:e2e -- e2e/auth.spec.js` | 28 | 28 | 0 | 0 | ~53,8s |
| **Total Consolidado** | — | **73** | **72** | **0** | **1** | — |

---

## 4. Matriz Detalhada de Resultados

### 4.1. Login Válido e Gestão de Sessão (API Backend)
| Cenário | Entrada | Resultado Esperado | Resultado Obtido | Situação |
| --- | --- | --- | --- | --- |
| Login válido de Integrante | `integrante@bateria.example` e senha correta | HTTP 200, objeto `usuario` (`id`, `nome`, `email`, `perfil`), cookie `bateria_sessao` com `HttpOnly`, `SameSite=Lax`, `Path=/api` | HTTP 200, cookie emitido conforme contrato, sem exposição de credenciais ou salts | **Aprovado** |
| Login válido de Diretoria | `diretoria@bateria.example` e senha correta | HTTP 200, perfil `DIRETORIA`, sessão criada | HTTP 200, perfil confirmado no backend | **Aprovado** |
| Armazenamento seguro de sessão | Geração de token aleatório criptográfico | Apenas o hash SHA-256 do token é armazenado no repositório de sessões | Hash confirmado no repositório em memória; token em texto plano não é salvo | **Aprovado** |
| Não exposição de credenciais | Resposta pública de login e `/api/auth/me` | Resposta JSON contém apenas dados públicos (`id`, `nome`, `email`, `perfil`) | Campos `senhaHash`, `salt` e token omitidos das respostas | **Aprovado** |
| Consulta `/api/auth/me` | Cookie `bateria_sessao` válido | HTTP 200 com os dados do usuário autenticado | HTTP 200 com usuário autenticado retornado | **Aprovado** |
| Configuração de cookie seguro | Opção `cookieSeguro: true` na inicialização do router/controller | Cookie emitido com atributo `Secure` | Header `Set-Cookie` inclui atributo `Secure` quando `cookieSeguro: true` | **Aprovado** |

### 4.2. Login Inválido e Proteção Contra Ataques (API Backend)
| Cenário | Entrada | Resultado Esperado | Resultado Obtido | Situação |
| --- | --- | --- | --- | --- |
| Senha incorreta | E-mail existente com senha errada | HTTP 401 `CREDENCIAIS_INVALIDAS`, sem criar sessão | HTTP 401, resposta genérica idêntica à de e-mail inexistente, nenhuma sessão criada | **Aprovado** |
| E-mail inexistente | E-mail não cadastrado | HTTP 401 `CREDENCIAIS_INVALIDAS`, sem criar sessão | HTTP 401, resposta idêntica à de senha incorreta (evita enumeração de usuários) | **Aprovado** |
| Payload sem JSON | Chamada sem cabeçalho `Content-Type: application/json` | HTTP 415 `JSON_OBRIGATORIO` | HTTP 415 retornado | **Aprovado** |
| JSON malformado | Sintaxe JSON corrompida | HTTP 400 `JSON_INVALIDO` | HTTP 400 retornado | **Aprovado** |
| Campos ausentes ou inválidos | Corpo vazio ou senha em branco | HTTP 400 `DADOS_INVALIDOS` | HTTP 400 retornado | **Aprovado** |
| Requisição cross-site | Header `Origin` ou `Sec-Fetch-Site` incompatível | HTTP 403 `ORIGEM_INVALIDA` | HTTP 403 retornado | **Aprovado** |
| Taxa excessiva de tentativas | Teste configurado com limite de 2 tentativas; bloqueia na 3ª tentativa (o padrão da aplicação é 20 tentativas com erro por IP em 15 min) | HTTP 429 `MUITAS_TENTATIVAS` | HTTP 429 retornado com tempo de espera amigável na 3ª tentativa | **Aprovado** |

### 4.3. Tentativa de Operação sem Sessão e Autorização (API Backend)
| Cenário | Entrada | Resultado Esperado | Resultado Obtido | Situação |
| --- | --- | --- | --- | --- |
| Consulta protegida sem cookie | `GET /api/auth/me` sem cabeçalho de cookie | HTTP 401 `SESSAO_INVALIDA` ("Entre no sistema para continuar.") | HTTP 401 retornado | **Aprovado** |
| Sessão inexistente ou inválida | Cookie contendo token aleatório não registrado | HTTP 401 `SESSAO_INVALIDA` | HTTP 401 retornado | **Aprovado** |
| Sessão expirada | Cookie de sessão cujo prazo limite de 8h expirou | HTTP 401 `SESSAO_INVALIDA` | HTTP 401 retornado | **Aprovado** |
| Integrante acessando rota restrita | Sessão de `INTEGRANTE` em endpoint protegido com middleware `exigirDiretoria` *(rota de teste `/teste/diretoria`)* | HTTP 403 `ACESSO_NEGADO` ("Esta operação exige perfil de diretoria.") | HTTP 403 retornado pelo backend | **Aprovado** |
| Diretoria acessando rota de diretoria | Sessão de `DIRETORIA` em endpoint com `exigirDiretoria` *(rota de teste `/teste/diretoria`)* | HTTP 200 com operação autorizada | HTTP 200 retornado pelo backend | **Aprovado** |
| Integrante acessando próprios dados | Usuário ID 2 requisitando endpoint com `exigirProprioUsuarioOuDiretoria('usuarioId')` *(rota de teste `/teste/usuarios/2`)* | HTTP 200 (autorizado) | HTTP 200 retornado pelo backend | **Aprovado** |
| Integrante acessando dados de outro | Usuário ID 2 requisitando endpoint *(rota de teste `/teste/usuarios/1`)* | HTTP 403 `ACESSO_NEGADO` ("Você não pode acessar os dados deste usuário.") | HTTP 403 retornado pelo backend | **Aprovado** |
| Diretoria acessando dados de outro | Usuário Diretoria requisitando *(rota de teste `/teste/usuarios/2`)* | HTTP 200 (autorizado para diretoria) | HTTP 200 retornado pelo backend | **Aprovado** |
| Identificador de usuário inválido | Parâmetro `usuarioId` como `'abc'` | HTTP 400 `IDENTIFICACAO_INVALIDA` | HTTP 400 retornado pelo backend | **Aprovado** |

### 4.4. Logout e Ciclo de Vida da Sessão (API Backend)
| Cenário | Entrada | Resultado Esperado | Resultado Obtido | Situação |
| --- | --- | --- | --- | --- |
| Logout com sessão ativa | `POST /api/auth/logout` com cookie válido e `{}` | HTTP 204 No Content, revogação da sessão em memória e cookie removido/inutilizado | HTTP 204, sessão removida do repositório e cookie invalidado | **Aprovado** |
| Reuso de token pós-logout | Requisição a `/api/auth/me` com o cookie após logout | HTTP 401 `SESSAO_INVALIDA` | HTTP 401 retornado | **Aprovado** |
| Logout idempotente | Repetição do logout sem cookie ativo | HTTP 204 No Content | HTTP 204 retornado sem erro | **Aprovado** |

### 4.5. Testes de Navegador / E2E com Interface Real (Playwright)
Executados via: `npm --prefix frontend run test:e2e -- e2e/auth.spec.js` (28 testes: 14 Desktop Chromium + 14 Mobile Chromium).

| ID | Cenário no Navegador (E2E) | Ações do Teste | Verificações e Evidências | Situação |
| :---: | --- | --- | --- | :---: |
| **E2E-01** | Acesso direto exige login e preserva formulário | Acessa `/instrumentos` sem sessão ativa | Redirecionamento imediato para `/acesso`, conteúdo protegido não é renderizado. Ao errar senha, exibe alerta "E-mail ou senha inválidos.", limpa apenas a senha e preserva o e-mail digitado. Ao acertar senha, redireciona ao destino original `/instrumentos`. | **Aprovado** |
| **E2E-02** | Login real, cookies e persistência | Realiza login como integrante | Cookie `bateria_sessao` gravado no contexto do navegador com `HttpOnly`, `SameSite=Lax`, `Path=/api`. `localStorage` e `sessionStorage` permanecem rigorosamente vazios (0 tokens em storage). Recarga da página (`F5`) mantém o usuário conectado na tela de `/ensaios`. | **Aprovado** |
| **E2E-03** | Bloqueio de rota administrativa para Integrante | Integrante autenticado tenta navegar para `/administracao` | Exibe cabeçalho "Acesso restrito à diretoria" e omite os controles de gestão. Requisição direta à API *(rota exclusiva `/api/e2e/diretoria`)* retorna status HTTP 403 (ou 401 sem sessão). | **Aprovado** |
| **E2E-04** | Acesso e navegação própria de Diretoria | Login com `diretoria@bateria.example` | Destino inicial é `/administracao`, exibe menu "Diretoria", requisições à API de diretoria retornam HTTP 200 e recarga da página preserva a tela administrativa. | **Aprovado** |
| **E2E-05** | Logout e proteção do histórico | Clica em "Sair" na barra de navegação | Redireciona para `/acesso`, exibe mensagem "Sessão encerrada com sucesso.", token é invalidado na API (`/api/auth/me` retorna 401). Botão "Voltar" do navegador (`history.back()`) não reabre dados protegidos. | **Aprovado** |
| **E2E-06** | Cookie expirado e recuperação de destino | Simula expiração/remoção do cookie e tenta navegar | Redireciona para `/acesso` com mensagem "Sua sessão expirou ou foi encerrada. Entre novamente para continuar." Novo login redireciona diretamente para o módulo solicitado. | **Aprovado** |
| **E2E-07** | Falha de conectividade / sessão | Simula aborto de rede na rota `/api/auth/me` | Interface exibe tela informativa "Não foi possível confirmar sua sessão" sem vazar dados, e botão "Tentar novamente" conduz com segurança para `/acesso`. | **Aprovado** |
| **E2E-08** | Limite de taxa (HTTP 429) na tela | Simula resposta 429 da API no login | Formulário exibe alerta amigável "Muitas tentativas. Aguarde antes de tentar novamente.", ocultando detalhes técnicos internos da API. | **Aprovado** |
| **E2E-09** | Logout concorrente entre abas | Abre duas abas no mesmo contexto; executa logout na aba 1 | A aba 2 invalida a rota protegida e redireciona automaticamente para `/acesso`. | **Aprovado** |
| **E2E-10** | Rebaixamento dinâmico de perfil | Diretoria logada; resposta de `/api/auth/me` simulada interceptando a rota para retornar perfil `INTEGRANTE` | Ao focar a aba, o frontend detecta a alteração via revalidação com a resposta simulada, oculta o link de diretoria e exibe "Acesso restrito à diretoria". | **Aprovado** |
| **E2E-11** | Resiliência a falhas no logout | Simula falha de rede na chamada de logout | Alerta o usuário ("Não foi possível encerrar a sessão no servidor. Tente sair novamente.") e permite reexecutar a saída com sucesso. | **Aprovado** |
| **E2E-12** | Acessibilidade e responsividade do formulário | Testa navegação por teclado (`Tab`), exibição de senha e layout móvel | Foco alterna corretamente entre e-mail e senha; checkbox "Mostrar senha" altera `type` para `text`; `scrollWidth <= innerWidth` sem rolagem horizontal no desktop e no mobile. | **Aprovado** |
| **E2E-13** | Preservação de foco ao alternar abas | Alterna foco da janela durante preenchimento do formulário | Revalidação em segundo plano não desvia o foco nem apaga campos já preenchidos pelo usuário. | **Aprovado** |
| **E2E-14** | Revalidação periódica estável | Avança o relógio da página em 60 segundos com o usuário conectado | A sessão é revalidada de forma transparente sem desmontar os componentes e sem piscar a interface. | **Aprovado** |

---

## 5. Observações e Encaminhamentos Técnicos

1. **Dependências e Execução dos Testes Locais:**
   - Para rodar a suíte E2E do frontend pela primeira vez em um ambiente novo:
     ```bash
     npm --prefix frontend install
     npx --prefix frontend playwright install chromium
     npm --prefix frontend run test:e2e -- e2e/auth.spec.js
     ```
   - Para os testes unitários do backend e frontend:
     ```bash
     npm --prefix backend test
     npm --prefix frontend test
     ```
2. **Ambiente PostgreSQL (Homologação Final de Banco):**
   - O arquivo `backend/tests/auth.postgres.test.js` e as migrations em `database/` estão prontos para execução em pipeline de CI ou ambiente que disponibilize um banco PostgreSQL dedicado via flag `AUTH_PG_INTEGRATION=1`.
3. **Conclusão da Tarefa SCRUM-25:**
   - Todos os cenários de autenticação, expiração de sessão, logout com invalidação de cookie, bloqueio de permissões administrativas para integrantes e isolamento de dados entre usuários foram exaustivamente validados e aprovados no backend e na interface de usuário.
   - A tarefa **SCRUM-25 está pronta para conclusão**, sem impedimentos ou pendências em relação às histórias subsequentes.
