# Roadmap

Ideias levantadas e ainda **sem decisão**. Nada aqui é promessa; quando algo for decidido, vira uma [issue](https://github.com/fraissatt/metas-app/issues) e entra no quadro do Projects.

## Funcionalidades

- **Recuperação de senha** e **login com Google** (hoje a conta é só e-mail e senha).
- **Objetivos em painéis**, como a tela Hoje (hoje Objetivos usa cartões planos).
- **Leitura mais leve do calendário**, agrupando por dia.
- **Horário do lembrete configurável** (hoje fixo às 19h por limite do cron gratuito da Vercel).
- **"60%" configurável** para o dia feito.

## Qualidade

- **Testes de ponta a ponta (Playwright) no CI.**
- Rodada de acabamento: foco e cliques rápidos nas setas do ano em "Seus pequenos passos", aviso quando falha carregar outro ano, "0 de 0" à meia-noite, e a tela Hoje lendo todo o histórico de tarefas.
- Pontos menores do fluxo "visitante vira conta", incluindo uma falha rara do banco no meio do cadastro.
- Acabamento da apresentação e do tour (rodapé dentro do `main`, título escondido repetido, atalho `Ctrl K`/`⌘K` e foco após "Ver tour").

## Descartado de propósito

- **Modo offline / cache de páginas:** mostraria metas desatualizadas e quebraria gravações (veja [[Decisões de UX e design]]).
- **Serviço de analytics externo:** o funil é próprio e anônimo.

## Feito recentemente

Revisão da semana, lembrete diário pelo PWA e imagem de compartilhamento (v1.11.0), entrada rápida de tarefas (v1.12.0) e cabeçalho na barra de título do app instalado (v1.13.0). Veja o [[Histórico de versões]].
