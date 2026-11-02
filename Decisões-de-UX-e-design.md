# Decisões de UX e design

Por que o Metas tem a cara e o comportamento que tem. O raciocínio completo de cada funcionalidade está nas [specs](https://github.com/fraissatt/metas-app/tree/master/docs/superpowers/specs).

## Princípios de produto

- **Pequenos passos, sem culpa.** "Dia feito" é 60% das tarefas do dia, para que um imprevisto não apague o dia. A constância é medida em semanas, não em dias seguidos. O lembrete só aparece quando ainda dá para fazer o dia, e nunca diz "você perdeu".
- **Números, não elogios.** A revisão da semana e o efeito composto mostram resultados reais (dias feitos, tarefas, 1% por dia, projeção) em vez de frases motivacionais.
- **Um jeito só de fazer cada coisa.** Tarefas se criam, editam e excluem da mesma forma em todas as telas (lista, "+ Nova tarefa", menu ⋯).
- **Estado derivado.** Meta cumprida e dia feito são calculados, nunca gravados, para não ficarem desatualizados.
- **Peso de carregamento importa.** Semanas anteriores de um objetivo carregam as tarefas só quando a linha é aberta.

## Visual sóbrio (v1.10.0)

O app parecia "feito por IA": muito brilho e cartões soltos. A resposta foi um visual calmo nos dois temas:

- **Escuro:** verde sóbrio (a partir de `#7fd18f`) como único destaque.
- **Claro:** fundo cinza frio leve, cartões brancos planos com borda fina, azul `#2563c9`, sombras quase imperceptíveis e sem gradiente.
- **Nos dois:** sem brilho/neon, sem barra colorida na lateral das metas, selo "feito" suave, contador sem moldura. A cor de destaque aparece só no que importa (dia feito, tarefa marcada, barras).
- **Painéis em vez de cartões soltos:** na tela Hoje, as metas do dia, o progresso da semana e "Seus pequenos passos" são painéis únicos, com linhas separadas por um fio. Objetivos segue em cartões, mais planos.
- A página de apresentação manteve, no tema claro, o visual anterior (azul gelo vivo e selos com brilho), por escolha.

## Temas e fundo

- Abre no **escuro**; a escolha fica num **cookie** e a página já sai do servidor com o tema certo (sem piscar). A cor da barra do navegador (`theme-color`) vem da mesma paleta.
- **Cores só por tokens:** um teste reprova cor fixa nos componentes, e outros garantem contraste **WCAG AA** nas duas paletas.
- **Fundo interativo** em canvas: Aurora (padrão, bem fraca), Grade de pontos ou Nenhum.

## Navegação

- **Ilha flutuante:** no computador, cabeçalho em barra arredondada no topo; no celular, barra de baixo solta das bordas. Some ao rolar para baixo (mais de ~80 px) e volta ao rolar para cima; não some com foco, busca ou menu abertos; escondida não recebe foco; com movimento reduzido, não desliza.
- **Menu do usuário** único: avatar com iniciais abre nome, e-mail, Tema, Fundo, Lembrete e Sair.
- **App instalado no computador:** o cabeçalho ocupa a barra de título da janela, numa faixa só.

## Apresentação e primeiros passos

- A página inicial usa **demo interativa com os componentes reais**, não prints (prints pareciam amadores). Cada passo tem o próprio cartão no fluxo normal da página; só o conteúdo anima com a rolagem.
- O **quiz** monta um plano de modelos fixos, sem IA: previsível e rápido.
- O **tour** tem cinco etapas e não interrompe o quiz.

## Acessibilidade e acabamento

- Diretrizes de interface da Vercel (web-interface-guidelines) como base de acabamento.
- Link "Pular para o conteúdo", ARIA, gráficos com tooltip acessível por foco, animações que respeitam `prefers-reduced-motion`.

## PWA sem offline

O app é instalável mas **não guarda páginas em cache**: os dados vivem no Postgres, atrás de Server Actions, e um cache mostraria metas velhas e quebraria gravações. O service worker existe só para as notificações do lembrete.

## Analytics próprio

O funil é medido numa tabela de eventos do próprio Postgres, com um identificador anônimo por passagem e nenhum dado pessoal. Os eventos vão em segundo plano, são validados no servidor, e uma falha na medição nunca trava o quiz.

## Como as decisões são tomadas

Antes de aplicar qualquer mudança visual, o dono do projeto vê uma prévia ou protótipo publicado. Depois do desenho aprovado vêm a spec, o plano e a implementação, com uma revisão independente no fim.
