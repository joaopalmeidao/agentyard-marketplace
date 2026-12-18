# Changelog

## 1.21.0
- **Agentes de cada projeto no mapa**: cada vila ganha uma faixa **Agentes** com um bonequinho por agente aberto
  (a camisa na cor do estado), a worktree onde está, o que faz agora (o pedido de quem espera você, a última
  ferramenta de quem trabalha) e há quanto tempo; clicar leva ao terminal dele. No topo do mapa, o resumo
  "Agentes: 2 trabalhando · 2 esperando você" vira filtro ao clicar (só os projetos com agentes). O card da
  worktree lista cada agente com a tarefa e um botão para ir até ele. Mostra os agentes abertos nesta janela.
- **Botões das views laterais abrem o painel do AgentYard na aba certa**: o do mapa na view Projetos
  (`worktreeGraph.projects.openMap`) abre a aba **Projetos**, e o de servidores nas views Komodo e SSH
  (`worktreeGraph.openServers`) abre a aba **Servidores**, em vez de páginas separadas.

## 1.20.0
- **Skills no card do pátio dos agentes**: o card de cada worktree ganha a linha **Skills**, com o total e o resumo
  (do projeto, do usuário, de plugins, subagentes). Clicar abre a lista: as skills do projeto lidas da própria
  worktree (★ = só esta worktree tem), os subagentes com as skills que cada um carrega (⚠ quando uma não existe), e
  as do usuário e dos plugins. Clicar numa skill abre o preview; clicar num subagente abre a lista para marcar e
  desmarcar as skills dele.

## 1.19.0
- **Card ao clicar no mapa dos projetos**: clicar numa casa abre um card da worktree (agentes trabalhando, esperando
  você com o pedido, pronta para revisar) com os botões **Responder o agente** / **Ir para o agente**, **Abrir em
  nova janela**, **Terminal** e **Abrir página do projeto**. Clicar na vila abre o card do projeto, com as worktrees
  que pedem atenção; duplo clique abre o projeto direto. Esc ou clique na grama fecha.
- **Busca no mapa dos projetos**: campo para pesquisar por projeto, branch ou worktree (mostra "1 de 3"); as casas
  que batem ficam destacadas e as outras apagadas. `/` foca a busca, Esc limpa, Enter com um resultado abre o card.
- **Mapa mais vivo**: as vilas caem no lugar ao abrir, janelas tremulam onde um agente trabalha, moradores andam na
  frente das casas (um por agente), árvores balançam, nuvens passam pela grama, a placa da vila que espera você
  balança e a bandeira de "pronto" brilha. Tudo para com `worktreeGraph.animations` em `off`.
- **Projetos é a primeira aba** do painel do AgentYard: o mapa dos projetos vem antes de Worktrees e Histórico
  (e antes de "Worktrees e histórico" nos layouts lado a lado e empilhado).

## 1.18.0
- **Skills de cada agente**: na view "Claude: configuração", cada subagente do grupo Agentes abre e mostra as skills
  que ele carrega ao começar (campo `skills:` do frontmatter), com quantas tem na descrição. O botão de lâmpada (ou
  "Skills do agente…" no menu do item) abre uma lista com todas as skills disponíveis (usuário, projeto e plugins
  ativos) para marcar e desmarcar de uma vez; o X numa skill tira ela do agente. Skill que não existe mais aparece com
  aviso, e skill do projeto num agente do usuário avisa "só neste projeto".

## 1.17.0
- **Aba Projetos no painel do AgentYard**: o mapa dos projetos (as vilas em pixel art) agora vive também numa aba do
  painel, ao lado de Atividade e PRs. A vila do projeto aberto ganha "você está aqui" (clicar nela volta para as
  worktrees), e clicar em outra abre a página daquele projeto. O botão da aba mostra quantos agentes esperam você
  (ou quantas worktrees estão prontas para revisar) **nos outros projetos**, sem precisar abrir o mapa.
  `worktreeGraph.projects.openMap` continua abrindo o mapa numa aba própria.
- **Painel abre na hora**: ao abrir a página de um projeto (pela view Projetos ou pelo mapa), o painel aparece no
  mesmo instante com uma tela de carregamento animada ("Abrindo o projeto…", "Lendo worktrees e branches…") enquanto
  o git lê o repositório; antes nada acontecia até a troca de projeto terminar e parecia travado. Se a pasta não
  abre, a tela mostra o erro em vez de ficar girando.
- **Worktrees antes do histórico**: as worktrees aparecem assim que são lidas; a aba Histórico mostra "Lendo o
  histórico…" (com um botão para ver as worktrees enquanto isso) até os commits chegarem.

## 1.16.2
- **Troca de projeto sem esperar o "Detalhando worktrees"**: o `git status` de cada worktree agora fica salvo por
  repositório, junto com as comparações com a base. Ao voltar para um projeto (ou reabrir a janela), as worktrees
  aparecem na hora com o último status conhecido, e os vencidos são relidos em segundo plano, sem a barra de progresso.
- **Animação no "Detalhando worktrees: X de Y"**: enquanto detalha, a barra ganha listras andando e um brilho
  varrendo, com uma lupa procurando e reticências no texto (em degraus no tema pixel art). Para com
  `worktreeGraph.animations` em `off` ou com "reduzir movimento".

## 1.16.1
- **Histórico em Metrô sem texto**: no tema pixel art, as linhas do histórico apareciam vazias (só os trilhos e
  as estações), com as mensagens, datas e autores empurrados para baixo do desenho do metrô. Era o estilo das
  cenas da aba **Atividade** pegando o metrô; agora o desenho volta a ficar por baixo das linhas.

## 1.16.0
- **Tema único: pixel art ou simples**: a nova configuração `worktreeGraph.theme` (`pixel`, o padrão, ou
  `simple`) troca o visual de todos os painéis de uma vez, e o botão **Pixel art | Simples** na barra do painel
  do projeto (ou o comando **AgentYard: Trocar tema (pixel art / simples)**) alterna entre os dois. No pixel art
  ficam o painel inteiro na paleta noturna, o Pátio, a Rua dos ambientes, o Metrô do histórico, o quadro de
  missões e o correio em **Issues e MRs**, o cabo de guerra em **Sobreposição de arquivos** e as moedas em
  **Uso do Claude**; no simples, o visual do tema do VS Code com cards, a faixa simples, o grafo, listas e
  tabelas. Os botões separados **Pátio | Cards**, **Rua | Simples**, **Metrô | Grafo**, **Quadro | Lista**,
  **Cabo | Lista** e **Moedas | Tabela** saíram.
## 1.15.0
- **Atividade e Linha do tempo como abas do painel**: o painel do grafo ganha as abas **Atividade** e
  **Linha do tempo**, ao lado de **Histórico**, com o mesmo canteiro de obras e a mesma estrada dos painéis
  próprios (período, dias, filtro de branches, ↻, links e o efeito de commit e de merge novo). A Atividade
  se atualiza a cada minuto com a aba à vista; a Linha do tempo, quando o repositório muda. Os botões
  **Atividade**, **Linha do tempo** e **PRs** saíram da barra do topo; os comandos **Atividade** e
  **Linha do tempo** continuam abrindo os painéis próprios.

## 1.14.0
- **Aba PRs/MRs em pixel art (protótipo)**: com um remoto do GitHub/GitLab reconhecido, o painel do grafo
  ganha a aba **PRs** (ou **MRs**) ao lado de **Sessões Claude**. Cada PR/MR das branches locais é uma mesa
  num salão de revisão, separado em **Precisa de mudanças** (mudanças pedidas ou CI quebrado), **Em
  revisão**, **Aprovados** e **Rascunhos**; o agente aparece sentado quando a worktree da branch tem
  terminal aberto. Clicar numa mesa abre a ficha num balão, como no Pátio: aprovações e commits à frente e
  atrás da base em barras, origem → destino, CI, último commit, quem revisou, e os botões **Abrir no
  navegador**, **Ver na lista de PRs** e **Abrir** a worktree.

## 1.13.0
- **Painel do projeto inteiro em pixel art**: com **Em destaque** em **Pátio**, a barra do topo, as abas, os
  botões, os chips, os títulos das seções, as tabelas, o histórico, os campos e os menus entram no mesmo mundo
  do pátio, da rua, do metrô e do porto: paleta noturna em qualquer tema, bordas de pixel sem cantos
  arredondados, botões com bisel que afundam ao clicar (verde é a ação principal, terracota é falar com o
  Claude) e a fonte pixel Silkscreen em títulos, abas e botões, com commits, caminhos e mensagens em fonte mono.
  O histórico vira um painel de partidas, com o horário em amarelo. Ao lado das abas, plaquinhas contam quantas
  worktrees estão trabalhando, esperando você, prontas para revisão e com CI falhando. **Cards** volta para o
  visual do tema do VS Code no painel todo.

## 1.12.0
- **Sala de controle do Komodo**: na aba/painel **Servidores**, abaixo do porto do Komodo, cada Action,
  Procedure e Build vira um console em pixel art (botão vermelho para action, alavanca para procedure,
  bigorna para build), com visor e luz pelo estado. Clicar abre o card com a última e a próxima execução,
  as execuções recentes e os botões **Executar**, **Executar com argumentos…** (actions), **Ações…** e
  **Abrir no Komodo**; o clique direito abre as ações num QuickPick. Enquanto roda, o comando do console
  se mexe e aparece o selo "rodando"; ao terminar, comemora (ou solta fumaça na falha). As execuções
  seguem `worktreeGraph.komodo.confirm`, como na árvore. A Portaria agora fica só com as outras execuções.

## 1.11.0
- **Atividade em pixel art**: o gráfico "Por hora" do painel **Atividade** vira um canteiro de obras.
  Cada hora é um prédio, com a altura pelos tokens, bandeiras pelos commits e a cor da worktree que mais
  gastou naquela hora (a mesma da casinha nas tabelas). Na hora atual há um guindaste e o robô do Claude
  construindo, o sol anda com o relógio e as horas que faltam são lotes vazios. "Ontem" e "7 dias" são
  cenas noturnas, e um dia sem nada ganha uma placa. Os números do topo ganham desenhos (papel, caixa,
  robô, moedas). Nas tabelas, as linhas aparecem como barra de tijolos +/−, o custo como pilha de moedas,
  os PRs abertos como cartas e os pipelines com falha como chaminé soltando fumaça. "Calculando…" mostra
  o robô carregando blocos, e um período vazio mostra o terreno com a placa. Em **Hoje**, o painel se
  atualiza sozinho a cada minuto enquanto está à vista, e um commit novo sobe como papel sobre o prédio
  da hora.
- **Linha do tempo em pixel art**: em **Linha do tempo das branches**, cada branch é uma estrada que
  nasce numa bandeirinha. Os commits são caixas na pista, o PR/MR aberto é uma caixa de correio (cinza
  em rascunho, com ✓ piscando quando aprovado) e o merge é uma bandeira quadriculada. Uma worktree ativa
  tem um caminhão rodando na linha de HOJE; branch sem worktree e sem merge termina em cones. Fins de
  semana aparecem como grama mais escura e as datas viram placas de beira de estrada. O painel se
  redesenha quando o repositório muda, e um merge novo chega na bandeira com confete. Filtro, períodos,
  ↻ e clique continuam iguais. As duas cenas seguem `worktreeGraph.animations`.
## 1.10.1
- **Sessões Claude com a ficha do Pátio**: clicar numa mesa da aba **Sessões Claude** abre a ficha da sessão
  num balão colado à mesa, igual à do Pátio: o retrato é a mesa animada, os tokens e as tarefas pendentes
  viram barras, o último pedido fica numa linha e a última resposta do Claude vira caixa de diálogo de RPG,
  com **Retomar**/**Mostrar terminal**. Clicar na mesma mesa, fora do balão, no × ou apertar Esc fecha.

## 1.10.0
- **Sessões Claude como aba do painel (protótipo)**: ao lado de **Servidores**, a aba **Sessões Claude**
  mostra as 24 sessões mais recentes do repositório como mesas num escritório em pixel art. Sessão aberta
  num terminal tem o agente sentado, animado pelo estado (trabalhando, esperando você, parado); sessão
  encerrada é a mesa vazia, com balão se parou no meio ou deu erro. Clicar numa mesa mostra o card com o
  título, a branch, os tokens, o último pedido e a última resposta, e o botão Retomar/Mostrar terminal.

## 1.9.0
- **Ficha em pixel art num balão ao lado da mesa, no Pátio**: em **Em destaque › Pátio**, clicar numa mesa
  abre a ficha da worktree num balão colado à mesa (à direita se couber, senão à esquerda, senão embaixo),
  como o card do painel Servidores. O retrato é a própria mesa animada; os commits atrás e à frente da base
  viram barras de 8 pixels, e os arquivos não commitados viram espaços de inventário (clique para ver os
  arquivos). A última mensagem do Claude aparece como caixa de diálogo de RPG, com **recapitular**. Os
  outros chips (PR/MR, CI, remoto, sync, sobreposição…), as ações, o **⋯**, arrastar para mesclar e os
  efeitos continuam os do card. Clicar na mesma mesa, fora do balão, no × ou apertar Esc fecha. O modo
  **Cards** continua como antes.

## 1.8.0
- **Servidores como aba do painel**: o painel do grafo ganha a aba **Servidores** ao lado de
  **Worktrees** e **Histórico**, com o mesmo porto de containers e o mesmo card ao clicar do painel
  Servidores. Nos layouts lado a lado e empilhado, as abas viram **Worktrees e histórico** | **Servidores**.
  O Komodo só é consultado enquanto a aba está à vista. O botão do painel Servidores nas views Komodo e
  SSH continua abrindo o painel separado.

## 1.7.0
- **Card ao clicar no painel Servidores**: clicar num rack, numa pilha de containers ou num host SSH
  do porto abre um card ao lado do item, no lugar da lista de ações. No servidor: estado, região, versão
  do Periphery e endereço, barras de CPU, RAM e de cada disco, load, sistema (SO, kernel, CPU e núcleos),
  as stacks e deployments dele e as últimas execuções; fora do ar, o erro do Periphery. Na stack: um
  serviço por linha com imagem, status do container e "atualização disponível", e o hash no ar contra o
  do repositório. No host SSH: destino, porta, origem e chave, ligado ao servidor do Komodo de mesmo
  endereço (e o servidor ganha o botão **>_ SSH**). Os detalhes renovam a cada 10 s enquanto o card está
  aberto. Os botões do rodapé fazem deploy, reiniciam, abrem log, estatísticas e o Komodo; **Ações…** e o
  clique direito no item abrem a lista completa de antes. Esc ou clicar fora fecha.

## 1.6.0
- **Animações ligadas por padrão**: `worktreeGraph.animations` passa a vir em `on`, então o pátio, a rua e os
  efeitos animam mesmo com "reduzir movimento" do sistema (no Windows, "Mostrar animações no Windows"
  desligado). Quem prefere seguir o sistema escolhe `system`; `off` desliga tudo.
- **Histórico como metrô em pixel art**: o **Histórico** abre na visão **Metrô**: cada branch é uma linha
  da cor da raia num túnel noturno, cada commit é uma estação (um quadrado claro com borda), o merge é
  uma baldeação, uma estação larga em que a linha entra na outra numa diagonal de pixels, e o commit
  HEAD é a estação amarela com bandeira. Alterações não commitadas aparecem como uma estação em obra, e
  um trem anda na linha da worktree desta janela até parar sob a estação dela. Quando o histórico muda,
  a estação de um commit novo acende, num merge novo o trem troca de linha e, num push, uma bandeira
  sobe na estação para onde a branch remota foi. Clique, menu de contexto, arrastar commit para
  cherry-pick, filtros Tudo/CI, seletor de branches e etiquetas continuam iguais. **Metrô | Grafo**
  volta para o grafo de antes (a escolha fica salva). Com 400 commits só o trem e as estações novas
  animam.
- **Fábrica de pipelines em pixel art**: painel novo **Pipelines**, aberto pelo foguete no título da view
  **Issues, pipelines e PRs** (e na seção Pipelines). O último pipeline de cada branch é uma linha de
  fábrica: a caixa do commit entra pelo funil e anda na esteira, e cada job é uma máquina (com muitos
  jobs e etapas, uma por etapa; sem jobs, uma só com o estado do pipeline). A luz da máquina é o estado:
  verde passou, amarela piscando rodando (a engrenagem gira e a prensa bate), vermelha com fumaça e
  faíscas falhou, cinza na fila ou cancelado. Clicar na máquina abre o job no navegador; a máquina
  quebrada tem **✦ corrigir**, que manda o log da falha ao agente (a mesma ação de sempre), e o
  cabeçalho tem Log e Refazer os que falharam. O painel se atualiza sozinho enquanto houver pipeline
  rodando e anima o que mudou: a esteira trava com uma placa de pare quando o pipeline falha, solta
  fogos quando passa e uma caixa nova cai no funil quando começa um pipeline. Segue
  `worktreeGraph.animations`.
- **Issues e MRs viram quadro de missões e correio em pixel art**: o painel **Issues e MRs** abre na
  visão **Quadro**. Cada issue é um cartaz num quadro de cortiça, com o número e o título; a cor do
  alfinete vem da label principal e a faixa no pé, da prioridade. **Começar com o Claude** tira o cartaz
  do quadro e o leva para **Em andamento**, com a branch e o agente; issue fechada ganha o carimbo de
  missão concluída. Os PRs/MRs são envelopes numa mesa: o carimbo é a revisão (aprovado verde, mudanças
  pedidas vermelho, comentado amarelo), rascunho é envelope aberto com a carta para fora, conversas
  abertas viram um bilhete preso, e o PR mesclado vira caixa em **Despachado para a base**. Cartaz e
  envelope com comentário novo (GitHub e GitLab) tremem e mostram +N, e a bandeira da caixa de correio
  sobe; abrir o item marca os comentários como vistos. Busca, filtros salvos, provedores e todas as ações
  continuam iguais (clicar no cartaz ou envelope abre o detalhe, como a linha da tabela), e **Quadro |
  Lista** volta para a tabela (a escolha fica salva).
- **Animações no quadro e no correio**, pela diferença entre uma atualização e a anterior: issue nova é
  pregada no quadro, começada sai voando, fechada leva o carimbo; a revisão que chega bate o carimbo no
  envelope, o PR aberto entra na caixa de correio, o mesclado segue de caixa para a base e comentário
  novo levanta a bandeira. Seguem `worktreeGraph.animations` (com "nunca" ou "reduzir movimento", nada
  anima).
- **Moedas e medidor de combustível no "Uso do Claude"**: a nova seção **Moedas por worktree** mostra
  cada worktree com sessões do Claude Code como uma pilha de moedas em pixel art, mais alta quanto mais
  tokens, com o custo (≈US$) em cima. Embaixo, um medidor de combustível mostra o que sobra do
  orçamento por worktree (`worktreeGraph.budget.perWorktreeTokens`/`perWorktreeUsd`): a faixa vermelha
  pisca nos últimos 20% e o ponteiro cai abaixo do E, com "tanque vazio", quando estoura. Quando chega
  resposta nova, uma moeda cai na pilha com os tokens a mais; ao cruzar 80% salta um "!" e ao passar de
  100% o medidor pisca em vermelho e solta fumaça. **Moedas | Tabela** troca para uma tabela com os
  mesmos números (a escolha fica salva); o resto do painel continua igual. Segue
  `worktreeGraph.animations`.
- **Agendamentos como quartos em pixel art**: o botão de relógio no título da view **Agendamentos**
  (comando "Abrir quarto dos agendamentos") abre um painel em que cada agendamento é um quarto: o agente
  dorme numa cama com "z" subindo, um despertador na parede marca a próxima execução (ponteiros e texto,
  como "amanhã 09:00") e, se for recorrente, um calendário mostra os dias da semana em que roda; "uma
  vez" vira um bilhete. Pausado, a luz do quarto apaga. Um alvo por padrão (ex.: `ai/*`) vira camas em
  fila, uma por worktree, cada uma com o resultado da última execução. Cada cama tem os botões de
  sempre (Rodar agora, Pausar/Retomar, Editar, Excluir), e o rodapé traz o "quando" e o Histórico.
- **Despertador quando a execução acontece**: quando um agendamento começa a rodar (pelo horário ou pelo
  botão), o despertador toca e o agente levanta e sai andando; ao terminar, a cama
  mostra ✓ com confete, ✗ com fumaça se deu erro, ou "pulado". Segue `worktreeGraph.animations`.
- **Painel Servidores, um porto de containers em pixel art**: o botão novo no título das views **Komodo**
  e **SSH** abre o painel. Cada servidor do Komodo é um rack num cais, com as luzes conforme o estado e
  barras de CPU e memória quando o Komodo informa. Ao lado do rack, cada stack ou deployment é uma
  pilha de containers coloridos, um por serviço. Quando há deploy, build ou pull em andamento, um
  guindaste trabalha sobre o alvo; builds e procedures, que não têm servidor, ficam na portaria. Os hosts
  SSH aparecem como racks simples. Clicar num rack, numa pilha ou num host abre as mesmas ações das
  árvores, e as execuções passam pela confirmação de `worktreeGraph.komodo.confirm`. O painel anima o que
  mudou entre uma atualização e a seguinte, venha do painel, da árvore ou de um agente: no deploy, o
  guindaste empilha o container; no reinício, as luzes apagam e acendem; o servidor que cai solta
  fumaça; e o servidor que volta solta faíscas verdes. Segue `worktreeGraph.animations`.
- **Sobreposição de arquivos como cabo de guerra em pixel art**: no painel **Sobreposição de arquivos**,
  cada par de worktrees com arquivos em comum vira dois agentes (com a cor da roupa do agente de cada
  worktree) puxando uma corda, com uma folha pendurada por arquivo em comum (até 5, depois "+N"). Um
  arquivo reservado com `claim_files` ganha um cadeado e o agente do outro lado solta a corda. As
  animações vêm da diferença entre uma atualização e outra: um par novo aparece com "!" piscando, um
  commit de um dos lados dá um tranco na corda para o lado dele, e quando a sobreposição acaba os dois
  soltam a corda. A lista de arquivos e as ações continuam embaixo de cada par; **Cabo | Lista** volta
  para a lista de antes (a escolha fica salva). Segue `worktreeGraph.animations`.
- **Mapa dos projetos em pixel art**: novo botão no título da view **Projetos** (comando **Abrir mapa dos
  projetos**) abre um mapa de grama em que cada projeto da lista (com o mesmo filtro e ordem da view) é
  uma vila com o nome numa placa e uma casa por worktree. A chaminé solta fumaça onde há agente
  trabalhando, uma placa com "!" pisca onde um agente espera você e uma bandeira verde fica onde algo está
  pronto para revisar; a placa da vila mostra as contagens e acende um lampião enquanto alguém espera.
  Clicar na vila abre a página do projeto. Quando um agente pede permissão em qualquer projeto, a vila
  acende um sinal com "!"; quando termina, a bandeira sobe com confete. Segue `worktreeGraph.animations`.

## 1.5.0
- **Fluxo de ambientes como rua em pixel art**: a faixa do **Fluxo de ambientes** abre na visão
  **Rua**: cada ambiente é um prédio, mais alto a cada etapa, e produção é uma torre com bandeira. Entre
  eles, um caminhão leva caixas quando há commits a promover (o semáforo pisca), a estrada fica vazia
  com sinal verde quando está em dia, uma van volta na contramão quando há hotfix só no ambiente
  seguinte e uma cancela fecha a estrada se a branch não existe. A luz no teto de cada prédio é o
  pipeline da branch: amarela piscando rodando, verde passou, vermelha com fumaça falhou. Os chips e
  botões (Promover, Trazer de volta, mapa de promoção) continuam embaixo de cada trecho; **Rua |
  Simples** volta para a faixa de antes (a escolha fica salva).
- **Animações quando as coisas acontecem**: o painel compara cada atualização com a anterior e anima o
  que mudou, seja pelo painel, pelo terminal ou pelo agente. No pátio, o agente entra andando quando
  abre e sai quando fecha, um "!" salta quando ele pede permissão e sai confete quando termina; um
  commit vira uma folha com "+N commit"; no push a caixa sobe para a nuvem, no pull ela desce; ao
  mesclar na base a caixa sai da mesa e chega no servidor da principal; um conflito novo pisca em
  vermelho. Na rua dos ambientes, promover manda o caminhão pela estrada e o prédio seguinte recebe as
  caixas; commits novos a promover caem na estrada; trazer um hotfix de volta manda a van na contramão;
  CI que passa solta fogos, e CI que falha solta fumaça. Os efeitos aparecem também nos cards.
- **Configuração `worktreeGraph.animations`**: `system` (padrão) segue o "reduzir movimento" do sistema
  (no Windows, "Mostrar animações no Windows" desligado para tudo), `on` anima sempre e `off` nunca.

## 1.4.0
- **Em destaque como pátio de agentes em pixel art**: a seção **Em destaque** do painel abre num
  **Pátio**, em que cada worktree é uma mesa com o agente animado conforme o estado: digitando
  (trabalhando), acenando com "!" (esperando você), comemorando (pronta para revisão), tremendo com um
  raio (conflito com a base), com ✗ (CI falhou), parado, ou a mesa vazia sem agente; a principal é um
  servidor. Clicar numa mesa mostra o card dela ao lado, com os chips e ações de sempre; o botão direito
  abre o mesmo menu, e arrastar uma mesa sobre outra mescla. Com a sincronização automática ligada, um
  robô atravessa o pátio levando a base às worktrees. O botão **Pátio | Cards** volta para os cards (a
  escolha fica salva), e as animações param com "reduzir movimento" do sistema.

## 1.3.0
- **Várias páginas de projeto abertas ao mesmo tempo**: "Abrir grafo do projeto" num projeto diferente
  abre uma aba nova (`AgentYard · <projeto>`) em vez de reaproveitar a única que havia; dá para deixar
  as de projetos diferentes lado a lado. Ao focar a aba de um projeto, ele vira o ativo da janela (a
  árvore e as ações seguem junto); as outras abas continuam mostrando o último estado delas.

## 1.2.0
- **Confirmação antes de toda execução no Komodo**: deploy, reiniciar, iniciar, pull de stack, rodar
  action, procedure, build, repo etc. pela interface agora perguntam antes, mostrando a operação e os
  parâmetros. A configuração nova `worktreeGraph.komodo.confirm` escolhe `always` (padrão),
  `destructive` (só o que para ou remove algo, como antes) ou `never`; substitui
  `worktreeGraph.komodo.confirmDestructive` (quem a tinha desligado continua sem perguntas).

## 1.1.2
- **Filtro "Não mescladas" removido do histórico**: o grafo abre em **Tudo**; quem tinha "Não
  mescladas" salvo passa a ver **Tudo**. As etiquetas e contagens de branches pendentes continuam.

## 1.1.1
- **`create_worktree` do MCP em projetos que não são o ativo**: um agente trabalhando num projeto da
  lista de Projetos cria worktrees (e abre agentes com `task`) nele sem você trocar o projeto ativo da
  janela. O argumento novo `project` (nome da pasta ou caminho) cria a worktree em outro projeto da
  lista; sem ele, vale o projeto da pasta do agente.

## 1.1.0
- **Publicada pelo publisher AgentYard** com o nome **AgentYard - Parallel AI Agents** (ID
  `AgentYard.worktree-graph`). Quem tinha a extensão do publisher antigo precisa instalar esta.
- **Sessões de outros repositórios na view de sessões do Claude**: as conversas que rodaram fora do
  repositório aberto ficam no nó **Outros repositórios**, com um grupo por repositório (o mais recente
  primeiro), descoberto pela pasta de cada sessão: uma worktree conta como o repositório principal dela,
  e uma worktree já removida entra no repositório das worktrees vizinhas. O que não é repositório fica
  em **Outras pastas**. Conversas de worktrees removidas deste repositório que não foram arquivadas
  aparecem como **<repo> (worktrees removidas)**. Nessas sessões, os commits (⎇) e o PR não são mais
  procurados numa branch de mesmo nome do repositório aberto.

## 0.18.5
- **`worktreeGraph.worktreeRoot` com uma subpasta por projeto**: com a pasta configurada (ex.:
  `G:\worktrees`), as worktrees novas vão para `G:\worktrees\<repo>\<branch>`, sem misturar as branches
  de repositórios diferentes. Serve para criar todas as worktrees num SSD quando o repositório está num
  HD lento, onde o checkout de uma worktree nova pode levar minutos.

## 0.18.4
- **Sessões arquivadas nos grupos por data e por status**: na view de sessões do Claude, as conversas
  de worktrees removidas aparecem nos mesmos grupos que as outras (Hoje, Ontem, Esta semana…; no
  agrupamento por status, em Concluídas), com o ícone de arquivo e "arquivada" na descrição. Abrir,
  retomar (recria a worktree se a branch existe) e apagar continuam iguais. O nó **Arquivadas**, com
  um grupo por worktree removida, fica no agrupamento por worktree. A cópia original da conversa não
  aparece mais repetida em **Outras pastas**.
- **Correção: erro ao listar os containers de um servidor no Komodo**: servidores anteriores ao 2.3
  que respondiam ao `ListContainers` com erro 500 (em vez de 400/404) não caíam para o
  `ListDockerContainers`. Agora qualquer recusa tenta o outro nome, o que funcionar fica guardado
  para as próximas, e, se os dois falham, a mensagem é a do primeiro (não mais o "unknown variant" do
  nome antigo). Servidor desativado ou fora do ar (`NotOk`) mostra um aviso em vez de chamar a API.

## 0.18.3
- **Correção: git e antivírus comendo CPU com muitas sessões arquivadas**: a seção de sessões
  arquivadas da view do Claude conferia cada grupo com um `merge-base --is-ancestor` (mais um
  `rev-parse` e uma leitura das refs por grupo), todos em paralelo e de novo a cada atualização da
  árvore. Com dezenas de grupos, eram dezenas de `git.exe` ao mesmo tempo, e o Windows Defender
  verificando cada um. Agora a situação de todos os grupos sai de uma leitura das refs e de 2 chamadas
  ao git (por 200 commits), e o resultado fica guardado enquanto a base não muda.

## 0.18.2
- **Correção: terminais trocando sozinhos e com o nome errado**: para atualizar o nome dos terminais
  do Claude (`worktreeGraph.agentTerminalName`), a extensão trazia cada terminal para frente e depois
  voltava ao anterior, a cada mudança de estado. Por isso o terminal ativo trocava sozinho e, se você
  clicasse em outro no meio, o nome ia parar no terminal errado. Agora nenhum terminal é trazido para
  frente: o nome novo é aplicado quando o terminal está ativo (ou quando você vai até ele), conferindo
  de novo na hora; se o nome cair em outro terminal, ele é desfeito.
- **Abertura mais rápida**: a primeira leitura do repositório não calcula mais à frente/atrás do
  remoto de cada branch (era cerca de metade do tempo do `for-each-ref` com o disco frio). Esse
  cálculo agora roda junto com a leitura das branches não mescladas, e as setas do remoto aparecem
  logo depois da árvore.
- **Correção: escritas do git disputando locks**: a fila de escritas deixava uma escrita furar a fila
  depois de 2 minutos *esperando*. Com várias na fila (**Remover mescladas** com 5 worktrees, várias
  tarefas criando worktrees num disco lento), as últimas rodavam junto com as outras e falhavam por
  `index.lock`/`cannot lock ref`. Agora a fila só é furada se a escrita da frente estiver *rodando*
  presa além do próprio limite. Escritas (`worktree add/remove`, `merge`, `commit`…) também esperam
  até 10 minutos antes de serem interrompidas, em vez de 1 a 2 minutos: interromper no meio deixava
  `.lock` e worktree pela metade para trás.

## 0.18.1
- **Correção: relatórios, logs e patches pediam para salvar ao fechar** (#35): log de job da pipeline,
  log do Komodo, patch de stash e de alterações não commitadas, diff do turno do Claude, resumo do
  merge, resumo da branch, plano, revisão, mural dos agentes, relatório de entrega e os demais
  relatórios abriam como "Untitled" e o VS Code perguntava se queria salvar ao fechar a aba. Agora
  abrem como documento só leitura, com o nome da operação na aba, e fecham sem perguntar. O bloco do
  CHANGELOG da nova versão continua editável e fecha sozinho ao confirmar ou cancelar.

## 0.18.0
- **Conexões SSH**: view **SSH** que reconhece sozinha as conexões do `~/.ssh/config` (com `Include`
  e `Host *`), as sessões do **PuTTY**, os bookmarks do **MobaXterm**, os sites do **WinSCP** e os
  sites SFTP do **FileZilla**, juntando a mesma conexão achada em vários lugares; mostra quem responde
  na porta (verde) e as chaves de `~/.ssh` com quem usa cada uma. **Conectar no terminal**, **Abrir
  pasta remota (Remote - SSH)**, **Testar conexão** (diz se entrou com a chave, se vai pedir senha, se
  falta aceitar a chave do servidor ou se a chave tem permissão aberta demais), **Copiar minha chave
  pública para o servidor** (o `ssh-copy-id` que o Windows não tem), **Adicionar conexão SSH…**
  (com chave existente, nova ou senha), **Gerar chave SSH…**, **Salvar no ~/.ssh/config** e
  **Importar conexões** das outras fontes, **Abrir no programa de origem** e **Abrir arquivos no
  WinSCP**. Chaves `.ppk` do PuTTY são reconhecidas (usa a versão OpenSSH ao lado, se existir). Para
  os agentes, ferramentas MCP `ssh_hosts` e `ssh_exec` (com confirmação,
  `worktreeGraph.ssh.agentExecute`). Senhas nunca são lidas.
- **Integração com o Komodo**: view **Komodo** com servidores (CPU/RAM e containers), stacks (com os
  serviços), deployments, builds, repos, procedures, actions e execuções recentes, com o estado de cada
  um. Executa pelo menu ou pelos botões da linha: deploy/reiniciar/iniciar/parar/baixar
  imagens/destruir stack (ou um serviço só), deployment, build, pull de repo, procedure, action (com
  argumentos), container, reiniciar/parar todos os containers e prune do servidor; acompanha a
  execução até terminar e guarda o log no canal **Komodo**. **Ver log** de stack, serviço, deployment e
  container, **Estatísticas do servidor** e **Abrir no Komodo**. Conexão por chave de API
  (**Conectar ao Komodo…**, guardada no cofre de segredos). Para os agentes, ferramentas MCP
  `komodo_list`, `komodo_logs`, `komodo_execute` e `komodo_update`, com confirmação no VS Code
  (`worktreeGraph.komodo.agentExecute`). Funciona com o formato novo da API (`/read/<Tipo>`) e com
  servidores 1.x (`{type, params}`).
- **✦ Mandar o Claude fazer o merge…** (#13): no registro de ações da worktree (paleta **Todas as
  ações…**, grupo Agente), no menu da branch sem worktree na árvore, no menu da branch no grafo, no painel **Analisar merge** e na paleta, para pedir ao agente o merge de uma branch em outra
  sem esperar conflito. Pelo menu a origem vem preenchida. Passo 1/2: destino, com ícone (branch,
  cadeado se protegida, nuvem se só remota), "worktree existe"/"protegida"/"sem worktree" e a prévia
  ("N commits atrás · prévia: K arquivos com conflito", o mesmo cálculo do Analisar merge); o último
  destino usado aparece primeiro como "recente". Passo 2/2 (com voltar): estratégia merge/rebase,
  rodar `checks.beforeMerge`/`testCommand` e corrigir o que quebrar, push no fim (desmarcado) e resumo
  da decisão de cada conflito, com o campo de texto para instruções extras. O agente abre na worktree do
  destino (criada se não existir) com a tarefa de `worktreeGraph.prompts.agentMerge`; destino protegido
  vira uma worktree na branch `merge/<origem>-em-<destino>` e, ao terminar, o PR/MR é aberto pelo fluxo de
  publicar. Quando o agente termina, a notificação diz quantos conflitos resolveu, o resultado dos
  testes e se fez push, com **Ver resumo dos conflitos**, **Ver diff do merge** e **Push**.
- **Branches protegidas: só master por padrão e escolha pela interface** (#12): sem
  `worktreeGraph.protectedBranches` configurado, só `master` (e `main`, quando é a branch principal do
  repositório) pede para digitar o nome no merge/push direto; a base e os estágios do fluxo de
  ambientes não entram mais sozinhos. A caixa de confirmação ganhou dois botões no título: **Não pedir
  mais para esta branch** (tira da lista e segue com o push/merge) e **Escolher branches
  protegidas…**. Comando novo **Branches protegidas…**: lista as protegidas (marcadas), as locais e as
  remotas, mostra quais são a base e os estágios do fluxo, e aceita digitar um padrão como
  `release/*`; grava no escopo do workspace, então cada repositório tem a própria lista.
  **Proteger branch**/**Desproteger branch** no registro de ações da worktree (paleta **Todas as
  ações…**, grupo Git) e no menu da branch no grafo, e "🔒 protegida" na
  árvore e no card do grafo (padrões resolvidos para as branches existentes). Quem já tinha
  `protectedBranches` mantém a lista; quem usava a lista automática vê uma vez o aviso do que deixou
  de pedir confirmação, com atalho para escolher. Uma lista configurada vazia agora não protege nada.
  Force push em branch protegida continua bloqueado.
- **Vários projetos ao mesmo tempo** (#10): a view **Projetos** virou uma visão multi-projeto. Cada
  projeto mostra o resumo numa linha (branch · nº de worktrees · ✦ agentes abertos · 🔔 esperando você
  · ✗ CI quando a base falhou), com ícone de alfinete se fixado e o ativo em destaque. Expandir um
  projeto mostra as worktrees dele (a mesma linha da árvore Worktrees: ↑ ↓ ● ✦ estado) e os agentes
  abertos em cada uma, **sem trocar o projeto ativo**. Projetos não ativos só rodam git enquanto
  expandidos (e relidos no intervalo normal de `refreshIntervalSeconds`); recolhidos, o resumo vem do
  disco (HEAD e `.git/worktrees`) e dos agentes desta janela, sem processo git. O menu do projeto ganhou
  **Nova worktree neste projeto…**, **Nova worktree com tarefa para o agente…**, **Ver worktrees e
  agentes**, **Ver commits…**, **Abrir pasta no Explorer**, **Abrir terminal**, **Tornar projeto
  ativo**, **Fixar/Desafixar projeto** e **Mover para grupo…**, todos executados no repositório daquele
  projeto (o `.env`, as portas e o setup da worktree nova também usam o repositório dela). Grupos
  automáticos pelo dono/organização do remote `origin` (ssh ou https, subgrupos do GitLab, Azure
  DevOps), ou escolhidos à mão; a linha do topo e o botão de filtro alternam entre **Todos**,
  **Fixados** e cada grupo. **Procurar repositórios numa pasta…** virou botão da view e, ao adicionar
  vários de uma vez, oferece **Mover para grupo…**. Avisos e o "esperando você" de um agente de outro
  projeto levam o nome do projeto na frente (vale para os agentes abertos nesta janela). Pastas de um
  workspace multi-root que são repositórios continuam entrando como projeto automaticamente.
  **Ver commits…** abre o painel de commits no repositório daquele projeto (título "Commits · projeto ›
  branch"; cherry-pick e abrir na web pedem para torná-lo ativo), e a view **Terminais** agrupa por
  projeto também os terminais em worktrees fora da pasta do projeto (lidas de `.git/worktrees`).
  **Abrir pasta no Explorer** do projeto e das worktrees dele usa o mesmo comando do menu da worktree.
- **Pasta da worktree (#1)**: grupo "Pasta" igual na árvore Worktrees, no menu "⋯"/botão direito
  dos cards do grafo e no grupo da worktree em Terminais: **Abrir pasta no Explorer** (Mostrar
  no Finder no macOS, Abrir pasta no Linux), **Abrir terminal na worktree**, **Copiar caminho** e
  **Abrir worktree em nova janela**. Abre sempre a raiz da worktree, mesmo a que não está aberta na
  janela. Botão inline de pasta na linha da worktree; atalhos `Shift+Alt+R` (abrir pasta) e
  `Shift+Alt+C` (copiar caminho) com a worktree selecionada. No grafo, clicar no caminho embaixo do
  nome da branch abre a pasta.
- **Menus mais curtos e navegação de arquivos (#15)**: o menu da worktree na árvore saiu de 18 itens
  e 5 submenus para um primeiro nível com agente, Pasta, **Ver commits e alterações**, **Trazer a base /
  mesclar na base…**, **Publicar PR/MR…**, **Todas as ações…** e **Remover worktree**. **Todas as
  ações…** (`Ctrl+.` com foco na view) é uma paleta com busca, agrupada (Agente, Git, Abrir,
  Alterações e commits, Ambiente) e com as usadas recentemente no topo. Árvore, grafo e Terminais
  usam o mesmo registro de ações (`src/worktreeActions.ts`), com os mesmos nomes. A linha da
  worktree tem no máximo 3 botões inline (✦ agente, pasta e "⋯"), escolhidos em
  `worktreeGraph.worktreeInlineActions`. A worktree na árvore não lista mais pastas e arquivos, só
  "Não commitadas", "Commits" e "Alterações" (`worktreeGraph.showWorktreeFiles` volta ao jeito
  antigo). **Abrir arquivo de qualquer worktree…** é uma busca só em todas as worktrees, com a
  worktree de cada arquivo, "alterado (+18 −39)", "novo" ou "igual em N worktrees" (arquivos idênticos
  viram um item) e botões para comparar com a versão da worktree atual e abrir ao lado. No editor
  (menu "…" do título, aba e botão direito): **Abrir este arquivo em outra worktree…** e **Comparar
  com o mesmo arquivo em…**.
- **Descobrir projetos git numa pasta** (#11): **Procurar repositórios numa pasta…** agora varre as
  subpastas em profundidade (`worktreeGraph.discover.depth`, padrão 3), pulando
  `worktreeGraph.discover.ignore` (node_modules, .venv, venv, vendor, dist, build, out, .git, target,
  .next, .cache) e sem entrar num repositório já encontrado. A varredura é assíncrona, com notificação
  de progresso ("… 812 pastas, 23 repositórios encontrados") e botão Cancelar. Worktrees (`.git`
  arquivo) são agrupadas com o repositório principal pelo `gitdir`/`commondir` e não viram projeto à
  parte; se o principal fica fora da pasta, ele entra na lista como candidato. A lista separa **novos**
  (marcados, menos os sem commit há mais de 6 meses), **já cadastrados** e **ignorados** (as worktrees,
  "agrupada com …"); cada item mostra o remote sem protocolo, o nº de worktrees e há quanto tempo foi o
  último commit, tudo lido do disco, sem rodar git. O botão de olho **Observar esta pasta** guarda a
  pasta em `worktreeGraph.discover.watchedRoots`: ao abrir a janela e a cada
  `worktreeGraph.discover.watchHours` horas (padrão 6) ela é varrida de novo e um repositório novo é
  avisado uma vez, com **Ver e adicionar**. Os adicionados aparecem na visão multi-projeto, agrupados
  pelo dono do remote.
- **Claude: configuração — visualização (#5)**: a view passa a ser organizada por tipo, com os
  dois escopos juntos. O primeiro nó, **Settings efetivos**, mostra uma linha por chave
  (`permissions.defaultMode` etc. abertos) com o valor resumido e o escopo que vence
  (gerenciado > local > projeto > usuário; listas se somam, objetos se juntam por chave); quando
  outro escopo define um valor diferente, o item ganha ⚠ e "vence usuário "sonnet"", e um arquivo com
  JSON inválido aparece ali como item de erro. Depois vêm **Skills** (incluindo as de plugins, só
  leitura), **Hooks** (evento · matcher, comando e escopo), **Agentes**, **MCP** (`~/.claude.json` e
  `.mcp.json`), **Memória**, **Comandos** e **Arquivos**; cada item diz o escopo e, nas skills, quando
  é acionada. Clicar numa skill abre um preview (um painel só, reaproveitado) com o `SKILL.md`
  renderizado, a description em destaque, Editar, Melhorar com o Claude, Copiar para o outro escopo
  e os detalhes (origem, arquivo, conflito de nome). Botão de **filtro** no título: filtra por nome,
  descrição, comando do hook ou chave de setting, sem acento, em todos os escopos, mantendo os grupos;
  o botão de limpar aparece enquanto o filtro está ativo. Novo **Claude: editar settings…** (título
  da view e nó Settings efetivos): formulário com as abas Efetivo, Usuário, Projeto e Local para
  modelo, modo de permissão padrão, comandos permitidos, pensamento estendido e variáveis de
  ambiente, cada campo com a chave JSON e a origem do valor; na aba Efetivo a gravação vai para o
  escopo de onde o valor vem, nas outras para o arquivo da aba, sempre preservando o resto do
  arquivo. Arquivo com JSON inválido mostra um aviso no topo com **Abrir na linha N**.
- **Agendamentos não perdem mais gravações**: o histórico, as execuções e a lista eram lidos do
  `globalState`, e o VS Code às vezes substitui o estado da extensão pelo eco de uma gravação
  anterior; com duas gravações seguidas (o resultado de duas worktrees na mesma execução, ou um
  agendamento logo depois de salvo), a segunda sumia. O agendador agora guarda a própria cópia e
  só grava no `globalState`. A integração (`node test/run.js`) recusa uma segunda rodada na mesma
  pasta enquanto a primeira está usando o perfil e o repositório de demonstração.
- **Painel "Issues e MRs" (#7)**: painel no editor com a busca unificada entre os provedores
  conectados (GitHub, GitLab, Redmine e Jira; Azure DevOps e Bitbucket com a lista que já existia),
  aberto pelo botão novo na seção Issues da view "Issues, pipelines e PRs" ou pelo comando **Abrir o
  painel Issues e MRs**. Busca por número ou palavra, filtros Responsável, Status, Versão/milestone
  ("atual" = sprint aberta), Label/tipo, Projeto e Tipo (só os que algum provedor ativo suporta; a
  fonte que não suporta um filtro em uso fica de fora com aviso) e filtros salvos como botões: **Meus
  abertos**, **Sprint atual**, **Esperando revisão** e os que você salvar. A tabela mostra fonte, nº,
  título com a branch/worktree vinculada e o estado do agente, status, prioridade, responsável e
  atualização, com "carregar mais" e cache de 2 min por provedor. O detalhe traz a descrição
  renderizada (Markdown; Textile do Redmine e wiki do Jira no básico), relacionados (MRs, pipeline,
  anexos, relações), comentários e as ações **Começar com Claude**, **Comentar**, **Mudar status**
  (fechar/reabrir no GitHub/GitLab, status do Redmine, transições do Jira) e abrir no navegador.
- **Erros claros por provedor**: certificado não confiável (ex.: `UNABLE_TO_VERIFY_LEAF_SIGNATURE`)
  diz o servidor e a causa e oferece **Escolher arquivo da CA…**, que grava
  `worktreeGraph.tls.caFiles` (CA por servidor, usada por todas as chamadas de hospedagem e issues
  desse host); token recusado (401) oferece **Trocar token…**. Quando um provedor falha, os outros
  continuam e o falho mostra o último resultado em cache com o aviso. As falhas de rede passam a
  trazer o código da causa (antes só "fetch failed").
- **Trabalho dos agentes** (#4): painel novo (botão na view Terminais ou comando **Trabalho dos
  agentes**) com um card por agente/worktree: estado com faixa colorida (trabalhando, esperando você
  com o pedido em aberto, parou sem concluir, concluído, com erro como limite de contexto) e há quanto
  tempo, o pedido original, o checklist do escopo vindo da lista do TodoWrite da sessão (ou dos itens
  da última resposta) com a evidência de cada item — commit, arquivo alterado sem commit ou teste — e
  sinais como "sessão terminou com 2 tarefas pendentes" e "●3 sem commit". "Parou sem concluir" =
  sessão encerrada com tarefas pendentes, ou sem commit deixando mudanças, ou mudanças sem commit sem
  atividade há mais de `worktreeGraph.agents.stalledMinutes` (15). Ações no card: **Mandar
  "continue"** (no terminal do agente, ou reabre com `claude --resume` e manda), **Diff do turno**,
  **Responder no terminal**, **Retomar em nova sessão** (com o pedido e o que falta) e **Marcar como
  concluída**. Filtro **Todos | Precisa de atenção** (o mesmo da view Terminais), badge no ícone do
  AgentYard com quantos precisam de atenção e um aviso quando um agente passa a "parou sem concluir"
  (um por agente; desligado com `claude.notify: off`).
- **Terminais** (#18): a view **Agentes abertos** virou **Terminais**, agrupada por projeto (com mais
  de um) → worktree, e mostra também os terminais comuns abertos dentro de uma worktree com o comando em
  execução e a porta (`localhost:5173`, ícone de globo). Cada terminal de agente mostra na linha a
  tarefa, o estado, a ferramenta em uso e há quanto tempo. O nome do terminal do Claude Code segue o
  modelo `worktreeGraph.agentTerminalName` (`{state} {task} · {branch}`, aceita `{project}` e `{agent}`)
  e é atualizado quando o estado ou a tarefa mudam (● trabalhando, 🔔 esperando, ⏸ parado, ✓ pronto);
  com mais de um projeto a branch ganha o prefixo `projeto/`. Comando **Ir para terminal…** busca por
  tarefa, branch, projeto ou comando e mostra o estado e o que falta de cada um.
- **Painel de commits** (#6): **Ver commits da branch** abre um painel no editor em vez do QuickPick
  no topo. À esquerda, a lista (bolinha verde nos commits da branch, vazada nos que a base também tem;
  mensagem, hash curto, autor, data relativa e as refs — HEAD, branches, `origin/*`, tags — como
  pílulas), com rolagem infinita em blocos de 100 (no lugar do limite fixo de 500). À direita, assunto,
  corpo, hash completo, autor e data, pais clicáveis, botões **Copiar hash**, **Criar
  branch/worktree…**, **Cherry-pick…**, **Revert…** e **Abrir no GitHub/GitLab**, e os arquivos com
  status (A/M/D) e +/−; clicar num arquivo abre o diff (pai ↔ commit) numa aba ao lado, sem fechar o
  painel. Na barra: alternador **Só o que a base não tem · N** / **Histórico completo**, busca (texto
  = mensagem; `autor:`/`@` = autor; `arquivo:` = parte do caminho; hexadecimal = prefixo do hash),
  **Outra branch…** e atualizar. Botão direito num commit: copiar hash ou mensagem, criar branch ou
  worktree a partir dele, cherry-pick na worktree atual, revert, comparar com a base e abrir no
  GitHub/GitLab. Revert agora pede confirmação numa janela modal (como o cherry-pick). Um painel só,
  que troca de branch; abre direto do grafo, do item da worktree/branch e do item **Commits × base**
  da árvore, sem passar pelo seletor de branch.
- **Sessões do Claude: lista e transcrição** (#17):
  - *Lista*: cada sessão mostra na própria linha o estado, com ícone e texto — **trabalhando**
    (terminal verde), **esperando você** (sino amarelo), **terminou** (✓ verde), **parou no meio**
    (pausa vermelha: terminou com tarefas do TodoWrite pendentes, foi interrompida, o turno ficou aberto
    ou deixou alterações sem nenhum commit) e **erro** (o último evento foi erro da API ou limite de
    contexto) — mais a branch, `⎇N` commits feitos na branch durante a sessão, `●N` alterações não
    commitadas (na sessão mais recente da worktree) e o PR/MR aberto. O título usa o título gerado
    pelo Claude ou um resumo do primeiro pedido, numa linha e sem o texto de comandos `/`.
  - *Agrupar e ordenar*: botões no título da view. Agrupar por **Data** (padrão: Hoje, Ontem, Esta
    semana, Mais antigas), **Status** (Parou no meio, Esperando você, Trabalhando, Terminou — o que
    precisa de você primeiro) ou **Worktree** (como antes); ordenar por **Recentes**, **Tokens** ou
    **Custo**. A escolha fica salva. Custo em US$ só aparece com os preços por milhão de tokens
    configurados (`claude.pricePerMTok*`, os mesmos da tela Atividade); sem eles, só tokens.
  - *Mostrar mais*: o grupo cortado em `claude.maxSessionsPerGroup` termina com "Mostrar mais N…" em
    vez de esconder as sessões.
  - *Transcrição em painel* (substitui o Markdown como padrão; "Abrir transcrição como Markdown" no
    menu da sessão e no botão do painel): índice dos turnos ao lado (número, pedido, hora, duração,
    ⚠ quando houve pedido de permissão, marca de contexto compactado); no topo o título, a pílula de
    estado, a branch, busca na sessão (sem acento, com destaque e ↑/↓ entre as ocorrências) e
    **Retomar**; resumo com duração, tokens (≈ US$ com preços), modelo, commits, arquivos alterados
    (clique abre) e testes rodados com o resultado. Mensagens inteiras com "ver mais" nas longas;
    ferramentas recolhíveis com argumentos e resultado (Edit mostra o diff, Bash o comando e a saída,
    Read o caminho); marcas de commit, erro, permissão negada, compactação, troca de modelo,
    interrupção e testes. Os turnos são lidos uma vez e mandados ao painel conforme aparecem na tela:
    sessões com milhares de mensagens abrem sem travar. O painel acompanha a sessão enquanto ela cresce.
  - O cache das sessões passa para a versão 3 (guarda o estado do fim de cada sessão): a primeira
    janela depois de atualizar relê os logs uma vez.
- **Busca e arquivo das sessões do Claude** (#2):
  - *Buscar*: a lupa no título da view **Sessões Claude** abre uma busca ao vivo no primeiro pedido,
    nas mensagens (suas e do Claude), na branch, na pasta (worktree) e nos arquivos que o Claude leu ou
    editou, sem diferenciar maiúsculas nem acentos. Enquanto há busca, a view mostra os resultados no
    lugar dos grupos — "Buscando: "termo" — N resultados em M sessões" no topo, cada sessão com
    "branch · há X" e os trechos onde o termo aparece, destacado. Clique retoma a sessão; o livro
    abre a transcrição; o × no título limpa. Filtros rápidos nos botões da busca ou digitando `@7d`,
    `@aqui` e `@arquivadas`. O índice é incremental (só lê o que mudou nos `.jsonl`) e fica salvo no
    armazenamento da extensão: com 500 sessões a busca responde em menos de 1 s.
  - *Remover worktree*: o diálogo diz quantas sessões do Claude a worktree tem e para onde vão. Novo
    setting `claude.sessionsOnRemove`: `archive` (padrão) copia os `.jsonl` para
    `<pasta do Claude>/agentyard/archive/<repositório>/<branch>/` com um `meta.json` (branch, caminho
    da worktree, último commit e data da remoção); `keep` não mexe; `delete` apaga depois de uma
    confirmação explícita (com a opção de arquivar). Copiar, não mover: o `/resume` do Claude Code
    continua achando a sessão, e o arquivo sobrevive à limpeza dos logs antigos. **Remover
    mescladas** e **Limpar worktrees** arquivam antes de remover.
  - *Arquivadas*: grupo novo na view, com uma entrada por worktree removida ("removida dd/mm · a
    branch ainda existe | mesclada na base | branch apagada"). As arquivadas entram na mesma busca.
    Retomar uma arquivada com a branch ainda viva oferece **Recriar worktree e retomar** (recria a
    worktree da branch, copia a sessão de volta para a pasta de projeto do Claude e roda
    `claude --resume`) ou **Só ler**; sem a branch, abre a transcrição.
- **Carga mais rápida** (#8): a árvore de worktrees aparece antes do histórico do grafo (a primeira
  leitura desenha worktrees, refs e base e só depois roda `unmerged`/`log`); a branch base sai do
  arquivo de `origin/HEAD` em vez de um `git symbolic-ref`; a janela lembra o repositório da última
  abertura e não espera o `git rev-parse` para começar (confere logo depois). Num repositório com 20
  worktrees, a árvore passou de 2,1 s (4,6 s no primeiro uso) para 0,64–0,85 s (1,3 s) depois da ativação. As sessões do Claude
  aparecem na hora a partir do cache gravado pela última janela, a leitura a frio de
  `~/.claude/projects` ficou cerca de 3× mais rápida (lê em bytes e só decodifica as linhas que
  interessam, 4 arquivos por vez), o cache é gravado também ao fechar a janela e uma sessão nova não
  relê mais o git (só redesenha os chips). As chamadas às APIs de hospedagem e issues têm limite de 30 s.
- **Diagnóstico de desempenho**: comando novo que mostra quanto levou cada etapa da carga (ativação,
  repositório, refs, histórico, detalhes das worktrees, sessões do Claude, PRs, issues e pipelines),
  com os marcos desde a ativação; os tempos também vão para o log do AgentYard. Para medir fora do
  VS Code: `node scripts/bench-load.js`; dentro de um VS Code real: `node scripts/bench-vscode.js`.
- **Claude: configuração — correções (#5)**: settings ou `.mcp.json` com JSON inválido (ou ilegível)
  aparece com ícone de erro, a mensagem com a linha e a coluna no tooltip e o clique abre o arquivo no
  erro; o resto da view continua (antes um `hooks` com `null` ou uma pasta no lugar do arquivo
  derrubava o grupo inteiro, e **Ver hooks** dizia "nenhum hook" num arquivo quebrado). A vírgula
  final só é ignorada fora de strings (antes `"f({a:1,})"` num hook era gravado como `"f({a:1})"` na
  próxima mudança de permissão ou modelo). Novos **Agentes** (`agents/*.md`) e **Novo comando…**/
  **Novo agente…** nos dois escopos; renomear comando valida o nome (sem espaço nem `../`; `pasta:nome`
  move para a subpasta) e renomear para o mesmo nome não dá mais "já existe". Renomear skill troca só
  o `name:` do frontmatter (antes podia trocar uma linha `name:` do corpo). Um `SKILL.md` solto na raiz
  de `skills/` não esconde mais as outras skills (e **Excluir** nele apagaria a pasta `skills/`
  inteira). Memória: `%` num link do `MEMORY.md` não marca mais todas como fora do índice nem faz
  **Excluir** falhar no meio; título com colchetes ou arquivo com espaço gera link válido; o índice
  mantém CRLF; título só com caracteres fora de a-z cria a memória. **Abrir no Explorer** usa o
  `revealFileInOS` também para pastas (abre a própria pasta; pasta de skills/comandos/agentes que não
  existe é criada) e, em janela remota, copia o caminho. A view se atualiza quando os arquivos mudam
  fora da extensão observando só as pastas do Claude (antes observava `.claude/**` do repositório,
  que inclui as worktrees, e atualizava a cada arquivo salvo em qualquer worktree); pastas criadas
  depois passam a ser observadas. `claude.configDir` aceita `~`.
- **Menos erros de lock do git** (`index.lock`, `refs/heads/*.lock`, `packed-refs.lock`,
  `worktrees/<nome>/index.lock`) com vários agentes em paralelo: as escritas da extensão (commit,
  merge, fetch, worktree add/remove, update-ref…) passam por uma fila única por repositório; o sync
  automático e o fetch periódico pulam o ciclo enquanto houver escrita em andamento; comando que
  falha por lock é tentado de novo com backoff curto (150/400/1000 ms) e cada falha por lock fica
  registrada no log com o comando e a pasta. As leituras continuam com `GIT_OPTIONAL_LOCKS=0`
  (agora também o `cat-file` das migrations). Lock abandonado (mais de 60 s e nenhum processo git
  rodando) gera um aviso com **Remover lock**, e o novo comando **Remover locks do git
  abandonados…** lista os locks velhos do repositório para escolher quais apagar — nada é apagado
  sem confirmação.
- **Issues, pipelines e PRs numa view só**: as três views da barra lateral viraram a view **Issues,
  pipelines e PRs**, com uma seção para cada (com contagens ao lado: falhas de CI e PRs aguardando sua
  revisão). Os botões que ficavam no título de cada view (nova issue, escopo, disparar pipeline,
  filtrar PRs, atualizar) agora ficam na linha da seção e no botão direito dela; o título tem um
  **Atualizar** para as três e o menu "…" mantém as conexões (remoto, Jira, Redmine). O badge de PRs
  aguardando revisão e o chip de PR do painel passam a apontar para esta view.
- **Menos notificações**: o plano proposto pelo Claude gera um aviso só (antes vinham também o pedido
  de permissão do `ExitPlanMode` e o "precisa de você"); sobreposição de arquivos avisa uma vez por
  par de worktrees, não a cada arquivo novo em comum; o resumo de pronto para revisar não abre mais
  sozinho (`readySummary.enabled` agora é `false`); sessão do Claude encerrada não pergunta mais
  o que fazer com o terminal (`claude.onSessionEnd` agora é `keep`).
- **Hooks do Claude só notificam**: sai o portão no Stop (`claude.stopGate`, `.commands`,
  `.maxRetries` e **Checagens antes de o Claude parar…**), que rodava as checagens e não deixava o
  agente parar, e o `budget.action: block-prompts`, que recusava o prompt da worktree fora do
  orçamento (quem usava passa a ter o efeito de `pause-queue`). O hook `Stop` volta a ter timeout
  curto. Ficam o contexto da sessão, o aviso do plano, a permissão respondida no VS Code, o estado
  e o "pronto para revisar". As tentativas usam `checks.beforeMerge` ou o `autoSync.testCommand`.
- **Saem Aprender com o uso, Projetos longos e a Fila de tarefas**:
  - *Aprender com o uso*: o nó no topo de **Claude: configuração** e a caixa em **Ligar/desligar
    recursos** (o bloco no CLAUDE.md do usuário), **Aprender com esta sessão** e **Aprender com as
    sessões da worktree** (`claude.lessons`). Um bloco já gravado no seu CLAUDE.md fica lá até você
    apagar. Continuam **Organizar a memória**, **Melhorar a skill** e mover memórias de worktrees para o projeto.
  - *Projetos longos*: a view, os comandos `longProjects.*`, as settings `longProjects.*` e o script
    do portão nos hooks do Claude (o hook `PreCompact` também sai). Os arquivos em
    `.agentyard/projects/` ficam no repositório e podem ser apagados.
  - *Fila de tarefas*: a view, os comandos `tasks.*`, as settings `tasks.autoAdvance` e
    `tasks.pauseAtUsage` (a pausa pelo uso do Claude só valia para ela), o chip ☰ no painel e na
    árvore e as ferramentas MCP `list_tasks` e `queue_task`. Agendamentos, modelos de tarefa e a
    tarefa em lote sempre abrem o agente na hora (a tarefa em lote segue respeitando
    `batch.maxParallel`); agendamentos gravados como "fila" passam a abrir o agente.
    **Tentar abordagens** e **Comparar tentativas** vão para o título da view Agentes.
- **Sai a Fila de merge**: a view, os comandos `mergeQueue.*` (inclusive "Pôr na fila de merge" com o
  Claude autorizado), as settings `mergeQueue.pushBase`, `.resolveWithAgent` e
  `.authorizedPermissionMode`, e os botões de pôr na fila no aviso de pronto para revisar, no painel
  **Analisar merge** e no menu do grafo. A tarefa dividida entre agentes só avisa quando as partes
  ficam prontas. Para mesclar, continuam **Mesclar em…**, o painel **Analisar merge** e o
  **✦ Resolver com Claude**.
- **Sem travas nos agentes**: saíram a guarda da worktree (`claude.guard`: bloqueio de edições e
  comandos em outras worktrees, troca de branch, force push, push na base, remover worktrees), a
  recusa de edição em arquivo reservado (`claude.claims`) e a negação de ação repetida
  (`claude.stuck.repeats`). O hook `PreToolUse` agora só acompanha o `ExitPlanMode` (aviso do plano),
  então nenhum processo sobe a cada Bash/Edit, nem nos subagentes. Ficam os avisos e as notas: mural,
  reservas como aviso, contexto da sessão e o aviso de turno parado sem mudar arquivos.
- **Criar projeto novo do zero**: o comando **Novo projeto (git init)…** (botão de pasta nova na view
  Projetos, opção em **Adicionar projeto…** e link na tela de "nenhum repositório") pede a pasta-mãe e o
  nome, escolhe um `.gitignore` (genérico, Node.js, Python, .NET ou nenhum), faz `git init` na branch
  padrão do git (`init.defaultBranch`, senão `main`), cria o `README.md` e o commit inicial (sem ele não
  dá para criar worktrees), adiciona o projeto à lista e oferece torná-lo ativo ou abri-lo numa janela.
  Uma pasta existente sem git também serve (nada é sobrescrito); se o commit falhar por falta de
  `user.name`/`user.email`, o repositório fica criado e o aviso diz o que configurar.
- **Anexar arquivos e pastas e escrever prompts longos nas tarefas**: toda caixa de tarefa para o agente
  (nova worktree com tarefa, abrir agente, fila, tentativas, tarefa em lote…) ganha, além do microfone,
  o botão **Anexar arquivos ou pastas** (arquivos, pastas ou abas abertas no editor, vários de uma vez,
  viram `@menções` relativas à worktree) e o botão **Escrever num editor**, que abre um rascunho em
  Markdown onde cabe um prompt de várias linhas: **Ctrl+Enter** ou o botão de enviar no título envia, e
  o botão de arquivos anexa na posição do cursor. Texto de várias linhas sempre segue no editor (a caixa
  juntaria as linhas). No Explorer, **Nova worktree com tarefa sobre estes arquivos…** já começa a tarefa
  com os arquivos e pastas selecionados, e **Enviar ao Claude (@menção)** agora aceita pastas. Tarefa
  longa demais para a linha de comando (mais de 20 mil caracteres, 6 mil no cmd) vai ao agente como o
  caminho do arquivo com o texto inteiro.
- **Botão ☁ Pull na barra de status**, ao lado do **☁ Push**: traz do remoto as branches escolhidas numa
  lista (as que dão fast-forward em worktree limpa ou sem worktree já vêm marcadas) e mostra quantas
  branches têm novidades no remoto. Desliga com `worktreeGraph.pullStatusBar`.
- **Acesso remoto pelo VS Code inteiro**: **Acesso remoto: copiar link do vscode.dev** agora liga o
  Remote Tunnels do VS Code e copia o link `vscode.dev/tunnel/…`, que abre este VS Code completo
  (editor, terminais, Claude e AgentYard) no navegador de qualquer aparelho, com login GitHub ou
  Microsoft. Sai a página própria (agentes e painel no celular), com o servidor na porta 7420, o token
  e as settings `remoteAccess.enabled`, `.port`, `.phone`, `.host`, `.actions` e `.publicUrl`;
  **Acesso remoto: gerar novo link** vira **Acesso remoto: gerenciar o túnel do VS Code**. O push pelo
  ntfy continua (`remoteAccess.ntfyTopic`, agora sem precisar de `remoteAccess.phone`) e abre o link
  do túnel.
- **Uso do Claude** (clique no uso na barra de status ou **Uso do Claude Code: limites do plano, contexto
  e custo** na paleta): uma tela com os limites reais do plano (sessão de 5 h e semana, com a hora em
  que renovam), o histórico deles em 24 h ou 7 dias, cada Claude Code aberto com modelo, contexto usado,
  custo, linhas e tempo (de todas as janelas), o custo por dia e a estimativa pelos logs que já existia.
- **Statusline nos Claude abertos pelo AgentYard** (`worktreeGraph.claude.statusLine`): é por ela que o
  Claude manda os números reais, sem mexer no seu `settings.json`. Em `keep` (padrão) a sua statusline
  continua aparecendo; sem uma, aparece a do AgentYard (modelo, branch, contexto, custo, sessão e
  semana). `agentyard` sempre mostra a do AgentYard, e `off` não mexe na statusline.
- A barra de status mostra a % real da sessão e da semana (fica amarela a partir de 80%), e a fila de
  tarefas (`worktreeGraph.tasks.pauseAtUsage`) pausa pelos limites reais quando eles existem, até a
  janela renovar.
- **Ligar/desligar recursos** (⚙ na view Claude: configuração, menu … da view Worktrees ou paleta): uma
  lista com caixas de seleção de tudo que dá para ligar e desligar: Aprender com o uso, seus hooks do
  Claude Code (`disableAllHooks`), o MCP do AgentYard, os servidores MCP do `.mcp.json` do projeto (só
  para você, em `settings.local.json`), os plugins do Claude e todas as opções liga/desliga do
  AgentYard. Enter aplica só o que mudou.
- **O Claude aprende com o uso** (view Claude: configuração): **Aprender com o uso** põe um bloco no
  seu `~/.claude/CLAUDE.md` pedindo que o Claude grave correções e preferências como memórias e
  procedimentos repetidos como skills enquanto trabalha (e tira de novo, sem mexer no resto).
  **Aprender com esta sessão** (na view, no botão de uma sessão, retomando-a se estiver fechada) pede
  ao Claude que revise a conversa e crie ou atualize memórias e skills nos lugares certos.
  **Organizar a memória com o Claude** junta duplicadas, apaga o que ficou velho e arruma o índice, e
  **Melhorar com o Claude** numa skill a corrige com o que a sessão mostrou.
- **Memórias de worktrees para o projeto**: memórias que ficaram na pasta de uma worktree podem ir,
  uma a uma ou todas, para a memória do projeto (com o MEMORY.md), para não se perderem quando a
  worktree for removida.
- **Arquivos do Claude no Explorer**: o botão 📁 abre a pasta do Claude, as skills e comandos do
  usuário, a pasta `.claude` do projeto, a memória e as transcrições das sessões no gerenciador de
  arquivos, numa nova janela do VS Code ou no workspace. Cada escopo e grupo da view também ganhou
  **Abrir no Explorer**.

## 0.17.0
- **Destino na fila de merge**: ao pôr uma worktree na fila (menu da worktree, grafo, aviso de agente
  pronto e view da fila) você escolhe para onde ela vai. Com um fluxo de estágios configurado, a
  sugestão segue o fluxo: o 1º estágio (dev) para uma feature ou o estágio seguinte para um estágio,
  depois os outros estágios, a base e as demais branches locais. **Mesclar em…** usa a mesma ordem.
- **Ponte do Claude em todos os projetos**: `status`, `mark_ready` e `notify` funcionam numa worktree
  de qualquer projeto da lista, não só do ativo (lidos direto do git). A janela com o projeto ativo
  tem prioridade, e o aviso de pronto troca para o projeto antes das ações.
- **Ver commits da branch…** (paleta, botão direito numa worktree ou branch na view Worktrees e menu da
  branch no painel): escolha qualquer branch, local ou remota, e veja a lista de commits dela. Começa
  só com o que a base não tem; um botão alterna para o histórico completo. Enter mostra os arquivos do
  commit.
- **Navegar no Redmine** (botões no grupo do Redmine na view Issues, botão direito nele, ou
  **Redmine: navegar…** na paleta e no menu da view): **trocar projeto** a qualquer momento (lista em
  árvore com subprojetos e busca por nome ou identificador; todos os projetos, não só os 100
  primeiros), **filtrar** por status (abertas, fechadas, qualquer um ou um status específico), por tipo
  (tracker) ou por uma **consulta salva** do Redmine, **ir para a issue** pelo número (de qualquer
  projeto) e **abrir o projeto no navegador**. O grupo mostra o projeto e o filtro em uso, e
  **Carregar mais** busca além das 50 primeiras.
- **Mostrar só esta branch no histórico** (menu da branch no painel): o grafo passa a mostrar só os
  commits dela (volta pelo seletor **Branches:**).

## 0.16.0
- **Tarefas por voz**: toda caixa que pede a tarefa do agente (nova worktree com tarefa, fila de tarefas,
  abrir o Claude/agente com tarefa, dividir entre agentes, várias abordagens, tarefa em lote) ganha um
  botão de microfone: você fala num rascunho (ditado local da extensão VS Code Speech), clica em **Usar
  este texto** e revisa antes de enviar. **Nova worktree com tarefa por voz…** (menu da view Worktrees e
  paleta) já começa ditando. No celular, os campos de texto do painel remoto ganham o botão **Ditar**
  (reconhecimento de voz do navegador).

## 0.15.0
- **Correção: push falhava com o acesso remoto configurado** (`fatal: ']' does not appear to be a git
  repository`). As settings do acesso remoto (`worktreeGraph.remote.enabled`, `.host`, `.publicUrl`…)
  colidiam com `worktreeGraph.remote`, o remote git, que passava a ser lido como objeto. Elas agora são
  `worktreeGraph.remoteAccess.*`, e os valores antigos são movidos sozinhos na ativação.
- **Modelos de tarefa: como se saem**: cada vez que um modelo vai para um agente, o AgentYard guarda
  quanto ele levou até ficar pronto, os turnos, as intervenções (permissões e bloqueios da guarda), os
  tokens e as rodadas da revisão automática. O relatório compara os modelos, para você reescrever os
  que dão mais trabalho (na view Fila de tarefas e na de Agentes abertos).
- **✦ Aprender com as sessões desta worktree (CLAUDE.md)…** (menu Agente da worktree): um Claude sem
  terminal lê o que você precisou dizer ao agente depois da tarefa (correções, regras, preferências), as
  intervenções e a revisão automática, e propõe o que acrescentar ao `CLAUDE.md` para os próximos
  agentes não precisarem das mesmas correções. Você vê as lições e o texto antes, pode editar, e ele
  entra no `CLAUDE.md` da worktree para ir junto com a branch.
- **✦ Dividir uma tarefa entre agentes**: um Claude sem terminal lê o código e divide a tarefa em partes
  com dependências; você confere o plano e desmarca o que não quiser. Cada parte ganha a sua worktree, o
  seu agente e os arquivos dela reservados no mural: as independentes começam juntas (até
  `batch.maxParallel`), e uma parte que depende de outras começa quando elas ficam prontas, empilhada
  sobre a primeira e com as outras mescladas. Cada agente sabe o que os outros estão fazendo. No fim,
  **Pôr todas na fila de merge** manda as branches na ordem das dependências. **Tarefas divididas entre
  agentes…** mostra o andamento e permite tentar de novo uma parte que não terminou
  (`orchestrator.model`).
- **⚖ Julgar as tentativas**: no painel *Comparar tentativas*, roda os testes de cada tentativa e pede a
  um Claude sem terminal que compare os diffs e as ordene. Cada coluna ganha a colocação (🥇🥈🥉) e o
  motivo, e o topo traz a recomendação (qual manter e o que trazer das outras). Os testes das
  tentativas passam a usar os mesmos comandos do portão do Stop, das checagens ou o `testCommand`.
- **Fila que respeita o limite de uso**: quando o uso estimado do Claude na janela de 5 h ou na semana
  chega a `tasks.pauseAtUsage` (90%) do orçamento (`claude.sessionBudgetTokens`,
  `claude.weeklyBudgetTokens`), a fila de tarefas e os agendamentos esperam a janela virar e saem
  sozinhos depois; a fila mostra "pausada até…" e o aviso tem **Rodar mesmo assim**. Sem orçamento
  configurado, nada muda.
- **Mural dos agentes**: um agente avisa os outros de uma mudança que os afeta com a ferramenta MCP
  `post_note` (`read_notes` lê), e você fala com todos de uma vez por **Nota para todos os agentes…**
  (📣 na view Agentes abertos). As notas novas entram no contexto do próximo prompt de cada Claude do
  repositório, em qualquer janela (`claude.board`). **Mural dos agentes** mostra as notas e as reservas.
- **Reserva de arquivos**: antes de uma mudança grande, o agente reserva arquivos ou pastas (glob) com
  `claim_files`; se outro Claude tentar editá-los, o pedido vem para você com o motivo
  (`claude.claims: ask`) ou é recusado (`block`). As reservas saem quando a worktree fica pronta,
  vencem (`claude.claims.hours`) ou com `release_files` / **Soltar as reservas de arquivos**.
- **Agente travado**: quando o Claude repete o mesmo comando ou a mesma edição várias vezes seguidas
  (`claude.stuck.repeats`, 5), a próxima é recusada com um pedido para ele repensar, e você recebe um
  aviso; um turno trabalhando há `claude.stuck.minutes` (20) sem mudar nenhum arquivo também avisa,
  com **Mostrar terminal** e **Interromper** (manda Esc para o Claude).
- **Revisão automática dos agentes** (`agents.autoReview: ready`): quando o agente termina, outro Claude
  (sem terminal) revisa o diff contra a base (ou contra o pai, numa branch empilhada) antes de a
  worktree ficar "pronta para revisar". Achou problemas: eles voltam para o Claude da worktree, que os
  lê pela ferramenta MCP `auto_review`, corrige e termina de novo, até `agents.autoReview.maxRounds`
  rodadas. A notificação de pronto diz o parecer ("revisão automática: OK") e se as checagens passaram.
  Modelo e o que mais olhar em `agents.autoReview.model` e `agents.autoReview.focus`; **✦ Revisão
  automática agora** e **Ver a última revisão automática** no menu Agente da worktree.
- **Checagens antes de o Claude parar** (portão no Stop) para todo Claude aberto pelo AgentYard, não só
  nos projetos longos: quando o turno mexeu em arquivos, as checagens rodam na worktree e, se falharem,
  o fim do log volta para o Claude, que continua corrigindo (até `claude.stopGate.maxRetries` vezes
  seguidas; depois ele para e você recebe um aviso). Enquanto as checagens rodam, a worktree não vira
  "pronta para revisar", e o `mark_ready` no meio do turno espera o fim delas. Comandos em
  `claude.stopGate.commands` (vazio: `checks.beforeMerge` e depois `autoSync.testCommand`); modo em
  `claude.stopGate` (`changes`, `always`, `off`) ou em **Checagens antes de o Claude parar…** na view
  Agentes abertos.
- **Painel no celular**: a página do acesso remoto ganhou **Painel**, o painel principal do AgentYard
  adaptado à tela do celular. As ações funcionam como no VS Code, e as confirmações, listas e campos de
  texto que elas abrem aparecem no celular. Os pedidos com botões que surgem sozinhos (como a permissão
  de um Claude) aparecem nos dois lugares, e vale a primeira resposta. `worktreeGraph.remote.actions`
  desligado deixa o painel só para ver.
- **Acesso remoto pelo celular**: **Acesso remoto: copiar link** liga uma página com os
  agentes de todas as janelas (quem espera você primeiro, o pedido, há quanto tempo e o custo). Ela
  escuta em `127.0.0.1` e você expõe com o túnel que preferir (ex.: `tailscale serve --bg 7420`,
  `worktreeGraph.remote.publicUrl`). O token fica no `#` do link, e **Acesso remoto: gerar novo link**
  invalida o antigo. Com `remote.ntfyTopic`, os avisos de quando o VS Code está sem foco também chegam
  ao celular pelo ntfy.
- **Ponte com o Claude Code**: todo Claude aberto pelo AgentYard ganha hooks e o servidor MCP
  `agentyard` pela linha de comando (`--settings` e `--mcp-config`), rodando no próprio executável do
  VS Code — sem Node.js e sem mexer no seu `settings.json`. Ferramentas: `status`, `list_worktrees`,
  `overlaps`, `pr_feedback`, `ci_status`, `review_comments`, `turn_diff`, `list_tasks`, `queue_task`,
  `create_worktree`, `mark_ready` e `notify`. Para o Claude aberto fora da extensão, **Integrar o Claude
  Code com o AgentYard no projeto…**; **Integração com o Claude Code: diagnóstico** mostra o que está
  ligado (`worktreeGraph.claude.bridge`, `claude.mcp`).
- **Guarda da worktree**: antes de rodar, o Claude é impedido de editar ou rodar comandos em outras
  worktrees, dar push forçado ou direto numa branch protegida, trocar a worktree para a base e remover
  worktrees; ele recebe o motivo (`worktreeGraph.claude.guard`: `on`, `strict`, `off`).
- **Permissão respondida no VS Code**: o pedido do Claude vira notificação com Permitir, Permitir nesta
  sessão, Negar e Responder no terminal (`worktreeGraph.claude.approveInVsCode`). Com o VS Code sem
  foco, os avisos também saem como notificação do sistema (`claude.osNotify`).
- **Contexto no início da sessão**: worktree, branch, base, à frente/atrás, conflito previsto, arquivos
  que outras worktrees estão mexendo, PR/MR e último CI (`claude.sessionContext`, `claude.extraContext`).
  No modo plan, **Ver plano** quando o Claude propõe um. `budget.action: block-prompts` bloqueia novos
  turnos de uma worktree que estourou o orçamento.
- **Turnos do agente (checkpoints)**: o estado da worktree no começo e no fim de cada turno, sem mexer
  em índice, stash ou branch. Na view Agentes abertos, cada terminal lista os turnos: ver o que mudou em
  cada um ou restaurar os arquivos para antes/depois, com desfazer (`claude.checkpoints`).
- **Quem escreveu esta linha**: commits feitos num turno ganham uma nota git local com a sessão; no
  editor, **Qual sessão de agente escreveu esta linha?** abre a transcrição (`claude.commitNotes`).
- **Revisão → agente**: **Mandar os comentários da revisão ao agente** (PR/MR, worktree ou painel)
  manda as conversas não resolvidas para o Claude da worktree; quando ele termina, **Enviar e
  resolver** faz o push, responde e resolve as conversas (GitHub e GitLab, `prompts.prFeedback`).
  Revisão local: comente linhas dos arquivos da worktree pelo **+** do editor e mande tudo de uma vez.
- **CI → agente**: com `pipelines.onFailure: agent`, a falha vai direto para o Claude parado na
  worktree, que lê o log pela ferramenta `ci_status`.
- **Claude com opções**: modelo, modo de permissão (`plan`, `acceptEdits`, `auto`) e tarefa ao abrir
  (`claude.extraArgs`, `claude.appendSystemPrompt`). **Commitar com mensagem escrita pelo Claude** e,
  com `pullRequests.describeWithClaude`, título e descrição do PR/MR pelo Claude sem terminal
  (`claude.headlessModel`).
- **Branches empilhadas**: **Nova worktree empilhada sobre esta branch**, PR apontando para o pai,
  `↳ pai` no card e **Restack** quando o pai anda; quando o pai entra na base, a branch passa para cima
  da base e o destino do PR/MR muda sozinho (`stack.autoRestack`).
- **Checkout parcial (sparse)** para monorepos, na criação ou depois, e submódulos inicializados na
  worktree nova (`worktree.submodules`).
- **Achar o commit que quebrou (bisect)**: `git bisect run` numa worktree temporária com o seu comando
  de teste, ou conduzido pelo agente; no fim, **Explicar com o agente**.
- **Mission control**: os agentes de todas as janelas do VS Code numa tela, com estado, tempo, custo e
  próximo passo. **Métricas das tarefas dos agentes**: tokens, US$, turnos, linhas, commits e
  intervenções por worktree.
- Estado real de cada Claude Code aberto pela extensão, pelos hooks do próprio Claude (passados com
  `--settings`, sem mexer no seu `settings.json`): **trabalhando**, **esperando você** (pedido de
  permissão) ou **sua vez**. Aparece no chip do card, na árvore, na view de agentes abertos e na
  barra de status ("🔔 2 esperando você", clique vai ao terminal). Uma notificação avisa quando um
  Claude precisa de você (`worktreeGraph.claude.notify`: `waiting`, `all`, `off`). O "pronto para
  revisar" passa a usar o fim do turno em vez de esperar minutos sem atividade. Desligue com
  `worktreeGraph.claude.trackState`.
- Cada terminal fica ligado à sua sessão: na view de sessões, a sessão aberta mostra o estado, e
  "Retomar" traz o terminal para frente em vez de abrir outro `--resume`. Na view de agentes, "Ver
  transcrição da sessão".
- Retomar/nova sessão/comandos da view de sessões abrem pelo mesmo caminho dos agentes: respeitam
  `agentTerminalLocation`, aparecem no card e entram no "pronto para revisar". Comando com aspas ou
  `$` não quebra mais no PowerShell. Digitar num Claude que está pedindo permissão pede confirmação.
- **Enviar ao Claude (@menção)** no menu do editor e do Explorer: digita `@arquivo#L10-20` no Claude
  da worktree do arquivo, sem Enter, para você completar a mensagem.
- Terminais de agente com a mesma cor por worktree, e reencontrados depois de recarregar a janela.
- "Nova worktree" pergunta de qual branch sair (a base vem primeiro: Enter mantém o padrão),
  como já fazia o "✦ com tarefa".
- Barra de status: **worktree e branch** desta janela (clique abre o painel), **✦ agente** para abrir
  o Claude Code (ou o primeiro de `worktreeGraph.agents`) na worktree atual, e **☁ Push** para enviar
  as branches escolhidas numa lista com a base e as branches de CI já marcadas (as em dia são
  puladas; o número é quantas delas têm commits a enviar). Cada um pode ser escondido
  (`worktreeStatusBar`, `agentStatusBar`, `pushStatusBar`).
- Painel com visual mais limpo: barra superior em grupos (criar · sync · telas · layout) e ações
  raras no "⋯"; cards e linhas mostram só as ações do dia a dia, o resto no "⋯" (o mesmo menu do
  botão direito); ações da tabela aparecem ao passar o mouse; nada de botão desabilitado à toa.
- Menu de contexto da branch em submenus (Agente, Git, Worktree): tem metade da altura e não sai
  mais da tela; se ainda faltar espaço, rola.
- Cores tiradas do tema do VS Code (etiquetas, chips, botões de agente, linhas do grafo): tema claro
  e alto contraste ficam legíveis. Cabeçalho do histórico em português.
- Interface em inglês e português (segue o idioma do VS Code): texto-fonte em inglês com `t()`,
  tradução em `l10n/bundle.l10n.pt-br.json` e `package.nls.pt-br.json`. Agendamentos aceitam horários
  em inglês também ("every day at 9am").
- Sync local da base agora acontece no push, por padrão: antes de enviar uma branch pela extensão, a
  base é mesclada nela (mesmas regras: worktree limpa, sem conflito previsto, testes). A verificação
  periódica só mostra quem está atrás. Para voltar ao comportamento anterior (mesclar a cada
  verificação), use `worktreeGraph.autoSync.trigger: "interval"`.
- Migrations nos merges: quando a branch e o destino criaram migrations novas, o git mescla sem
  conflito, mas a cadeia quebra (duas `0005` no Django, duas heads no Alembic, `V5__` repetida no
  Flyway). Antes do merge o AgentYard avisa e oferece "Reencadear e mesclar": renumera as da branch
  depois da última do destino e aponta a dependência/`down_revision` para ela, num commit na branch.
  Funciona também depois de a base já ter sido trazida. Suporta Django, Alembic, Flyway,
  golang-migrate e arquivos numerados em pastas de migrations (timestamps não colidem e ficam de fora).
- "Reencadear migrations após a base" no menu da worktree, "Conferir migrations das worktrees" na
  view Worktrees, seção "Migrations" no Analisar merge, e o sync automático reencadeia antes de trazer
  a base (`worktreeGraph.migrations.rechainOnSync`; `migrations.checkOnMerge` desliga o aviso).
- Vários agentes na mesma worktree: com um já aberto, o ✦ pergunta se vai para um dos terminais
  abertos ou abre outro (`worktreeGraph.agentWhenOpen`: perguntar, reaproveitar ou sempre novo).
  Ctrl/Alt+clique no ✦ e "Abrir outro agente na worktree" sempre abrem um terminal novo (`#2`, `#3`…).
- View "Agentes abertos": terminais de agente agrupados por worktree, com há quanto tempo estão
  abertos; clicar traz o terminal para frente, ➕ abre outro na worktree e ✕ fecha. Badge com o total.
- "Agentes abertos…" (paleta, menu da worktree e chip ✦ do card) lista os terminais agrupados;
  o chip mostra "Claude Code ×2" quando há mais de um.

## 0.14.0
- Grupo "Não commitadas" em cada worktree da view Worktrees (inclusive a principal): cada arquivo
  com a letra (M/A/D/?), as linhas (+/−) e se está no stage; clique abre o diff com o último commit.
- "Ver alterações não commitadas": o patch completo num editor, com os arquivos novos inteiros.
- "Descartar alterações não commitadas…": por arquivo (ou vários selecionados) ou da worktree toda,
  escolhendo na lista o que sai. Antes de confirmar, abre o patch do que vai ser descartado e a
  confirmação diz o efeito em cada arquivo ("volta ao último commit (+3 −1)", "apagado (arquivo
  novo)", "volta a existir"). Nada se perde: o descarte guarda uma cópia num stash, com "Desfazer"
  e "Ver o que saiu" logo em seguida.

## 0.13.0
- "Excluir mescladas" nas branches sem worktree: um clique exclui as branches locais cujos commits
  já estão todos na base (a base e as protegidas nunca entram; as do remoto continuam). Confirmação
  com a lista e "Escolher na lista…" para manter alguma. Também no menu da view Worktrees e na paleta.

## 0.12.1
- O botão de PRs/MRs do painel não dá mais "command 'worktreeGraph.pullRequests.focus' not found"
  quando a janela ainda está com uma versão anterior ativa: abre a barra do AgentYard e oferece
  recarregar a janela.

## 0.12.0
- View "Pull requests": grupos Meus, Pedem minha revisão, Abertos e Mesclados (7 dias), com a
  situação da revisão, CI, conflitos, rascunho e se a branch já tem worktree local.
- Ao expandir um PR/MR: comentários recentes e checks. Ações: abrir no navegador, trazer para uma
  worktree (inclusive PR de fork no GitHub, como `pr/N`), revisar arquivos, ✦ revisar com o agente,
  analisar merge, mesclar pela API (com confirmação), sair/entrar em rascunho e copiar link.
- Botão de PRs/MRs na barra do painel; o chip de PR abre o PR na view (Ctrl/Alt+clique abre no navegador).
- GitHub e GitLab (inclusive self-hosted) completos; Bitbucket e Azure DevOps com listagem.

## 0.11.0
**Correção importante**
- Remover uma worktree que tinha um atalho (junction/symlink) para fora dela — como o `node_modules`
  compartilhado com a principal ou um pacote de `npm link` — apagava o conteúdo do destino (o git no
  Windows segue a junction). Agora os atalhos são desfeitos antes da remoção, em todos os caminhos
  (remover, limpar em lote, remover mescladas, merge em worktree temporária).

**Histórico**
- Um desenho só: colunas (Graph, Description, Date, Author, Commit) e, ao clicar num commit, os
  detalhes logo abaixo (pais, autor, mensagem completa, arquivos com +/− e diff). Etiquetas locais e
  `origin/` do mesmo commit agrupadas.
- Seletor "Branches:", "Mostrar branches remotas" e busca; as escolhas ficam salvas por projeto.
- Filtro "CI": só as branches que o CI usa (fluxo, base, GitHub Actions, GitLab CI, Bitbucket
  Pipelines, Azure Pipelines e `worktreeGraph.ciBranches`), com o que espera promoção e o último pipeline.

**Agentes**
- Agendamentos: tarefas enviadas aos agentes por cron ou atalho ("todo dia às 9h", "dias úteis às
  08:30", "a cada 2 h", "uma vez em …"), para uma branch, uma worktree nova ou todas de um padrão;
  condições (só limpa, só se a base andou), horário perdido, uma janela por repositório e histórico.
- Modelos de tarefa ("✦ Usar modelo…") prontos e do projeto (`.agentyard/templates/*.md`).
- Resumo quando o agente fica pronto: commits, arquivos e +/−, com Revisar, Analisar merge e Publicar.
- Coordenação: detector de sobreposição de arquivos entre worktrees, fila de merge (uma branch por
  vez, com a base trazida e checagens), tarefa em lote (`batch.maxParallel`) e orçamento por worktree.

**Ambiente por worktree**
- Porta e `.env` por worktree (`env.ports`), setup automático (npm/pnpm/yarn/bun/pip/poetry/uv ou
  `node_modules` compartilhado) e espaço em disco (💾) na tabela, na limpeza e no "Remover mescladas".

**Entrega**
- Linha do tempo das branches (nascimento, commits, PR/MR, aprovação e merge).
- Relatório do dia em Markdown (commits, PRs, pipelines, issues, tokens e custo por branch).
- "Preparar versão": changelog por seções desde a última tag, versão por semver, commit e tag locais.

## 0.10.0
- Nome novo: **AgentYard** (antes Worktree Graph), com logo e ícone novos: três trilhos de agentes
  convergindo num merge, formando um Y. Repositório em github.com/joaopalmeidao/agentyard (o link
  antigo redireciona). Comandos e configurações continuam com os mesmos IDs (`worktreeGraph.*`).

## 0.9.2
- Repositórios com centenas de worktrees: menos processos git em paralelo (4), status das worktrees
  paradas menos frequente, painel redesenhado no máximo 1×/s e o grafo não é refeito enquanto as
  worktrees são detalhadas. O clique em "Tudo"/"Não mescladas" responde na hora.

## 0.9.1
- O histórico abre em "Não mescladas" por padrão; a escolha entre "Tudo" e "Não mescladas" fica salva.

## 0.9.0
**Histórico e commits**
- Painel abre no layout de abas, na aba Histórico; layout, aba e divisor ficam salvos no VS Code.
- Comandos nos commits (botão direito ou duplo clique): ver alterações, ✦ explicar com o agente,
  abrir no GitHub/GitLab, copiar hash/mensagem, criar branch/tag/worktree, cherry-pick em…,
  reverter e voltar uma branch até o commit (com backup e Desfazer).
- Situação da revisão do PR/MR ao lado da branch (✓ aprovado, ✎ mudanças pedidas, ◷ aguardando,
  💬 conversas abertas) no histórico, nos cards e na tabela — GitHub, GitLab, Bitbucket e Azure DevOps.

**Git do dia a dia**
- Pull: "☁↓ Trazer" por branch (fast-forward; se divergir, merge ou rebase; worktree suja pode
  guardar num stash e devolver), "Trazer n" em lote e fetch manual ou periódico.
- Stash por worktree (grupo "Stashes"): guardar, aplicar, ver diff, apagar e mover alterações entre worktrees.
- Cherry-pick arrastando um commit do histórico sobre uma branch; "Reorganizar commits" (reordenar,
  squash/fixup, reword, drop) sem editor, com backup e Desfazer; "Comparar com…" entre duas worktrees.
- "Remover mescladas (n)": remove de uma vez as worktrees limpas cuja branch já está na base
  (e as branches, se quiser); favoritas, com agente e protegidas ficam de fora.

**Agentes**
- "✓ Pronto para revisar" quando o agente termina deixando commits e a worktree limpa.
- Fila de tarefas por worktree, com a próxima indo sozinha para o agente.
- "Tentar N abordagens": várias worktrees try/* com agentes em paralelo e painel para comparar,
  escolher uma e descartar as outras.
- "✦ Revisar PR/MR com o agente": comentários do agente num painel para postar no GitHub/GitLab.

**Qualidade**
- Checagens antes de mesclar e de enviar (lint/testes), com cache por commit e "✦ Corrigir com o agente".
- Branches protegidas (base, estágios do fluxo, main/master): merge e push direto pedem confirmação
  digitando o nome, ou exigem PR/MR; push forçado bloqueado. 🔒 no painel e na árvore.
- Lembrete de limpeza quando se acumulam worktrees mescladas e paradas.

**Métricas**
- Painel "Atividade" (hoje, ontem, 7 dias): commits, arquivos, sessões e tokens por worktree, PRs e pipelines.
- Custo por tarefa: tokens por branch ligados à issue ou PR/MR, com custo estimado em US$ se configurado.

**Plataformas**
- Bitbucket Cloud e Server/Data Center, Azure DevOps Services e Server: PRs, pipelines/builds,
  issues/work items. Jira Cloud e Server na view Issues.
- "Conectar ao GitLab" informando a URL (self-hosted, porta, instalação em subcaminho).

## 0.8.0
- View "Pipelines": GitHub Actions e GitLab CI (inclusive self-hosted), com jobs, log, re-executar
  (inclusive só os falhos), cancelar, disparar numa branch e iniciar job manual.
- Último pipeline de cada branch no painel (cards, tabela e estágios do fluxo) e na árvore; o clique
  abre no navegador.
- "✦ Corrigir com o agente" num pipeline que falhou: abre o agente na worktree com o final do log
  (template `worktreeGraph.prompts.fixPipeline`); aviso quando um pipeline de worktree falha.
- Painel mais leve: só o pedaço que mudou é redesenhado; o grafo não é refeito enquanto as
  worktrees são detalhadas.

## 0.7.0
- Push fácil: botão "☁ Push ↑n" nos cards e na tabela quando há commits não enviados, "☁ Publicar"
  (push -u) para branches que ainda não estão no remoto, chip com a situação no remoto (↑ a enviar,
  ↓ a receber, apagada) e ícone na árvore.
- Push recusado: oferece trazer do remoto e tentar de novo, ou forçar com --force-with-lease.
- "☁↑ Enviar n": envia em lote as branches com commits pendentes (lista já marcada).
- Nova issue no GitHub, GitLab (inclusive self-hosted) ou Redmine, pela view Issues ou com o botão
  direito numa seleção do editor ("Criar issue com a seleção", que leva arquivo, linhas e código);
  a notificação oferece "✦ Começar com Claude".

## 0.6.1
- View "Claude: configuração": skills, comandos, configurações e memória do Claude Code, do usuário
  e do projeto ativo, num lugar só.
- Skills e comandos: criar com esqueleto, copiar entre usuário e projeto, renomear e excluir; skills
  sincronizadas da conta aparecem só para leitura.
- Configurações: editor de permissões (allow/ask/deny), modelo padrão e hooks; a gravação preserva
  chaves desconhecidas, aceita comentários e guarda um `.bak`.
- Memória por projeto e por worktree: criar no formato do Claude (com a linha no MEMORY.md),
  excluir junto com a linha do índice e verificar o índice.
- Redmine: o projeto escolhido fica por repositório, fora do `.vscode/settings.json`.

## 0.6.0
- Logo novo: monograma "W" feito de arestas do grafo, com o ✦ do agente; prévia social do GitHub.
- "✦ Resolver com Claude" em conflitos (card, tabela, árvore, análise de merge e notificações): o
  agente abre na worktree com a tarefa de trazer a base, resolver, testar e commitar. Se a branch
  não tem worktree, ela é criada antes.
- Tarefas para agentes vão por arquivo e entram como um único argumento (PowerShell, bash e cmd);
  campo `promptCommand` por agente e comando `worktreeGraph.launchAgentWithPrompt`.
- Issues do GitHub, do GitLab (inclusive self-hosted) e do Redmine numa view própria, com
  "minhas/todas"; "Começar com Claude" cria branch e worktree da issue e abre o agente com o prompt
  (`worktreeGraph.prompts.issue`). O PR/MR ganha "Closes #N" ou "Refs #N".
- Vários projetos na mesma janela: view Projetos, "Adicionar projeto…" (pasta ou varredura de uma
  pasta de repositórios) e troca do projeto ativo pelo nome ▾ no painel.
- Sessões do Claude Code por worktree: retomar, nova sessão, transcrição, chip com sessões e tokens
  nos cards; uso estimado da janela de 5 h e da semana na barra de status (com orçamento opcional);
  "Comandos do Claude Code…" com comandos e skills do projeto e do usuário.

## 0.5.0
- PR/MR com um clique: push da branch, título e descrição a partir dos commits, rascunho opcional;
  `PR #12`/`MR !5` aparece no card, na tabela e na árvore. GitHub (login nativo do VS Code),
  GitHub Enterprise e GitLab, inclusive self-hosted (token no cofre do VS Code).
- Analisar merge: painel com commits que entram, arquivos (marcando os alterados nos dois lados) e
  conflitos previstos; cada conflito abre como ficaria depois do merge, com os marcadores.
  O diálogo de merge ganhou "Analisar antes".
- Árvore de arquivos como a do Explorer: cores e letras do git (M/U/A/D), pastas compactas,
  `files.exclude`, abrir ao lado, revelar no sistema, copiar caminho, comparar com a base e
  "Adicionar ao Explorer".
- Gerar CI: escolha da base, GitLab CI (jobs em sh POSIX, token SYNC_TOKEN, funciona em self-hosted)
  e back-merge do fluxo de ambientes.
- Fluxo de ambientes (dev → QA → homologação → produção): faixa no painel com o que espera
  promoção e hotfixes que precisam descer; Promover abre PR/MR, analisa ou mescla.
- Painel dividido (empilhado, lado a lado ou abas) com divisor arrastável; worktrees e histórico
  rolam separados.
- Histórico "Só não mescladas", com o ponto de saída de cada branch; etiquetas já mescladas apagadas.
- Trabalho não commitado em destaque: vira card, filtro na tabela e linha "● alterações não
  commitadas" no grafo.

## 0.4.0
- Repositórios grandes: a ativação não espera mais a leitura do repositório; a lista aparece em ~1 s
  (lida direto de `.git/worktrees`) e cada worktree é detalhada em segundo plano, com barra de
  progresso no painel e contador na árvore. Testado com 274 worktrees: 1,3 s até a lista, 28 s até o
  detalhe completo na primeira vez, 2,3 s nas seguintes.
- Cache de ahead/behind e previsão de conflito por par de commits, persistido entre sessões.
- Status por prioridade: worktrees ativas a cada 30 s, as demais a cada 10 min.
- Favoritas (★): viram card no painel e sobem na árvore.
- Painel: cards só para a principal, favoritas e com agente aberto; as demais numa tabela compacta com filtro.
- Limpeza em lote ("Limpar worktrees…"), já marcando as mescladas e limpas; seleção múltipla na árvore.
- "Remover worktrees órfãs" (`git worktree prune`) para registros cuja pasta foi apagada.
- Publisher do Marketplace: `worktree-graph`.

## 0.3.0
- Escolha de onde o sync roda, por repositório: só local, só GitHub Actions, dividido (local para branches não publicadas, CI para as publicadas) ou ambos.
- Vídeo de demonstração gravado num VS Code real (`scripts/make-video.sh`).

## 0.2.0
- Botão de agente em cada worktree: abre Claude Code, Codex, Gemini ou qualquer CLI configurado num terminal dentro da worktree, com `{prompt}` opcional.
- Barra lateral navegável: alterações × base com diff, árvore de pastas de cada worktree e conteúdo de branches sem worktree.
- "Abrir arquivo de outra worktree…" com busca.
- Correção: um refresh pedido durante outro agora espera o estado novo.
- Testes de integração num VS Code real (`node test/run.js`).

## 0.1.0
- Painel com cards de worktree, branches sem worktree e grafo de commits.
- Merge por botão, arrastar-e-soltar e menu de contexto, com previsão de conflito.
- Nova worktree, revisão de alterações contra a base, remoção de worktree/branch.
- Sync automático local da base nas worktrees limpas, com verificação e rollback.
- Gerador de workflow do GitHub Actions para sincronizar a base nas branches remotas.
