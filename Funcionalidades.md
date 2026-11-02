# Funcionalidades

O Metas organiza o trabalho em **três níveis**:

1. **Objetivo**: algo maior, com data de início e uma data-alvo opcional (ex.: "Ler 4 livros em 4 meses").
2. **Meta semanal**: o que fazer nesta semana por aquele objetivo (ex.: "Ler 60 páginas").
3. **Tarefa diária**: o passo de um dia específico (ex.: "Ler 15 páginas na terça").

Uma meta está **cumprida** quando todas as suas tarefas estão feitas. Isso é calculado na leitura, não gravado.

## Página de apresentação (`/`, sem sessão)

Quem abre o site sem estar logado vê uma apresentação em três passos (Objetivo, Meta da semana, Tarefa do dia). Cada passo traz o próprio cartão, feito com os mesmos componentes do app e dados fictícios. Números, barras e anéis acompanham a rolagem, e as tarefas do cartão do Hoje são clicáveis (os dados ficam só na memória, com botão "Recomeçar"). No fim, três formas de entrar: **Entrar como visitante**, **Criar conta** e **Já tenho conta**. Quem já está logado vai direto para o Hoje.

## Contas e modo visitante

- **Conta normal:** e-mail e senha (Better Auth), telas `/entrar` e `/cadastro`. Cada pessoa só vê os próprios dados. Tentativas de login são limitadas (guardadas no banco).
- **Visitante:** "Entrar como visitante" cria uma conta temporária só daquela pessoa, com dados fictícios relativos à data de hoje. Ela é apagada após 24 h sem uso; há um teto de cerca de 200 visitantes e a criação é limitada por IP.
- **Visitante vira conta:** "Criar conta" (no aviso e no menu) leva ao cadastro sem desconectar. O cadastro novo leva os objetivos, metas e tarefas montados como visitante. Entrar numa conta que já existe descarta os dados de visitante, e a conta existente nunca é alterada.

## Tour de boas-vindas

Na primeira visita de quem tem sessão, um diálogo em cinco etapas (objetivos, metas semanais, tarefas diárias, busca e aparência) apresenta o app. Não abre durante o quiz. Lembra por cookie que já foi visto e pode ser reaberto no botão **"?"** do cabeçalho (no celular, em "Ver tour", no menu da conta).

![Tour de boas-vindas](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/tour.jpg)

## Quiz de onboarding (`/quiz`)

Cinco perguntas: **área, foco, prazo, dias da semana e maior obstáculo**, com perguntas que mudam conforme a resposta anterior. No fim, o app mostra um plano pronto (objetivo com data-meta, meta semanal recorrente e tarefas nos dias escolhidos) e cria tudo com o botão **"Criar meu plano"**, levando ao Hoje. Os planos vêm de modelos fixos, sem IA. O quiz abre sozinho no primeiro uso (app sem objetivos) e fica disponível na tela de Objetivos.

## Funil do quiz (`/funil`)

Cada passagem pelo quiz grava eventos **anônimos** (etapa vista, resposta, resultado, plano criado) numa tabela do próprio Postgres, sem serviço externo. A página mostra passagens, taxa de criação do plano, tempo mediano até o plano, quantas pessoas chegaram a cada etapa (com o maior abandono destacado), as respostas mais escolhidas e as últimas passagens. A variável `FUNNEL_PUBLIC` decide se o painel é público.

![Funil do quiz](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/funil.jpg)

## Tela Hoje

- As tarefas do dia agrupadas por meta, ao lado do **progresso da semana** (anel e uma barra por dia), cada assunto em um painel.
- Marcar uma tarefa atualiza a tela na hora, antes de o servidor responder.
- **Entrada rápida** (v1.12.0): um campo "O que você vai fazer hoje?" acima da lista. Enter cria a tarefa para hoje na meta escolhida da semana; o campo esvazia e continua focado. A meta padrão é a última escolhida neste navegador (na semana atual).
- Menu ⋯ em cada tarefa com **Editar** (na própria linha) e **Excluir** (com confirmação). O mesmo jeito de mexer em tarefas vale em todas as telas.

## Seus pequenos passos

No fim da tela Hoje:

- **Efeito composto:** cada dia feito soma 1% ao anterior (1,01ⁿ).
- **O ano em pontinhos**, um por dia, em três tons: nada feito, parte feita e **dia feito** (60% ou mais das tarefas planejadas para o dia, para que um imprevisto não apague o dia).
- Setas para anos anteriores e o botão **"Ver o mês"**, que abre o mês numa janela. A seção aparece também para quem ainda não tem nada feito, como convite.

![Seus pequenos passos](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/pequenos-passos.jpg)

## Metas recorrentes e retomada

Uma meta marcada como **"repete toda semana"** é recriada, com suas tarefas, a cada nova semana. Quem volta depois de dias fora vê o que foi planejado e repete a última semana com um clique.

## Revisão da semana (`/revisao`, v1.11.0)

Uma página curta para fechar a semana:

- **Resultado:** os sete dias da semana em pontinhos ("4 de 7 dias feitos"), as tarefas cumpridas comparadas com a semana anterior, quanto a semana somou ao efeito composto e uma **projeção de 3 meses** mantendo o mesmo ritmo.
- **Metas da semana:** cada meta com progresso e a escolha do que repetir. Metas avulsas vêm com "Repetir" marcado; recorrentes dizem "Volta sozinha"; metas já planejadas ou de objetivos concluídos aparecem como tal.
- Um botão que diz exatamente o que vai fazer ("Repetir 2 metas na próxima semana") marca a semana como revisada.
- Um convite aparece na tela Hoje no fim de semana e no começo da semana seguinte.

Números, não elogios: sem frases motivacionais.

## Objetivos e detalhe do objetivo

- **Dashboard de objetivos:** média de conclusão das últimas 8 semanas, barras por semana, sequência de semanas cumpridas e quanto do prazo já passou.
- **Detalhe do objetivo:** gráfico de conclusão por semana (Recharts), semana atual e futuras completas, e "Semanas anteriores" em linhas compactas (3 + "Ver mais N"), com as tarefas carregadas só ao abrir a linha.
- **Progresso acumulado:** um contador que só cresce (tarefas concluídas desde o início) e a constância medida em **semanas**, não em dias seguidos, para não punir quem perde um dia.

![Dashboard de objetivos](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/objetivos.jpg)

## Busca global (`Ctrl K` / `⌘K`)

Encontra objetivos e metas semanais, de qualquer semana, a partir de qualquer tela.

![Busca](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/busca.jpg)

## Aparência

- **Tema claro e escuro**, com visual sóbrio. Abre no escuro; a escolha fica num cookie e a página já sai renderizada com ela.
- **Fundo interativo:** Aurora (padrão, bem discreta), Grade de pontos ou Nenhum, desenhado em canvas.
- Tema e fundo ficam no **menu do usuário** (avatar com as iniciais), junto com o nome, o e-mail e Sair.

## Navegação flutuante ("ilha")

No computador, o cabeçalho é uma barra arredondada flutuante no topo; no celular, a barra de baixo (Hoje/Objetivos) flutua. As duas somem ao rolar para baixo e voltam ao rolar para cima, e não somem enquanto estão em uso (foco, menu ou busca abertos). Com movimento reduzido, não deslizam.

## App instalável (PWA)

- Manifest, ícones e atalhos (Hoje e Objetivos). Instala pelo Chrome/Edge (ícone na barra de endereço), Android (menu ⋮ → Instalar app) ou iPhone/iPad (Compartilhar → Adicionar à Tela de Início).
- **Não funciona offline, de propósito:** os dados ficam no Postgres, atrás de Server Actions, e páginas em cache mostrariam metas desatualizadas.
- **Barra de título do app instalado** (v1.13.0): no computador, em Chrome e Edge, o cabeçalho do Metas ocupa a barra de título da janela (`window-controls-overlay`). O espaço vazio arrasta a janela; nesse modo a barra não some ao rolar.
- **Lembrete diário** (v1.11.0): opção "Lembrete diário às 19h" no menu do usuário. Às 19h de Brasília, só nos dias que ainda não estão feitos, chega uma notificação como "Mais 1 tarefa e hoje vira seu 46º dia feito.". Vale por navegador. No iPhone exige o app instalado na tela de início.

![No celular](https://raw.githubusercontent.com/fraissatt/metas-app/master/docs/screenshots/mobile.png)

## Compartilhamento

O link do app vira um cartão (imagem Open Graph 1200×630 com título e descrição) no WhatsApp, LinkedIn e Slack.
