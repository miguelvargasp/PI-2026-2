# Passo a passo da rota dos dados — Avaliações e Dashboard

Este documento mostra o fluxo completo das avaliações: envio, persistência em banco e consumo na dashboard.

---

## 1) Arquivos envolvidos

- Front-end:
  - `public/avaliacaoTHR.html` (mesmo padrão para as demais páginas de álbum)
  - `public/js/avaliacao.js`
  - `public/dashboard.html`
- Back-end (rotas):
  - `src/routes/avaliacoes.js`
- Back-end (controlador):
  - `src/controllers/avaliacaoController.js`
- Back-end (modelo):
  - `src/models/avaliacaoModel.js`
- Banco:
  - `src/database/config.js`
- Montagem do app:
  - `app.js`

---

## 2) Fluxo de **Cadastro de Avaliação**

## Passo 1 — Página define o álbum
Exemplo em `public/avaliacaoTHR.html`:
- chama `configurarPaginaAvaliacao("Thriller")`.

## Passo 2 — Front valida dados
Em `public/js/avaliacao.js`, função `avaliar()`:
- exige usuário logado (`sessionStorage.ID_USUARIO`);
- coleta:
  - `nota`
  - `musica`
  - `comentario`
- valida:
  - todos obrigatórios;
  - nota entre 0 e 10;
  - comentário até 100 caracteres.

## Passo 3 — Front envia para API
Em `public/js/avaliacao.js`:
- `fetch("/avaliacoes/cadastrar", { method: "POST" ... })`
- Body JSON:
  - `idUsuarioServer`
  - `albumServer`
  - `notaServer`
  - `musicaServer`
  - `comentarioServer`

## Passo 4 — Rota direciona ao controller
Em `src/routes/avaliacoes.js`:
- `router.post("/cadastrar", ... avaliacaoController.cadastrar)`

Com `app.js` (`app.use("/avaliacoes", avaliacoesRouter)`), endpoint final:
- `POST /avaliacoes/cadastrar`

## Passo 5 — Controller valida e resolve vínculos
Em `src/controllers/avaliacaoController.js`, função `cadastrar(req, res)`:
- valida tipo/intervalo dos campos;
- busca em paralelo:
  - usuário (`buscarUsuarioPorId`)
  - álbum por título (`buscarAlbumPorTitulo`)
- se ambos existirem, obtém `id_album` e chama:
  - `avaliacaoModel.cadastrar(idUsuario, idAlbum, nota, comentario, musicaFavorita)`.

## Passo 6 — Model grava no banco
Em `src/models/avaliacaoModel.js`, função `cadastrar(...)`:
```sql
INSERT INTO avaliacao (fk_usuario, fk_album, nota, comentario, musica_favorita)
VALUES (${idUsuario}, ${idAlbum}, ${nota}, '${comentario}', '${musicaFavorita}');
```

Execução ocorre via `database.executar(...)` em `src/database/config.js`.

## Passo 7 — Resposta ao front
- Sucesso: `status 201` com mensagem de sucesso;
- Erros de validação: `status 400/404`;
- Erro interno: `status 500`.

---

## 3) Fluxo de **Dados da Dashboard**

Em `public/dashboard.html`, ao carregar:
```js
Promise.all([
  fetch("/avaliacoes/dashboard/kpis"),
  fetch("/avaliacoes/dashboard/por-album"),
  fetch("/avaliacoes/dashboard/ultimas?limite=3")
])
```

### Endpoint 1 — KPIs
- Rota: `GET /avaliacoes/dashboard/kpis`
- Controller: `buscarKpis()`
- Model:
  - `buscarAlbumMaisAvaliado()` → álbum com maior quantidade de avaliações (+ média do álbum)
  - `buscarTotaisDashboard()` → total de avaliações e média geral
- Uso no front:
  - preenche cartões de KPI (`preencherKpis`).

### Endpoint 2 — Quantidade por álbum (gráfico)
- Rota: `GET /avaliacoes/dashboard/por-album`
- Controller: `buscarPorAlbum()`
- Model: `buscarQuantidadePorAlbum()`
- SQL retorna `album` + `quantidade` (ordenado por ano de lançamento)
- Uso no front:
  - monta gráfico de barras horizontal com Chart.js (`desenharGrafico`).

### Endpoint 3 — Últimas avaliações
- Rota: `GET /avaliacoes/dashboard/ultimas?limite=3`
- Controller: `buscarUltimas()` (valida `limite`)
- Model: `buscarUltimasAvaliacoes(limite)`
- Uso no front:
  - renderiza cards com álbum, nota, música favorita e comentário (`preencherUltimas`).

---

## 4) Mapa rápido das rotas de avaliação/dashboard

- `POST /avaliacoes/cadastrar`
- `GET /avaliacoes/dashboard/kpis`
- `GET /avaliacoes/dashboard/por-album`
- `GET /avaliacoes/dashboard/ultimas?limite=3`

---

## 5) Conexão com banco (`src/database/config.js`)

Todos os modelos usam `database.executar(instrucaoSql)`, que:
- abre conexão `mysql2` com variáveis de ambiente;
- executa a query;
- fecha conexão;
- retorna Promise para controller responder HTTP.

---

## 6) Observação técnica importante

Assim como no módulo de usuários, as queries no model estão com interpolação de string.  
Recomendável migrar para queries parametrizadas para reduzir risco de SQL Injection.
