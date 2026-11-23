# Execução local

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Arquitetura](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Arquitetura) · [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas)

As instruções correspondem à entrega integrada da Sprint 3, conferida em 23/11/2026. Os exemplos usam **PowerShell**, Node.js 24 LTS e PostgreSQL 18 local.

## 1. Obter o projeto

```powershell
git clone https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias.git
cd Sistema-Baterias-Universitarias
```

Se o projeto já estiver no computador, use uma cópia atualizada da `main`, preservando antes as alterações locais do seu trabalho. Os comandos de banco deste guia partem da raiz do projeto.

## 2. Preparar o PostgreSQL

Confirme que PostgreSQL 18 está em execução e que `createdb` e `psql` estão no terminal. No Windows, pode ser necessário incluir `C:\Program Files\PostgreSQL\18\bin` no `PATH`.

Para um banco novo:

```powershell
createdb -h localhost -p 5432 -U postgres bateria_db
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/001-criar-usuarios.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/002-criar-sessoes.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/003-criar-ensaios.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/004-criar-instrumentos.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/005-criar-confirmacoes.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/006-criar-emprestimos.sql
psql -X -h localhost -p 5432 -U postgres -d bateria_db -v ON_ERROR_STOP=1 -f database/seeds/001-usuarios-desenvolvimento.sql
```

Informe a senha local do PostgreSQL quando solicitada. Ajuste host, porta e usuário conforme seu ambiente. Se `bateria_db` já existir, não execute novamente `createdb`. Cada script de estrutura deve ser aplicado uma vez; em um banco já preparado, execute somente os scripts ainda não aplicados.

O seed é exclusivo para desenvolvimento e demonstração. Pode ser reaplicado sem substituir as contas existentes. Não o execute em um ambiente com dados reais. Os comandos `psql` não leem automaticamente as variáveis `DB_*` do `.env`.

## 3. Configurar e iniciar o backend

Em um terminal, partindo da raiz:

```powershell
cd backend
npm ci
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edite `backend/.env` com os dados do seu PostgreSQL:

```dotenv
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=bateria_db
DB_USER=postgres
DB_PASSWORD=sua_senha_local
```

O valor de senha acima é apenas um marcador. O `.env` é local e não deve ser enviado ao GitHub. Depois de salvar:

```powershell
npm run dev
```

O modo de desenvolvimento recarrega o servidor ao alterar o código. Para executar sem esse acompanhamento, use `npm start`. Ambos carregam o arquivo `.env`. Com a porta do exemplo, a API atende em `http://localhost:3000`.

## 4. Verificar a API e o banco

Com o backend em execução, abra outro terminal:

```powershell
Invoke-RestMethod -Uri 'http://localhost:3000/api/health'
```

O endpoint consulta o PostgreSQL e responde `200` com `status: OK` quando consegue conectar. Se o banco estiver indisponível, responde `503` com `status: DEGRADED`. Esse resultado verifica a conexão; as tabelas de usuários e sessões também precisam estar preparadas para usar o login.

## 5. Verificar autenticação pela API

As contas abaixo são fictícias e públicas, destinadas apenas a testes:

| Perfil | E-mail | Senha de demonstração |
| --- | --- | --- |
| Diretoria | `diretoria@bateria.example` | `DiretoriaDemo!2026` |
| Integrante | `integrante@bateria.example` | `IntegranteDemo!2026` |

No PowerShell, a variável de sessão guarda o cookie entre as chamadas. Para entrar como integrante:

```powershell
$dadosLogin = @{
  email = 'integrante@bateria.example'
  senha = 'IntegranteDemo!2026'
} | ConvertTo-Json

Invoke-RestMethod -Uri 'http://localhost:3000/api/auth/login' -Method Post -ContentType 'application/json' -Body $dadosLogin -SessionVariable sessaoIntegrante
```

A resposta contém `usuario`, com identificação, nome, e-mail e perfil. O hash de senha não é retornado. Para consultar a sessão:

```powershell
Invoke-RestMethod -Uri 'http://localhost:3000/api/auth/me' -WebSession $sessaoIntegrante
```

Para sair:

```powershell
Invoke-RestMethod -Uri 'http://localhost:3000/api/auth/logout' -Method Post -ContentType 'application/json' -Body '{}' -WebSession $sessaoIntegrante
```

O logout retorna `204`, sem corpo. Uma nova consulta a `/auth/me` com essa sessão receberá `401`. Para verificar Diretoria, repita o login com a outra conta. Sessões expiram em oito horas.

No navegador, o frontend usa `/api` pelo proxy local do Vite, sem gravar token ou senha no `localStorage`. Os exemplos e os códigos de erro completos estão no [contrato de autenticação](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/autenticacao.md).

## 6. Executar a interface

Abra outro terminal na raiz do projeto:

```powershell
cd frontend
npm ci
npm run dev
```

Abra o endereço informado pelo Vite, normalmente `http://localhost:5173`, e entre com uma conta de demonstração.

1. Como diretoria, cadastre um integrante, um ensaio, um tipo de instrumento e uma unidade disponível.
2. Entre com a conta de integrante, abra a agenda e confirme a participação escolhendo o tipo cadastrado.
3. Volte à conta de diretoria, abra **Demanda e disponibilidade** e selecione o ensaio. Em **Empréstimos**, registre uma retirada para o integrante e a unidade cadastrados.
4. Atualize a comparação para conferir a redução na disponibilidade. Registre a devolução e atualize o painel novamente. O responsável pode consultar o próprio histórico pelo menu **Empréstimos**.

O proxy do Vite encaminha `/api` para `http://localhost:3000`. O backend precisa estar em execução nessa porta para as chamadas da interface. Se a porta do backend mudar, ajuste também o destino do proxy.

Para gerar o build da interface, na pasta `frontend/`:

```powershell
npm run build
```

## 7. Executar os testes

Na pasta `backend/`:

```powershell
npm test
```

A suíte padrão verifica entidade, hashes, contrato HTTP, sessão e permissões. Os testes HTTP de autenticação usam repositórios em memória. O teste do endpoint de saúde aceita banco disponível ou indisponível; sua aprovação, isoladamente, não comprova conexão com o banco. As integrações PostgreSQL do backend são habilitadas separadamente e aparecem como ignoradas na execução padrão.

Na pasta `frontend/`:

```powershell
npm test
```

Os testes unitários cobrem sessão, cliente HTTP, permissões e validações dos módulos. Para o navegador, instale as dependências do backend e use, em frontend/:

```powershell
$env:PLAYWRIGHT_CHANNEL = 'chrome'
npm run test:e2e
Remove-Item Env:PLAYWRIGHT_CHANNEL
```

Requer Chrome instalado; alternativamente instale Chromium com `npx playwright install chromium`. A suíte padrão usa persistência em memória. Os cenários integrados que exigem PostgreSQL ficam ignorados sem opt-in.

### Integração com PostgreSQL

O teste de autenticação exige um banco vazio e descartável com prefixo `bateria_auth_test_`, como `bateria_auth_test_local`. O próprio teste aplica a estrutura e os dados fictícios. Não prepare suas tabelas antes e não aponte para o banco de uso da aplicação.

Configure `backend/.env.test` a partir de `backend/.env.test.example`, informando `NODE_ENV=test` e a conexão desse banco. Na raiz, execute:

```powershell
$env:AUTH_PG_INTEGRATION = '1'
try {
  node --env-file=backend/.env.test --test backend/tests/auth.postgres.test.js
} finally {
  Remove-Item Env:AUTH_PG_INTEGRATION
}
```

Para repetir, prepare outro banco vazio. O teste recusa nomes fora do prefixo e falha se as tabelas já existirem. Os testes SQL de usuários têm instruções próprias no [README do banco](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/database/README.md).

Os testes com PostgreSQL de confirmações, empréstimos e demanda têm instruções próprias e usam bancos descartáveis. Consulte [confirmações](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-confirmacoes.md), [empréstimos](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-emprestimos.md) e [demanda](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-demanda.md).

## Problemas frequentes

| Situação | Conferir |
| --- | --- |
| Falta de `DB_PASSWORD` na inicialização | Criação e preenchimento de `backend/.env` |
| Saúde da API retorna `503` | Serviço PostgreSQL, host, porta, banco, usuário e senha |
| Login falha por falta de tabelas | Aplicação de `001-criar-usuarios.sql` e `002-criar-sessoes.sql` |
| Credenciais de demonstração recusadas | Aplicação do seed e eventual alteração anterior da conta |
| Resposta `403 ORIGEM_INVALIDA` no navegador | Uso de `/api` pelo proxy, na mesma origem da interface |
| Agenda ou estoque falham por falta de tabelas | Aplicação dos scripts `003` e `004` no banco correto |
| Confirmações ou demanda falham por falta de tabela | Aplicação do script `005` |
| Empréstimos falham por falta de tabela | Aplicação do script `006` |

A execução conjunta com PostgreSQL usa banco vazio e descartável com prefixo `bateria_frontend_estoque_test_`, `NODE_ENV=test` e `ESTOQUE_E2E_POSTGRES=1`. Configure `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` e `DB_PASSWORD` no ambiente e execute `npm run test:e2e` em frontend/. Os scripts `001` a `004` e as contas fictícias são aplicados pelo servidor de testes. Não use o banco de trabalho; uma nova rodada exige outro banco vazio. Os comandos completos estão no [guia do frontend](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/frontend/README.md#conferência-conjunta--scrum-29-scrum-33-e-scrum-34).
