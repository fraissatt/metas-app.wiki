# Testes e CI

## Filosofia

- **Postgres de verdade, sem mocks do Prisma.** A camada de dados é testada contra o banco `metas_app_test`. Os componentes têm testes com Testing Library.
- **Isolamento por usuário testado** em cada módulo de dados: o registro de outra pessoa se comporta como inexistente.
- **Regras puras testadas sem mocks** (datas, estatísticas, pontinhos, revisão, lembrete, plano do quiz).
- **Dois fusos:** a suíte roda em UTC (como o servidor da Vercel) e em `America/Sao_Paulo` (como as pessoas usam).
- **Guardas de padrão:** um teste reprova cor hexadecimal fixa nos componentes (cores só por tokens), outros garantem contraste WCAG AA nas duas paletas, e um impede contas de data fora de `src/lib/dates.ts`.

São mais de 900 testes em cerca de 130 arquivos (`*.test.ts(x)`, ao lado do código).

## Rodando localmente

1. Postgres no ar: `docker compose up -d`.
2. Crie `.env.test` na raiz (ignorado pelo git):

   ```bash
   DATABASE_URL="postgresql://metas:metas@localhost:5433/metas_app_test"
   BETTER_AUTH_SECRET="test-secret"
   ```

3. Migrations no banco de testes: `npm run test:migrate`.
4. Rode: `npm run test`, `npm run test:watch` ou `npm run test:tz` (os dois fusos, pelo `scripts/test-both-tz.mjs`).

Para mudanças só visuais já aprovadas, os testes da área bastam; a suíte completa nos dois fusos roda no CI.

## CI no GitHub Actions

Workflow [`ci.yml`](https://github.com/fraissatt/metas-app/blob/master/.github/workflows/ci.yml), em todo push e PR para `develop` e `master`. Execuções anteriores do mesmo ramo são canceladas.

| Job | O que roda |
|---|---|
| **Lint e tipos** | `npm ci`, `npm run lint`, `npx tsc --noEmit` (Node 22) |
| **Testes (TZ=UTC)** | Postgres 16 como serviço, `prisma migrate deploy`, `vitest run` |
| **Testes (TZ=America/Sao_Paulo)** | O mesmo, no fuso de Brasília |

Os três checks precisam estar verdes para um PR entrar em `develop` ou `master` (proteção de branch).

## Outras automações

| Workflow | Quando | O que faz |
|---|---|---|
| [`close-issues-on-develop.yml`](https://github.com/fraissatt/metas-app/blob/master/.github/workflows/close-issues-on-develop.yml) | PR mergeado na `develop` | Fecha as issues citadas com `Closes/Fixes/Resolves #N` e comenta "Entregue pelo PR #…" (o GitHub só faz isso sozinho em PRs para a `master`). |
| [`release-on-master.yml`](https://github.com/fraissatt/metas-app/blob/master/.github/workflows/release-on-master.yml) | Push na `master` | Se a versão do `package.json` ainda não tem tag, cria a tag `vX.Y.Z` e a GitHub Release, com as notas da seção "Depois" do PR da release. |

Veja [[Fluxo de git e versões]].
