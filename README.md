# Postman + Newman API Tests

![Postman](https://img.shields.io/badge/Postman-Collection%20v2.1-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6.2.3-FF6C37)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

API test suite built with **Postman** and run headlessly with **Newman**, covering
full CRUD, nested resources, negative cases, response-time checks and
field/schema validation against a public REST API.

**Author:** Isaac Furtado de Paula — QA Automation Engineer
[LinkedIn](https://www.linkedin.com/in/isaac-de-paula-4358ba388) ·
[GitHub](https://github.com/IsaacDePaula)

> **Disclaimer:** the API under test is [JSONPlaceholder](https://jsonplaceholder.typicode.com),
> a public fake REST API created for testing and prototyping. This project has
> no affiliation with JSONPlaceholder and uses no real data or credentials —
> write operations are simulated by the API and nothing is persisted.

## What it tests

**16 requests · 58 assertions**, organized in three folders:

### Posts
- `GET /posts` — 200, exactly 100 posts, every item has `userId`/`id`/`title`/`body` with correct types, unique ids, JSON content type
- `GET /posts/{id}` — 200, returns the requested post, field/type validation
- `POST /posts` — 201, response echoes the submitted payload, generated id is saved to a collection variable (`createdPostId`)
- `PUT /posts/{id}` — 200, full replacement reflected in the response
- `PATCH /posts/{id}` — 200, only the title changes, other fields preserved
- `DELETE /posts/{id}` — 200, empty response body
- `GET /posts/{id}/comments` — nested route, 5 comments, all belong to the post, valid email format
- `GET /comments?postId={id}` — query-param filtering returns only matching comments

### Users
- `GET /users` — 200, exactly 10 users, top-level fields, nested `address` (with `geo`) and `company` objects validated
- `GET /users/{id}` — 200, requested user, nested object types
- `GET /users/{id}/posts` — 10 posts, all owned by the user
- `GET /users/{id}/todos` — 20 todos, `completed` is a boolean

### Negative cases
- `GET /posts/9999` — 404 with empty body
- `GET /posts/abc` — non-numeric id returns 404
- `GET /users/9999` — 404 with empty body
- `GET /this-route-does-not-exist` — unknown route returns 404

Every request also asserts a **response time below 3000 ms**. Ids are
parameterized through collection variables (`postId`, `userId`), and the base
URL comes from the environment (`baseUrl`), so the same collection can target
another environment without editing requests.

## Project structure

```
qa-postman-newman/
├── .github/
│   └── workflows/
│       └── ci.yml                              # GitHub Actions: Newman on push/PR
├── postman/
│   ├── qa-api-tests.postman_collection.json    # Collection v2.1 (16 requests)
│   └── local.postman_environment.json          # Environment (baseUrl)
├── package.json                                # Newman devDependency + scripts
├── LICENSE
└── README.md
```

## How to run

### Option 1 — Newman CLI (headless)

Requires Node.js >= 18.

```bash
npm install
npm test            # run the collection against the live API
npm run test:report # same, plus a JUnit report in reports/newman-results.xml
```

### Option 2 — Postman app

1. Import `postman/qa-api-tests.postman_collection.json` and
   `postman/local.postman_environment.json` into Postman.
2. Select the **Local — JSONPlaceholder** environment.
3. Open the collection and click **Run** (Collection Runner), or send
   requests individually — test results appear in the **Test Results** tab.

## CI

GitHub Actions (`.github/workflows/ci.yml`) runs the full suite with Newman on
every push and pull request to `main`, and uploads the JUnit report as a build
artifact.

## Stack

- Postman Collection format v2.1, test scripts with `pm.test` / Chai assertions
- Newman 6.2.3 (CLI runner + JUnit reporter)
- Node.js >= 18 (CI uses Node 20)
- GitHub Actions

## PT-BR (resumo)

Suíte de testes de API com **Postman + Newman** sobre a JSONPlaceholder (API
pública e fictícia, sem dados reais). São **16 requisições e 58 asserções**
cobrindo CRUD completo de posts, usuários com objetos aninhados
(`address`/`company`), rotas aninhadas, filtro por query param, casos
negativos (404 para id inexistente, id não numérico e rota desconhecida) e
tempo de resposta em todas as requisições. Para rodar: `npm install` e depois
`npm test` — ou importe a coleção e o ambiente no aplicativo do Postman. O CI
no GitHub Actions executa a suíte a cada push/pull request e publica o
relatório JUnit como artefato.
