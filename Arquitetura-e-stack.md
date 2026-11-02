# Arquitetura e stack

## Stack

| Camada | Tecnologia |
|---|---|
| Framework | [Next.js](https://nextjs.org) 16 (App Router, Server Components e Server Actions) e React 19 |
| Linguagem | TypeScript, de ponta a ponta |
| Autenticação | [Better Auth](https://www.better-auth.com/) 1.7 (e-mail e senha + plugin `anonymous` para visitantes) |
| Banco | Postgres 16, acessado com [Prisma](https://www.prisma.io/) 6 |
| Estilo | [Tailwind CSS](https://tailwindcss.com/) 4 + [shadcn/ui](https://ui.shadcn.com/) sobre [Base UI](https://base-ui.com/) (não Radix) |
| Gráficos e animação | [Recharts](https://recharts.org/) e [Motion](https://motion.dev/) |
| Datas | `date-fns` + `@date-fns/tz`, fixo em `America/Sao_Paulo` |
| Notificações | `web-push` (VAPID) + um service worker mínimo |
| Testes | [Vitest](https://vitest.dev/) + Testing Library, contra Postgres real |
| Hospedagem | [Vercel](https://vercel.com/) (região São Paulo) + [Neon](https://neon.com/) (Postgres em São Paulo) |

> ⚠️ O Next.js deste projeto tem mudanças que quebram APIs antigas (por exemplo, o middleware se chama `proxy.ts`). Antes de mexer, leia o guia em `node_modules/next/dist/docs/`, como pede o `AGENTS.md`.

## Visão geral

Um app fullstack em TypeScript: o mesmo projeto Next.js tem o front-end e o back-end, com a fronteira entre eles garantida pelo framework (código de servidor nunca vai para o navegador).

```
Navegador                         Servidor (Vercel, Node)                  Banco
─────────────────────────         ──────────────────────────────           ─────────────
Componentes de cliente     ──▶    Server Actions                    ──▶    Postgres (Neon)
src/components ('use client')     src/lib/actions/*                         via Prisma
                                  · checam a sessão (requireUser)           prisma/schema.prisma
Páginas (Server Components)       · filtram toda consulta pelo dono         src/lib/db.ts
src/app/**/page.tsx       ◀──     · validam a entrada
```

## Pastas

| Pasta | Papel |
|---|---|
| `src/app` | Rotas (App Router). Páginas são Server Components que buscam dados no servidor. |
| `src/app/api/auth` | Rotas do Better Auth. |
| `src/app/api/cron/lembrete` | Rota chamada pelo cron da Vercel para o lembrete diário. |
| `src/components` | Componentes React; os interativos têm `'use client'` e recebem as Server Actions como funções. |
| `src/components/ui` | Componentes base (shadcn/ui sobre Base UI). |
| `src/lib/actions` | **A API do app**: Server Actions (objetivos, metas, tarefas, revisão, quiz, funil, lembretes, busca, tema…). |
| `src/lib/guest` | Visitantes: dados de demonstração, criação, limite por IP, limpeza e migração para conta. |
| `src/lib/quiz` | Definição do quiz e montagem do plano. |
| `src/lib/*.ts` | Regras puras, sem banco: datas, estatísticas, pontinhos do ano, revisão, lembrete, tema. |
| `prisma/` | `schema.prisma` e migrations. |
| `public/sw.js` | Service worker: só `push` e `notificationclick`, sem cache. |
| `docs/superpowers` | Specs e planos de cada funcionalidade. |

## Rotas principais

| Rota | Tela |
|---|---|
| `/` | Hoje (com sessão) ou página de apresentação (sem sessão) |
| `/objectives`, `/objectives/[id]`, `/objectives/new` | Objetivos, detalhe e criação |
| `/week` | Metas da semana |
| `/revisao` | Revisão da semana |
| `/quiz` | Quiz de onboarding |
| `/funil` | Painel do funil do quiz |
| `/entrar`, `/cadastro` | Login e cadastro |

## Segurança e isolamento

- **Sessão checada no servidor.** O `src/proxy.ts` só redireciona quem não tem cookie (é otimista). A checagem real é `requireUser()` em `src/lib/session.ts`, chamada em cada Server Action e página.
- **Isolamento por dono.** Toda consulta filtra pelo usuário. Um registro de outra pessoa se comporta como inexistente (`src/lib/owned.ts`), e cada módulo de dados tem testes garantindo isso.
- **Limite de tentativas** de login guardado no banco (tabela `rateLimit`), porque na Vercel cada instância tem sua própria memória.
- **Cron protegido** por `Authorization: Bearer $CRON_SECRET`.
- **Validação** de toda entrada das Server Actions (`src/lib/actions/validation.ts`).

## Datas: fuso fixo de Brasília

Toda data do app é um dia no horário de Brasília (`America/Sao_Paulo`), onde quer que o código rode. O servidor da Vercel fica em UTC e, sem isso, as tarefas mudavam de dia à noite. Um único módulo (`src/lib/dates.ts`) faz as contas de dia e semana, e um teste (`dates-guard.test.ts`) impede contas de data fora dele. Quem acessa de outro país vê o "hoje" de Brasília.

## Por que uma linguagem só

Os tipos gerados do banco (`Objective`, `DailyTask`) chegam até a tela sem duplicação, e um contrato quebrado entre front e back aparece na compilação. Um back-end separado (outra linguagem, API REST) faria sentido com vários clientes, como um app mobile nativo, ou com times separados.

Veja também: [[Modelo de dados]].
