# Como rodar localmente

## Pré-requisitos

- [Node.js](https://nodejs.org/) 20.9 ou superior (o CI usa 22; a Vercel, 24)
- [Docker](https://www.docker.com/), para o Postgres
- **npm** (o projeto usa só npm: não use yarn, pnpm nem bun)

## Passo a passo

1. **Clone e entre na pasta**

   ```bash
   git clone https://github.com/fraissatt/metas-app.git
   cd metas-app
   ```

2. **Suba o Postgres**

   ```bash
   docker compose up -d
   ```

   Inicia um Postgres 16 em `localhost:5433` (porta remapeada para não conflitar com um Postgres que você já tenha) e cria dois bancos: `metas_app` (app) e `metas_app_test` (testes, via `docker/init-test-db.sql`).

3. **Crie o `.env`**

   ```bash
   cp .env.example .env
   ```

   A `DATABASE_URL` padrão já aponta para o Docker acima. Troque `BETTER_AUTH_SECRET` por um valor longo e único (ex.: `openssl rand -base64 32`).

4. **Instale as dependências** (também roda `prisma generate`)

   ```bash
   npm install
   ```

5. **Aplique as migrations**

   ```bash
   npx prisma migrate dev
   ```

6. **Rode o app**

   ```bash
   npm run dev
   ```

   Abra [http://localhost:3000](http://localhost:3000).

## Variáveis de ambiente

| Variável | Para que serve | Obrigatória |
|---|---|---|
| `DATABASE_URL` | Conexão com o Postgres | Sim |
| `BETTER_AUTH_SECRET` | Assina as sessões | Sim |
| `BETTER_AUTH_URL` | URL base do app (`http://localhost:3000` local) | Sim local; na Vercel só em Produção |
| `FUNNEL_PUBLIC` | `"true"` deixa o `/funil` público; qualquer outro valor exige login | Não |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` | Lembrete diário (web push). Gere o par com `npx web-push generate-vapid-keys`. Sem elas, a opção some do menu | Não |
| `CRON_SECRET` | Protege `/api/cron/lembrete` | Só se usar o lembrete |

> Nunca faça commit do `.env` nem cole segredos em issues, PRs ou nesta Wiki.

## Scripts

| Script | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` / `npm run start` | Build de produção e execução |
| `npm run lint` | ESLint |
| `npm run test` / `npm run test:watch` | Testes (uma vez / modo watch) |
| `npm run test:tz` | Testes em UTC e em Brasília |
| `npm run test:migrate` | Migrations no banco de testes (`.env.test`) |
| `npm run db:migrate` | `prisma migrate deploy` no banco de `DATABASE_URL` (não interativo) |

## Problemas comuns

- **Porta 5433 ocupada:** outro contêiner ou Postgres usa a porta; ajuste o `docker-compose.yml` e a `DATABASE_URL`.
- **Troca de branch falha com arquivo em uso (Windows):** pare o `npm run dev` antes de trocar de branch.
- **Lembrete não aparece no menu:** faltam as chaves VAPID, ou o navegador não tem push. No iPhone, só com o app instalado na tela de início.

Próximo passo: [[Testes e CI]].
