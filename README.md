# ecommerce-api

API REST de e-commerce em Node.js + TypeScript, organizada com Clean Architecture — projeto de estudo criado em aula de Arquitetura Limpa e aprimorado durante a pós-graduação, com autenticação JWT, TypeORM + PostgreSQL, upload de arquivos (S3/R2), documentação Swagger e testes unitários e de integração.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0902?style=for-the-badge&logo=typeorm&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

> Projeto de estudo e laboratório de aprendizado — não é um sistema pronto para produção. O valor está no processo: separação de camadas, injeção de dependência, validação, autenticação e persistência, com anotações de estudo na pasta `docs/`.

## O que o projeto faz

- API REST "para gerenciamento de vendas" (conforme a descrição do Swagger em `src/common/infrastructure/http/app.ts`), estruturada em camadas de domínio, aplicação e infraestrutura (Clean Architecture).
- Autenticação com JWT e hash de senha com `bcryptjs`.
- Validação de entrada com Zod e transformação de objetos com `class-transformer`.
- Injeção de dependência com TSyringe.
- Persistência com TypeORM + PostgreSQL, com migrations (`migration:run`, `migration:revert`, `migration:show`).
- Upload de arquivos com Multer e AWS S3 / Cloudflare R2 (variáveis em `.env.example`).
- Envio de e-mails com Nodemailer (templates Handlebars).
- Documentação interativa com Swagger UI em `/docs`.
- Testes unitários e de integração com Jest (os testes de integração sobem um PostgreSQL em container Docker na porta 5433).

## Tecnologias

- **Linguagem:** TypeScript 5.5 (Node.js 20+)
- **Framework:** Express 4
- **Banco de dados:** PostgreSQL, via TypeORM 0.3 e driver `pg`
- **Autenticação:** `jsonwebtoken` 9 e `bcryptjs`
- **Validação e transformação:** Zod e `class-transformer`
- **Injeção de dependência:** TSyringe
- **Upload e e-mail:** Multer, AWS SDK (S3), Nodemailer + Handlebars
- **Documentação:** `swagger-jsdoc` + `swagger-ui-express`
- **Testes:** Jest + `ts-jest`, com `@faker-js/faker`
- **Qualidade:** ESLint 9 + Prettier
- **Infra:** Docker e Docker Compose (PostgreSQL)

## Pré-requisitos

- [Node.js](https://nodejs.org/) 20+
- npm
- Docker (para o PostgreSQL e para os testes de integração)
- PostgreSQL — via container ou ambiente local

## Como rodar

### 1. Clonar o repositório

```bash
git clone https://github.com/Benevanio/ecommerce-api.git
cd ecommerce-api
```

### 2. Instalar as dependências

```bash
npm ci
```

### 3. Configurar as variáveis de ambiente

Copie o `.env.example` para `.env` e ajuste conforme o seu banco e a sua necessidade local:

```bash
cp .env.example .env
```

Variáveis presentes no `.env.example` (valores de exemplo):

```env
PORT=3333
NODE_ENV=development
API_URL=http://localhost:3333

DB_TYPE=postgres
DB_HOST=localhost
DB_PORT=5432
DB_SCHEMA=public
DB_NAME=postgres
DB_USER=postgres
DB_PASS=postgres

JWT_SECRET=<redacted>
JWT_EXPIRES_IN=86400

# Upload com Cloudflare/Amazon S3
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_R2_URL=
BUCKET_NAME=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

### 4. Subir o PostgreSQL com Docker Compose

```bash
docker compose up -d
```

O `docker-compose.yml` sobe um PostgreSQL (imagem `bitnami/postgresql:latest`, container `db_postgres`) na porta `5432`, com banco `postgres` e usuário `postgres`.

### 5. Rodar as migrations

```bash
npm run migration:run
```

### 6. Iniciar a API em modo desenvolvimento

```bash
npm run dev
```

A API sobe em `http://localhost:3333` (porta definida em `.env.example` e exposta no `Dockerfile`) e a documentação Swagger fica em `http://localhost:3333/docs`.

## Scripts

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia a aplicação em modo desenvolvimento (`ts-node-dev`) |
| `npm run build` | Compila o TypeScript para `dist/` (`tsc`) |
| `npm run lint` | Executa o ESLint |
| `npm test` | Executa os testes unitários (Jest, com `.env.test`) |
| `npm run test:int` | Executa os testes de integração (sobe um container `testsdb` com PostgreSQL na porta 5433 e o remove ao final) |
| `npm run migration:run` | Aplica as migrations do TypeORM |
| `npm run migration:revert` | Reverte a última migration |
| `npm run migration:show` | Lista as migrations aplicadas/pendentes |

## Rodar com Docker

O projeto tem um `Dockerfile` multi-stage (Node 20 Alpine): o estágio de build compila o TypeScript e o estágio de produção roda `node dist/common/infrastructure/http/server.js`, expondo a porta `3333`.

> ⚠️ **Não confirmado nos arquivos lidos:** não há um serviço da API no `docker-compose.yml` (ele só define o PostgreSQL), então o comando exato para subir a API em container não foi documentado aqui — o `Dockerfile` existe, mas o fluxo de build/run dele não foi confirmado.

## Estrutura

```text
ecommerce-api/
├── src/
│   ├── common/              # Contratos, erros e abstrações centrais (domain),
│   │                        # configurações, providers, HTTP e banco (infrastructure),
│   │                        # e configuração do TypeORM (typeorm)
│   └── products/            # Módulo de produtos (domain, infrastructure, repositories)
├── docs/                    # Anotações de estudo: JWT, class-transformer, injeção de
│                            # dependência, testes de integração, gerenciamento de perfil
│                            # e senha, TypeORM, upload de arquivos, use cases, Swagger,
│                            # módulo de pedidos e repositórios
├── Dockerfile               # Build multi-stage (Node 20 Alpine), porta 3333
├── docker-compose.yml       # PostgreSQL (bitnami/postgresql) na porta 5432
├── jest.config.ts           # Testes unitários
├── jest.int.config.ts       # Testes de integração
├── package.json
└── tsconfig.json
```

> ⚠️ **Não confirmado nos arquivos lidos:** os módulos além de `products` (por exemplo, o módulo de pedidos documentado em `docs/orders-module.md`) não aparecem na listagem de `src/` lida — só `src/common` e `src/products` foram confirmados. Confira a árvore completa de `src/` antes de descrever os demais módulos.

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Sugestões bem-vindas: alinhar a documentação dos módulos com o que existe em `src/`, documentar os endpoints da API e adicionar o serviço da API ao `docker-compose.yml`.

## Autor

- [Benevanio Santos](https://github.com/Benevanio) — [LinkedIn](https://www.linkedin.com/in/bene-tesla/) · [Portfólio](https://bene-teslav1.vercel.app/) · [Instagram](https://www.instagram.com/bene_tesla/)

## Referências

- [TypeORM](https://typeorm.io/)
- [Express](https://expressjs.com/)
- [TSyringe](https://github.com/microsoft/tsyringe)
- [Swagger / OpenAPI](https://swagger.io/)
