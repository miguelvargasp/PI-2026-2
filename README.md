![alt text](image.png)

# MJRewind

Plataforma web para fãs de Michael Jackson, com fluxo de **cadastro/login**, avaliação de álbuns e visualização de dados em dashboard.

## Fluxo principal do site (Cadastro e Login)

### 1) Acesse a Home
- Página inicial: `web-data-viz/public/index.html`
- Pelo menu, o usuário pode ir para **Cadastro** ou **Login**.

### 2) Cadastro de usuário
- Página: `web-data-viz/public/cadastro.html`
- Campos obrigatórios:
  - Email
  - Senha
  - Confirmar senha
- Validações aplicadas na tela:
  - todos os campos preenchidos;
  - email com `@`;
  - senha com pelo menos 8 caracteres;
  - confirmação de senha igual;
  - bloqueio de email já cadastrado.
- Envio para API:
  - `POST /usuarios/cadastrar`
- Em caso de sucesso:
  - mostra mensagem de sucesso;
  - redireciona para `login.html`.

### 3) Login de usuário
- Página: `web-data-viz/public/login.html`
- Campos obrigatórios:
  - Email
  - Senha
- Validações aplicadas na tela:
  - campos preenchidos;
  - email com `@`.
- Envio para API:
  - `POST /usuarios/autenticar`
- Em caso de sucesso:
  - salva dados no `sessionStorage` (`ID_USUARIO`, `EMAIL_USUARIO`, `NOME_USUARIO`);
  - redireciona para `indexLog.html`.

### 4) Navegação após login
- O usuário autenticado segue para:
  - Discografia (`discografia.html`);
  - páginas de avaliação dos álbuns;
  - Dashboard (`dashboard.html`) com estatísticas.

---

## Funcionalidades do projeto
- Cadastro e autenticação de usuários;
- Avaliação de álbuns (nota, comentário e música favorita);
- Dashboard com indicadores e gráfico de avaliações;
- Histórico das últimas avaliações dos álbuns conforme a seção
 Discografia

## Estrutura principal
- Front-end: `web-data-viz/public`
- Back-end (Node/Express): `web-data-viz/src`
- Banco e scripts SQL: `web-data-viz/src/database`

## Como executar (resumo)
1. Entre em `web-data-viz/`
2. Instale dependências:
   - `npm i`
3. Configure banco e variáveis de ambiente (`.env` / `.env.dev`)
4. Rode:
   - `npm start`

## Autor
- **Miguel Perez Vargas**
