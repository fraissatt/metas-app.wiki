# Deploy

**Produção:** [metas-app-flax.vercel.app](https://metas-app-flax.vercel.app)

## Como funciona

- A **Vercel** publica a branch `master` a cada push. PRs ganham ambientes de Preview.
- As funções rodam na região **São Paulo** (`gru1`, em `vercel.json`), perto do banco: 3 a 5 vezes mais rápido que nos EUA.
- O banco é um **Postgres na Neon**, também em São Paulo. A integração Neon ↔ Vercel cria e mantém as variáveis `DATABASE_URL` (com pool) e `DATABASE_URL_UNPOOLED` (direta). Se a senha do banco for trocada, as variáveis se atualizam sozinhas; só é preciso um redeploy.
- **Migrations automáticas, só em produção.** O script `vercel-build` roda `prisma migrate deploy` (com a conexão direta) quando `VERCEL_ENV=production` e depois `next build`. Previews não alteram o banco.

## Variáveis na Vercel

Só os nomes; os valores ficam no painel da Vercel e nunca no repositório.

| Variável | Ambientes |
|---|---|
| `DATABASE_URL`, `DATABASE_URL_UNPOOLED` | Gerenciadas pela integração com a Neon |
| `BETTER_AUTH_SECRET` | Production e Preview |
| `BETTER_AUTH_URL` | Só Production (o Preview deduz a URL da requisição) |
| `FUNNEL_PUBLIC` | Production e Preview; exatamente `true`, minúsculo |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Para o lembrete diário |
| `CRON_SECRET` | Para o cron do lembrete |

> Mudou uma variável? Faça **Redeploy sem build cache**, senão o valor antigo continua.

## Cron do lembrete diário

`vercel.json` agenda `GET /api/cron/lembrete` às `0 22 * * *` (22h UTC = 19h em Brasília, que não tem horário de verão desde 2019). A Vercel envia `Authorization: Bearer $CRON_SECRET`. No plano gratuito o cron roda uma vez por dia e pode disparar a qualquer momento entre 19h00 e 19h59. Sem as chaves VAPID, a rota não faz nada.

## Depois do deploy

- Confira o site logado e como visitante.
- Para conferir o cartão de compartilhamento (Open Graph), cole o link num chat.
- O PWA exige HTTPS, que a Vercel já fornece.
