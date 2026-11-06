# Arquitetura

[Início](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Home) · [Execução local](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Execucao-local) · [Requisitos e entregas](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/wiki/Requisitos-e-entregas)

**Versão documentada: 06/11/2026.** A arquitetura abaixo descreve a base existente e o módulo de autenticação da API. Os módulos de ensaios, instrumentos e movimentações serão acrescentados conforme suas implementações.

## Componentes

```mermaid
flowchart TB
  subgraph navegador["Navegador"]
    UI["React + Vite<br/>Navegação e componentes"]
  end
  HTTP["Cliente HTTP de verificação"]
  subgraph backend["Backend Node.js + Express"]
    R["Rotas e middlewares"]
    C["AuthController"]
    S["AuthService"]
    P["SenhaService<br/>scrypt"]
    UR["UsuarioRepository"]
    SR["SessaoRepository"]
    R --> C --> S
    S --> P
    S --> UR
    S --> SR
  end
  DB[("PostgreSQL<br/>usuarios e sessoes")]
  UI -. "Integração da SCRUM-24 pendente" .-> R
  HTTP -->|"HTTP / JSON"| R
  UR -->|"SQL via pg"| DB
  SR -->|"SQL via pg"| DB
```

No desenvolvimento, o Vite encaminha `/api` para o backend em `http://localhost:3000`. Na versão atual, as páginas iniciais da interface ainda não executam as operações de autenticação. É possível verificar a API diretamente por HTTP.

## Organização dos arquivos

| Local | Responsabilidade |
| --- | --- |
| `frontend/src/App.jsx` | Layout, navegação e páginas iniciais |
| `frontend/src/components/` | Componentes visuais compartilhados |
| `frontend/src/services/http.js` | Requisições e respostas JSON |
| `backend/server.js` | Inicialização do servidor |
| `backend/src/app.js` | Configuração do Express e registro das rotas |
| `backend/src/routes/` | Endereços e sequência dos middlewares/controllers |
| `backend/src/controllers/` | Leitura da requisição e montagem da resposta |
| `backend/src/services/` | Regras de autenticação, sessão e verificação de senha |
| `backend/src/repositories/` | Consultas SQL parametrizadas |
| `backend/src/entities/` | Modelo de domínio `Usuario` |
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

O navegador guardará o cookie `bateria_sessao` e o enviará nas requisições seguintes à mesma origem. `GET /api/auth/me` passa pelo middleware de autenticação, que consulta a sessão e preenche `req.usuario`. No logout, o repositório remove a sessão e o controller limpa o cookie.

## Persistência e permissões

| Tabela | Dados principais | Regras |
| --- | --- | --- |
| `usuarios` | Identificação, nome, e-mail, hash de senha e perfil | E-mail único e normalizado; perfis `DIRETORIA` e `INTEGRANTE` |
| `sessoes` | Hash do token, usuário e expiração | Vínculo com usuário, expiração absoluta e remoção em cascata ao excluir o usuário |

Uma sessão dura oito horas. O token original fica no cookie; o banco armazena seu hash SHA-256. Senhas são conferidas com scrypt, salt próprio e comparação por `timingSafeEqual`. O cookie usa `HttpOnly`, `SameSite=Lax` e `Secure` quando o ambiente é de produção.

Os middlewares verificam autenticação, perfil de diretoria e acesso ao próprio usuário. Os responsáveis pelos próximos módulos deverão aplicá-los às suas rotas e conferir a propriedade dos recursos em seus serviços. Uma confirmação ou empréstimo, por exemplo, exige verificar a quem o registro pertence.

## Referências da implementação

- [Código do backend](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/backend/src).
- [Contrato de autenticação e integração](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/blob/main/docs/autenticacao.md).
- [Scripts de banco](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/tree/main/database).
- [PR #7 — autenticação e autorização](https://github.com/LucasPhilipsen/Sistema-Baterias-Universitarias/pull/7).
