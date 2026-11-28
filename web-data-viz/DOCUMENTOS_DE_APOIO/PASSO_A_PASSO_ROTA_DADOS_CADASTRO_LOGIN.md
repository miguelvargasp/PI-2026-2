# Passo a passo da rota dos dados — Cadastro e Login

Este documento descreve **como os dados trafegam** no projeto, do front-end ao banco, para cadastro e login.

---

## 1) Arquivos envolvidos

- Front-end:
  - `public/cadastro.html`
  - `public/login.html`
- Back-end (rotas):
  - `src/routes/usuarios.js`
- Back-end (controlador):
  - `src/controllers/usuarioController.js`
- Back-end (modelo):
  - `src/models/usuarioModel.js`
- Banco:
  - `src/database/config.js`
- Montagem do app:
  - `app.js`

---

## 2) Fluxo de **Cadastro**

## Passo 1 — Usuário preenche formulário
Em `public/cadastro.html`, a função `cadastrar()` lê:
- `inp_email`
- `inp_senha`
- `inp_confirmar`

Validações no front:
- campos obrigatórios;
- email com `@`;
- senha com mínimo de 8 caracteres;
- confirmação de senha igual;
- verificação de email já existente (lista carregada por `listar()`).

## Passo 2 — Front envia requisição HTTP
Ainda em `public/cadastro.html`:

- `fetch("/usuarios/cadastrar", { method: "POST" ... })`
- Body JSON:
  - `emailServer`
  - `senhaServer`

## Passo 3 — Express recebe na rota
Em `src/routes/usuarios.js`:
- `router.post("/cadastrar", ... usuarioController.cadastrar)`

Como `app.js` usa `app.use("/usuarios", usuarioRouter)`, o endpoint final é:
- `POST /usuarios/cadastrar`

## Passo 4 — Controller valida e delega
Em `src/controllers/usuarioController.js`, função `cadastrar(req, res)`:
- lê `req.body.emailServer` e `req.body.senhaServer`;
- valida se não estão `undefined`;
- chama `usuarioModel.cadastrar(email, senha)`.

## Passo 5 — Model monta SQL
Em `src/models/usuarioModel.js`, função `cadastrar(email, senha)`:
- monta:
```sql
INSERT INTO usuario (email, senha) VALUES ('${email}', '${senha}');
```
- chama `database.executar(instrucaoSql)`.

## Passo 6 — Config executa no MySQL
Em `src/database/config.js`, função `executar(instrucao)`:
- cria conexão com variáveis do `.env` (`DB_HOST`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD`, `DB_PORT`);
- executa `conexao.query(instrucao, ...)`;
- resolve/rejeita Promise.

## Passo 7 — Resposta volta ao front
- Sucesso: controller retorna JSON do resultado;
- Erro: retorna `status 500` com mensagem SQL.

No front (`cadastro.html`):
- mostra mensagem de sucesso;
- redireciona para `login.html`.

---

## 3) Fluxo de **Login**

## Passo 1 — Usuário preenche formulário
Em `public/login.html`, função `entrar()` lê:
- `inp_email`
- `inp_senha`

Validações no front:
- campos obrigatórios;
- email com `@`.

## Passo 2 — Front envia requisição HTTP
Em `public/login.html`:

- `fetch("/usuarios/autenticar", { method: "POST" ... })`
- Body JSON:
  - `emailServer`
  - `senhaServer`

## Passo 3 — Rota chama controller
Em `src/routes/usuarios.js`:
- `router.post("/autenticar", ... usuarioController.autenticar)`

Endpoint final:
- `POST /usuarios/autenticar`

## Passo 4 — Controller autentica
Em `src/controllers/usuarioController.js`, função `autenticar(req, res)`:
- lê email/senha do body;
- valida `undefined`;
- chama `usuarioModel.autenticar(email, senha)`;
- trata retorno:
  - 1 registro: `status 200` com `{ id, email }`;
  - 0 registros: `status 403` (inválido);
  - >1: `status 403` (inconsistência).

## Passo 5 — Model consulta SQL
Em `src/models/usuarioModel.js`, função `autenticar(email, senha)`:
```sql
SELECT id_usuario AS id, email
FROM usuario
WHERE email = '${email}' AND senha = '${senha}';
```

## Passo 6 — Front salva sessão
No sucesso (`public/login.html`):
- `sessionStorage.EMAIL_USUARIO = json.email`
- `sessionStorage.NOME_USUARIO = json.email`
- `sessionStorage.ID_USUARIO = json.id`
- redireciona para `indexLog.html`.

---

## 4) Resumo rápido dos endpoints

- `POST /usuarios/cadastrar`
- `POST /usuarios/autenticar`
- `GET /usuarios/listar` (usado no cadastro para evitar email repetido no front)

---

## 5) Observação técnica importante

Atualmente o SQL é montado por interpolação de string no model (`'${valor}'`).  
Para segurança, o ideal é migrar para queries parametrizadas (evita SQL Injection).
