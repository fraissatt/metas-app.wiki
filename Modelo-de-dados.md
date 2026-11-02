# Modelo de dados

O schema fica em [`prisma/schema.prisma`](https://github.com/fraissatt/metas-app/blob/master/prisma/schema.prisma).

```
User ─┬─< Objective ─< WeeklyGoal ─< DailyTask
      ├─< WeekReview
      ├─< PushSubscription
      ├─< Session
      └─< Account
FunnelEvent   (anônimo, sem ligação com User)
RateLimit, Verification   (uso do Better Auth)
```

Tudo que pertence a uma pessoa é apagado em cascata junto com ela (é assim que a limpeza de visitantes funciona).

## Tabelas do app

| Tabela | Campos principais | Observações |
|---|---|---|
| `Objective` | `title`, `description`, `startDate`, `targetDate?`, `status`, `completedAt`, `userId` | `status`: `ACTIVE`, `COMPLETED` ou `ABANDONED`. |
| `WeeklyGoal` | `title`, `objectiveId`, `weekStart`, `weekEnd`, `status`, `recurring` | `recurring` faz a meta (com as tarefas) ser recriada a cada semana. Ganha um id novo toda semana. |
| `DailyTask` | `title`, `weeklyGoalId`, `date`, `completed`, `completedAt` | `date` é um dia em Brasília. |
| `WeekReview` | `userId`, `weekStart`, `reviewedAt` | Único por pessoa e semana; marca a semana como revisada. |
| `PushSubscription` | `endpoint` (único), `p256dh`, `auth`, `userId` | Uma por navegador. Removida quando o serviço de push responde 404/410. |
| `FunnelEvent` | `sessionId`, `type`, `step?`, `value?` | Eventos do quiz: `quiz_started`, `step_viewed`, `step_answered`, `result_viewed`, `plan_created`. Sem dado pessoal. |

## Tabelas do Better Auth

`user` (com `isAnonymous` e `lastSeenAt` para visitantes), `session`, `account`, `verification` e `rateLimit`.

## Estado derivado

Nada disso é gravado; tudo é calculado na leitura:

- **Meta cumprida:** todas as tarefas feitas.
- **Dia feito:** 60% ou mais das tarefas planejadas para o dia.
- **Efeito composto:** `1,01 ^ dias feitos` (`src/lib/day-dots.ts`).
- **Constância:** sequência de semanas cumpridas.

## Migrations

| Migration | O que fez |
|---|---|
| `20260730144618_init` | Objetivos, metas e tarefas |
| `20260820163412_weekly_goal_recurring` | Metas recorrentes |
| `20260824144542_objective_completed_at` | Data de conclusão do objetivo |
| `20261005203551_quiz_funnel_events` | Eventos do funil |
| `20261006005532_usuarios_login` | Usuários, sessões e dono dos dados |
| `20261008142425_rate_limit_banco` | Limite de tentativas no banco |
| `20261026060000_week_review` | Revisão da semana |
| `20261026150000_push_subscription` | Lembrete diário |

Em produção, as migrations rodam sozinhas no deploy (veja [[Deploy]]).
