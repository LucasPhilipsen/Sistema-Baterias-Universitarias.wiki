# Arquitetura

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local) · [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas)

**Versão documentada: 11/11/2026.** Interface, API e PostgreSQL integram autenticação, ensaios e estoque. O backend usa classes de entidades, serviços, repositórios e controllers.

## Componentes

```mermaid
flowchart TB
  UI["React: acesso, agenda e estoque"] -->|"session.request /api"| R["Express: autenticação e autorização"]
  R --> C["Controllers de acesso, ensaios e estoque"]
  C --> S["Serviços e entidades de domínio"]
  S --> P["Repositórios SQL parametrizados / pg"]
  P --> DB[("PostgreSQL: usuarios, sessoes, ensaios, tipos_instrumentos e instrumentos")]
```

No desenvolvimento, o Vite encaminha `/api` para o backend em `http://localhost:3000`. As páginas usam o cliente autenticado compartilhado. Consultas são permitidas aos dois perfis; alterações exigem diretoria também na API.

## Organização dos arquivos

| Local | Responsabilidade |
| --- | --- |
| `frontend/src/App.jsx` | Layout, navegação e rotas protegidas de ensaios e estoque |
| `frontend/src/components/` | Componentes visuais compartilhados |
| `frontend/src/services/http.js` | Requisições e respostas JSON |
| `backend/server.js` | Inicialização do servidor |
| `backend/src/app.js` | Configuração do Express e registro das rotas |
| `backend/src/routes/` | Endereços e sequência dos middlewares/controllers |
| `backend/src/controllers/` | Leitura da requisição e montagem da resposta |
| `backend/src/services/` | Regras de autenticação, ensaios, tipos, unidades e estoque |
| `backend/src/repositories/` | Consultas SQL parametrizadas |
| `backend/src/entities/` | Entidades `Usuario`, `Ensaio`, `TipoInstrumento` e `Instrumento` |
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

Uma sessão dura oito horas. O token original fica no cookie; o banco armazena seu hash SHA-256. Senhas são conferidas com scrypt, salt próprio e comparação por `timingSafeEqual`. O cookie usa `HttpOnly`, `SameSite=Lax` e `Secure` quando o ambiente é de produção.

Os middlewares verificam autenticação, perfil de diretoria e acesso ao próprio usuário. Os responsáveis pelos próximos módulos deverão aplicá-los às suas rotas e conferir a propriedade dos recursos em seus serviços. Uma confirmação ou empréstimo, por exemplo, exige verificar a quem o registro pertence.

## Classes dos módulos

| Módulo | Classes principais |
| --- | --- |
| Ensaios | Ensaio, EnsaioService, EnsaioRepository e EnsaioController |
| Tipos | TipoInstrumento, TipoInstrumentoService, TipoInstrumentoRepository e TipoInstrumentoController |
| Unidades | Instrumento, InstrumentoService, InstrumentoRepository e InstrumentoController |
| Resumo do estoque | EstoqueService, EstoqueController e agregações do InstrumentoRepository |

Controllers recebem HTTP; serviços aplicam regras; entidades validam o domínio e
repositórios persistem os dados. Atualizações de ensaios e troca de tipo de unidade
usam transação e bloqueio da linha para conferir a situação atual. Unidades
emprestadas ou em manutenção não podem trocar de tipo. Somente disponíveis entram
na contagem disponível; tipos zerados também aparecem.

A interface interpreta e apresenta ensaios em America/Sao_Paulo; API e banco
trabalham com o instante e a API devolve UTC. Confirmar participação e registrar
presença são funcionalidades futuras, distintas do cadastro de ensaios.

## Referências da implementação

- [Código do backend](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/backend/src).
- [Contrato de autenticação e integração](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/autenticacao.md).
- [Scripts de banco](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/database).
- [PR #7 — autenticação e autorização](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/7).
