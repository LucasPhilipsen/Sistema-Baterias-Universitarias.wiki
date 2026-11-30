# Arquitetura

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local) · [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas)

**Versão documentada em 30/11/2026.** A interface React usa a API Express e o PostgreSQL para acesso, integrantes, ensaios, estoque, confirmações, presença, empréstimos, manutenção e demanda. O backend organiza o domínio em classes de entidades, serviços, repositórios e controllers.

## Componentes

```mermaid
flowchart TB
  UI["React: páginas e sessão"] -->|"session.request /api"| R["Express: autenticação e autorização"]
  R --> C["Controllers dos módulos"]
  C --> S["Serviços e entidades de domínio"]
  S --> P["Repositórios SQL parametrizados / pg"]
  P --> DB[("PostgreSQL 18: cadastro, agenda, presenças e movimentações de estoque")]
```

No desenvolvimento, o Vite encaminha `/api` para o backend em `http://localhost:3000`. As páginas usam o cliente autenticado compartilhado. Cadastro e edição de integrantes, gestão da agenda, movimentação de empréstimos, consulta de demanda, controle de presença e manutenção exigem diretoria. Uma conta autenticada pode alterar a própria confirmação. Integrantes consultam o próprio histórico de empréstimos.

## Organização dos arquivos

| Local | Responsabilidade |
| --- | --- |
| `frontend/src/App.jsx` | Layout, navegação e rotas protegidas |
| `frontend/src/components/` | Componentes visuais compartilhados |
| `frontend/src/services/http.js` | Requisições e respostas JSON |
| `backend/server.js` | Inicialização do servidor |
| `backend/src/app.js` | Configuração do Express e registro das rotas |
| `backend/src/routes/` | Endereços e sequência dos middlewares/controllers |
| `backend/src/controllers/` | Leitura da requisição e montagem da resposta |
| `backend/src/services/` | Regras de negócio dos módulos |
| `backend/src/repositories/` | Consultas SQL parametrizadas |
| `backend/src/entities/` | Entidades do domínio, como `Usuario`, `Ensaio`, `Instrumento`, `Confirmacao`, `Emprestimo`, `Presenca` e `Manutencao` |
| `backend/src/config/` | Ambiente, conexão e composição dos serviços |
| `database/` | Scripts de estrutura, dados fictícios e testes SQL |

## Classes da autenticação

```mermaid
classDiagram
  class Usuario {
    +ehDiretoria()
    +toJSON()
  }
  class AuthController {
    +entrar(req, res)
    +consultar(req, res)
    +sair(req, res)
  }
  class AuthService {
    +entrar(dados, tokenAnterior)
    +autenticar(token)
    +sair(token)
  }
  class SenhaService {
    +verificar(senha, hash)
  }
  class UsuarioRepository {
    +buscarPorEmail(email)
  }
  class SessaoRepository {
    +criar(registro)
    +buscarUsuarioPorHash(tokenHash)
    +removerPorHash(tokenHash)
  }
  AuthController --> AuthService : usa
  AuthService --> SenhaService : confere senha
  AuthService --> UsuarioRepository : busca usuario
  AuthService --> SessaoRepository : administra sessao
  UsuarioRepository --> Usuario : constroi
  SessaoRepository --> Usuario : recupera
```

`Usuario` mantém os dados privados, valida o modelo, identifica o perfil de diretoria e omite o hash de senha ao gerar JSON. `AuthService` coordena as regras; os repositórios concentram o SQL. Os serviços recebem suas dependências pelo construtor, permitindo verificar o contrato HTTP com repositórios em memória e executar uma verificação separada com PostgreSQL real.

O arquivo `backend/src/config/autenticacao.js` monta as instâncias usadas pela aplicação. A conexão é compartilhada pelo pool `pg` da SCRUM-20.

## Fluxo de login

```mermaid
sequenceDiagram
  participant H as Cliente HTTP
  participant A as API Express
  participant B as PostgreSQL
  H->>A: POST /api/auth/login com JSON
  A->>B: Buscar usuario pelo repositorio
  B-->>A: Dados do usuario ou ausencia
  A->>A: AuthService valida dados e SenhaService confere senha
  alt Credenciais validas
    A->>A: Gerar token e expiracao
    A->>B: SessaoRepository grava a sessao
    B-->>A: Gravacao concluida
    A-->>H: AuthController responde 200, usuario e cookie
  else Credenciais invalidas
    A-->>H: errorHandler responde 401 com mensagem generica
  end
```

O navegador guarda o cookie `bateria_sessao` e o enviará nas requisições seguintes à mesma origem. `GET /api/auth/me` passa pelo middleware de autenticação, que consulta a sessão e preenche `req.usuario`. No logout, o repositório remove a sessão e o controller limpa o cookie.

## Persistência e permissões

| Tabela | Dados principais | Regras |
| --- | --- | --- |
| `usuarios` | Identificação, nome, e-mail, hash de senha e perfil | E-mail único e normalizado; perfis `DIRETORIA` e `INTEGRANTE` |
| `sessoes` | Hash do token, usuário e expiração | Vínculo com usuário, expiração absoluta e remoção em cascata ao excluir o usuário |
| `ensaios` | Instante, local, descrição e situação | Data com fuso; cancelamento mantém o registro e impede edição |
| `tipos_instrumentos` | Nome do tipo | Unicidade sem diferenciar maiúsculas/minúsculas |
| `instrumentos` | Tipo, identificação, situação e observações | Identificação global única, chave estrangeira e situações controladas |
| `confirmacoes` | Usuário, ensaio, tipo e datas | Um registro por usuário e ensaio. `cancelado_em` nulo identifica a confirmação ativa. |
| `emprestimos` | Usuário, unidade, retirada e devolução | O índice único parcial permite um empréstimo aberto por unidade. |
| `presencas` | Ensaio, integrante, comparecimento e horário | A chave `(ensaio_id, usuario_id)` garante um registro por integrante e ensaio. |
| `manutencoes` | Unidade, motivo, abertura e encerramento | O índice único parcial permite uma manutenção aberta por unidade. |

Uma sessão dura oito horas. O token original fica no cookie; o banco armazena seu hash SHA-256. Senhas são conferidas com scrypt, salt próprio e comparação por `timingSafeEqual`. O cookie usa `HttpOnly`, `SameSite=Lax` e `Secure` quando o ambiente é de produção.

Os middlewares verificam sessão e perfil. As confirmações usam o usuário da sessão para localizar a própria participação. No histórico de empréstimos, a API usa esse mesmo usuário para filtrar os registros de integrantes.

## Classes dos módulos

| Módulo | Classes principais |
| --- | --- |
| Ensaios | Ensaio, EnsaioService, EnsaioRepository e EnsaioController |
| Tipos | TipoInstrumento, TipoInstrumentoService, TipoInstrumentoRepository e TipoInstrumentoController |
| Unidades | Instrumento, InstrumentoService, InstrumentoRepository e InstrumentoController |
| Resumo do estoque | EstoqueService, EstoqueController e agregações do InstrumentoRepository |
| Integrantes | IntegranteController, IntegranteService e UsuarioRepository |
| Confirmações | ConfirmacaoController, ConfirmacaoService, ConfirmacaoRepository e Confirmacao |
| Empréstimos | EmprestimoController, EmprestimoService, EmprestimoRepository e Emprestimo |
| Presença | PresencaController, PresencaService, PresencaRepository e Presenca |
| Manutenção | ManutencaoController, ManutencaoService, ManutencaoRepository e Manutencao |
| Demanda | DemandaController, DemandaService, DemandaRepository e ItemDemanda |

Controllers recebem HTTP; serviços aplicam regras; entidades validam o domínio e
repositórios persistem os dados. Atualizações de ensaios e troca de tipo de unidade
usam transação e bloqueio da linha para conferir a situação atual. Unidades
emprestadas ou em manutenção não podem trocar de tipo. Somente disponíveis entram
na contagem disponível; tipos zerados também aparecem.

A interface apresenta os horários em America/Sao_Paulo. A API devolve instantes em UTC.

A confirmação usa a restrição única de usuário e ensaio. O cancelamento registra a data e uma nova confirmação reaproveita o mesmo ID. A lista de presença reúne todos os integrantes, com **Presente**, **Ausente** ou **Sem marcação**. A gravação atualiza apenas `presencas`, preservando a confirmação. O bloqueio da linha do ensaio coordena a gravação com o cancelamento. Em um ensaio cancelado, a diretoria pode consultar o histórico.

Retirada, devolução, abertura e encerramento de manutenção bloqueiam a mesma linha de `instrumentos`. Cada operação grava o histórico e atualiza a situação da unidade na mesma transação. Unidades emprestadas precisam ser devolvidas para entrar em manutenção. Ao encerrar uma manutenção, a unidade volta a `DISPONIVEL`.

A demanda agrupa as confirmações com `cancelado_em IS NULL` e as unidades `DISPONIVEL` por tipo. A falta é `max(0, confirmados - disponíveis)`. As consultas seguintes refletem as movimentações gravadas.

## Referências da implementação

- [Código do backend](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/backend/src).
- [Contrato de autenticação e integração](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/autenticacao.md).
- [Scripts de banco](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/database).
- [Contrato de integrantes](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-integrantes.md).
- [Contrato de confirmações](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-confirmacoes.md).
- [Contrato de empréstimos](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-emprestimos.md).
- [Contrato de demanda](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-demanda.md).
- [Contrato de presença](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-presencas.md).
- [Contrato de manutenção](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/contrato-manutencoes.md).
- [PR #7 — autenticação e autorização](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/7).
