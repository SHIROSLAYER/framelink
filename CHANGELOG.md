# Novidades do FrameLink

## Unreleased

## 0.13.0.8 — 2026-12-28

- **Peças e rotas do Star Citizen, feeds e agenda em mais redes:** quando um site tinha mais de um endereço e o primeiro não respondia na sua rede, o programa não conseguia ler o site. Agora ele tenta os outros, como os navegadores fazem.

## 0.13.0.7 — 2026-12-28

- **Star Citizen, peças da nave:** uma tela nova no botão Mais mostra as peças de fábrica da nave (escudo, quântico, energia, refrigeração, armas e radar), quanto a melhor peça à venda é superior, onde comprar mais barato e quanto custa trocar todas. A comparação usa um valor por tipo de peça e é sempre com a peça de fábrica, porque o jogo não informa o que você já trocou.
- **Star Citizen, rota e carga:** uma tela nova no fim do botão Mais mostra as quatro rotas de maior lucro para o espaço livre da nave e o seu dinheiro: o que comprar, onde vender, quanto a loja ainda compra e de quando é cada preço. Aparece na nave e a pé. Os preços são da comunidade (UEX) e as contas são feitas no seu computador; só o modelo da nave é enviado, para achar as peças dela na Star Citizen Wiki.

## 0.13.0.5 — 2026-12-24

**Star Citizen com a cara de cada nave:** o painel do celular muda sozinho conforme o fabricante: cores, formato das teclas e fundo lembram o cockpit dele. São 19, de RSI e Drake a Banu e Vanduul. As teclas ficam no mesmo lugar, o combate continua vermelho, e a cor que você escolheu para uma nave continua valendo.

- **Logotipo do fabricante** (16 dos 19): aparece grande quando você senta numa nave desligada (antes o celular mostrava só o nome) e na barra de baixo quando você desliga a nave sem se levantar.
- **Tecla Quântico:** um toque rápido entra no modo quântico; segurar aciona o salto, também direto do modo voo; um toque com ele ativo desliga.
- **Celular:** os textos agora dizem sempre "celular". Na busca das configurações, "telefone" continua achando.
- **Mais seguro no Wi-Fi:** o endereço usado pelo antigo pareamento por QR, que respondia sem chave, saiu. O celular continua pareando pelo cabo.
- **Corrigido:** o aviso de configurações perdidas dizia "Achamos uma cópia" mesmo sem nenhuma cópia guardada.

## 0.13.0.4 — 2026-12-24

**O programa agora se chama FrameLink também por dentro da pasta:** o arquivo é `FrameLink.exe`. A troca acontece sozinha na atualização, e os atalhos são acertados.

- **Se o Windows perguntar** se o FrameLink pode usar a rede, clique em **Permitir**. Ele pergunta por causa do nome novo do arquivo, e o Wi-Fi do celular depende disso. O cabo USB continua funcionando.
- **O ícone perto do relógio** pode voltar para o menu das setinhas; arraste de volta se quiser.
- **Licença própria:** o uso continua gratuito. As regras estão em `LICENCA.md`, e os avisos das partes de terceiros vão junto no programa e no app do celular.
- **HTML próprio:** os exemplos usam `framelink.on(...)`. Os que você já fez continuam funcionando.
- **Corrigido:** a janela das cópias mostrava a palavra "null" acima da lista.

## 0.13.0.3 — 2026-12-23

**Suas configurações não se perdem mais numa limpeza:**

- **Cópia automática:** depois de cada mudança, o FrameLink guarda uma cópia em `Documentos\FrameLink`: as 5 mais novas e a última de cada um dos 10 dias mais recentes. Ela tem páginas, atalhos, regras, teclas e ajustes. Os campos de senha, as chaves de acesso, as conexões com outros serviços e as imagens que você colocou ficam de fora. Uma senha digitada dentro de um atalho ou página pode ir junto.
- **Restaurar:** em **Início › Sistema › Cópia**, escolha uma data para voltar. Antes, o programa guarda as configurações de agora.
- **Arquivo apagado ou estragado:** se as configurações somem com o programa ligado, ele grava o arquivo de novo sozinho, com as chaves e o que o celular precisa para se conectar. Ícones, sons e imagens que você colocou não voltam. Se somem ou estragam com ele fechado, ele traz de volta a versão de antes da última mudança e avisa. E, se a pasta inteira sumir, ele não abre mais zerado sem dizer nada: avisa e oferece as cópias.

## 0.13.0.2 — 2026-12-23

**Três detalhes das configurações:** as perguntas da janela (excluir página, substituir tudo, remover) aparecem com o nome do FrameLink, e não mais "127.0.0.1:8765 diz"; o ícone do widget **E-mail** ficou desenhado como os outros (quase sumia no tema claro); e **Reverter** não apaga mais, por alguns segundos, o aviso de como o telefone está conectado.

**Importar páginas ficou mais seguro:** a pergunta "este arquivo tem widgets que rodam código" agora aparece também quando o arquivo esconde um comando atrás de um nome trocado ou um HTML dentro de uma pilha. Ela mostra cada comando em uma linha, até seis, conta os que não couberam e nunca passa da tela.

## 0.13.0.1 — 2026-12-23

As principais novidades desta versão:

**Salvar ficou mais seguro:** dois Salvar ao mesmo tempo (duas janelas abertas, ou um celular ganhando a sua confiança no meio) não apagam mais chaves e senhas um do outro. O que você muda enquanto um Salvar ainda está rodando fica no lugar certo. E, quando o programa grava mas não consegue ler de volta, a mensagem diz que salvou.

**Pedidos do Claude Code:** com a opção nova **Manter os pedidos esperando enquanto o celular está ausente**, um pedido que chega com o celular dormindo ou reconectando fica de pé até acabar o tempo de resposta (90 segundos, se você não mudou), e o celular o mostra quando volta. Vem desligada, em **Configurações › IA**.

**Tela do celular:** a faixa de mensagem pode ficar até duas vezes maior e ter as suas cores; na troca automática, cada página pode ter o seu tempo; e a vibração ao dar a volta nas páginas pode ser desligada. No editor de páginas, o fundo com as imagens do porta-retratos ganhou **Ajuste** e **Posição**.

**Som e música:** em **Música e mídia › Control Deck**, dá para tirar das listas as saídas de som que você não usa (o computador continua usando todas). O Mixer do OBS lista só o que tem som, e a letra sincronizada não mostra mais a linha da música anterior enquanto procura a da próxima.

**Relógio, clima e agenda:** num cartão estreito e com altura para isso, o relógio passa a data e o clima para duas linhas em vez de cortar, e há a opção de pôr os dois **Lado a lado** com a hora. A temperatura das peças do computador pode ter unidade própria, diferente da do clima. Agendas de até 32 MB abrem (antes, 8 MB).

**IA:** um widget de cotas pode esconder contas uma a uma. Entraram as cotas do StepFun, do Grok Build e das contas Codex Enterprise, e os pedidos de permissão do Antigravity no celular. O que precisa de chave ou de instalação vem desligado.

**Mais de um computador:** com o celular pareado com vários, uma faixa pode avisar que outro computador espera a sua resposta. Vem desligada, só funciona com o painel pelo Wi-Fi e nunca aparece por cima das teclas de um jogo. Para o Claude Code, ligue também **Manter os pedidos esperando** no outro computador.

**Também entrou:** cartões de NAS refeitos, o visual **Telinha com rosto** do mascote, a versão do app em **Todas as páginas** e a opção de abrir a tela de chamada quando um app do celular toca. Essa última vem desligada e não funciona com **Fixar o painel** ligado, porque o Android não deixa.

**Mudou:**

- Quatro opções saíram do cartão **Tela** e estão agora no **Modo noturno**: mostrar a tela noturna no escuro, mostrá-la quando o computador estiver inacessível, os minutos antes de ela aparecer e a mão por perto que a acorda. Elas valem mesmo com o Modo noturno desligado, como antes.
- Uma regra de bateria fraca sem aparelho escolhido vale também para a bateria do próprio computador, num notebook.
- O widget Smart Stack desenha um cartão só, sem uma moldura dentro da outra.

**Consertos:**

- **Tela do celular** usa duas colunas em janelas médias: a página ficou mais curta e sem espaço vazio.
- **Novidades:** a janela mostra só as notas do FrameLink, em português.
- **Teclas dos jogos livres:** o cartão grande de fim de sessão, os fogos da virada do ano e o mascote em tela cheia não cobrem mais as teclas do Star Citizen e do Helldivers 2.
- **Avançado:** um texto digitado para um item de uma lista não vai mais parar em outro, e uma regra, uma página ou um calendário criado na sua tela enquanto há texto esperando no Avançado não some mais ao salvar.
- **Início:** um segundo botão clicado enquanto o primeiro ainda é salvo também é salvo, em vez de voltar sozinho.
- **Comando de voz do Star Citizen:** quando o microfone quase não capta som e nada é entendido, o celular e o teste das Frases de voz dizem isso e o que fazer, em vez de só "Não entendi".
- **Webhooks:** a tela se atualiza sozinha sem tirar o foco do teclado dos botões, e um clique dado no meio da atualização não se perde mais.
- **Leitor de tela no celular:** os botões "Ficar" e "Ir agora", da troca automática de página, só são anunciados quando estão na tela.
- **Plugins:** um plugin que pede uma versão mais nova volta a ser barrado, com o aviso.
- **Instalador:** apaga os arquivos do app do celular das versões anteriores, que ficavam guardados a cada instalação.
- **Para quem instala pelo código-fonte:** os scripts de instalar e remover usam as pastas e o app do FrameLink.

## 0.12.0.1 — 2026-12-22

As principais novidades desta versão:

**Segurança:** um celular ligado no cabo USB pela primeira vez só é usado depois que você clica em **Confiar** no computador; a pergunta aparece nos Primeiros passos e no alto das configurações. O celular que você já usa continua valendo, sem fazer nada. Programas de outra conta do Windows não conseguem mais falar com o FrameLink, os pedidos de permissão da IA que aparecem no painel só podem ser respondidos pelo celular, e uma atualização só é instalada se bater com o arquivo de conferência da publicação. Uma agenda servida por este próprio computador (localhost) deixa de ser lida.

**Controlar o computador pela tela do celular:** no widget Câmera que mostra a tela do computador, a opção nova **Controlar este computador pela imagem ampliada** transforma a imagem em vídeo com mouse, teclado e copiar e colar. Vem desligada e precisa do ffmpeg instalado.

**IA:** a cota pode mostrar quanto **resta** em vez de quanto foi usado, em anel duplo ou barras; entraram o GitHub Copilot (cotas e sessões) e a conversa do OpenCode; o aviso de que a IA terminou pode ocupar a tela inteira; e há uma regra nova, "quando uma sessão de IA termina o trabalho". O Codex, o Grok e outros dizem também se foi com erro ou interrompida; o Claude Code, o Cursor e o Copilot dizem só que terminou.

**Widgets novos:** Teclado numérico e NAS (servidores TrueNAS e Unraid). No Mixer de aplicativos, dá para escolher pelo celular em que saída de som cada programa toca (no Windows, com o SoundVolumeView configurado). A letra da música ganhou quatro estilos, e os relógios mundiais acham a cidade pela busca.

**Tela do celular:** tamanho do texto do cartão de aprovação, cor do texto da tela noturna, clique ao tocar, botão Minimizar e um minuto de fogos na virada do ano, tudo em **Configurações › Tela do celular**. Um vídeo numa página da web do painel também pode ocupar a tela inteira. E, em **Celular e conexão**, a opção de o celular se reconectar sozinho quando o computador liga com ele já no cabo.

**Mudou:** o painel agora respeita a rotação do celular. Com a rotação automática desligada, ele fica no sentido em que o Android estiver; se abrir de cabeça para baixo, ligue a rotação automática.

**Consertos:** no editor de teclas do Star Citizen, a tecla escolhida pelo teclado não perde mais o lugar a cada 2 segundos; o menu das configurações cabe inteiro na janela, sem barra de rolagem; e o celular que não acha o computador diz o nome certo do programa.

**Vem junto a 0.11.7.9, que não saiu à parte:** o comando de voz passou a entender microfone com som baixo (de 39% para 99% dos comandos, com vozes gravadas), a escolha do microfone está também na tela Frases de voz, e o texto digitado em Avançado não se perde mais.

## Não publicada à parte: 0.11.7.9 — 2026-12-22

**Comando de voz com microfone baixo:** quando o som chegava baixo, o programa entendia poucos comandos e às vezes tomava conversa por comando. Agora ele leva cada fala ao volume que o reconhecimento conhece antes de decidir. Medido com vozes gravadas bem baixas: de 39% para 99% dos comandos certos. A resposta leva cerca de 0,1 s a mais.

**Microfone do comando de voz:** a escolha do microfone agora está também na tela **Frases de voz**, junto do teste, e diz qual é o padrão do Windows. O teste já usa o microfone escolhido, mesmo antes de salvar, e um microfone ligado ou desligado com a tela aberta aparece na lista na hora.

**Configurações › Avançado não perde mais o que você digita:** o texto editado conta como mudança e **Salvar** o aplica antes de gravar (antes dizia "Salvo" e o texto sumia, se você não tivesse clicado em Aplicar JSON). Um erro no texto é mostrado com a linha, e mudar algo em outra tela não apaga o que foi digitado.

**Consertos menores:** a busca das configurações não segura mais as letras enquanto você digita; os exemplos dentro dos campos aparecem inteiros em qualquer tamanho de janela, e os nomes das teclas do Star Citizen também; e o painel aberto de madrugada com a tela noturna desligada não mostra mais o relógio noturno por um segundo.

## 0.11.7.8 — 2026-12-22

**Star Citizen por voz:** segure a tecla **FALAR** na página do Star Citizen no celular, diga o comando e solte ("liga as luzes", "baixar trem de pouso", "pedir pouso"); ou, nas configurações, toque, fale e toque de novo. Você fala em português ou em inglês e o jogo executa a ação. São 158 comandos, cada um com as suas frases, que você muda, apaga ou cria em **Frases de voz**, com um botão para testar sem mandar nada ao jogo.

**Como funciona:** quem ouve é o microfone do computador, só enquanto a tecla está apertada, e o reconhecimento roda no próprio computador, sem internet; na primeira vez o programa baixa o motor de voz (Vosk) e a voz do idioma, conferidos antes de usar. Na dúvida ele não faz nada, principalmente entre um comando e o contrário dele, e "não desliga a nave" não desliga nada. Ejetar, autodestruir, saída de emergência e soltar carga nunca saem por voz. Vem desligado: **Configurações › Jogos › Star Citizen › Comando de voz**.

**Conserto:** com o jogo fechado, o celular não fica mais preso na página do Star Citizen; deslizar volta a trocar de página.

**Vem junto a 0.11.7.7, que não saiu à parte:** os avisos do programa (erros, estados, cartões de aprovação, regras) e os textos que ainda saíam em inglês no painel agora saem em português.

## Não publicada à parte: 0.11.7.7 — 2026-12-22

**O programa fala português também nos avisos:** as mensagens que o programa do PC manda para a janela e para o celular (erros, avisos, estados, títulos dos cartões de aprovação, avisos das regras) saíam em inglês e agora saem em português; são cerca de mil frases num arquivo só, e uma mensagem nova que ainda não tenha tradução é notada antes de cada versão.

**Também em português:** os textos que ainda estavam escritos em inglês no painel (há quanto tempo, relógio por extenso, frases do dia, estados do GitHub, do OBS e dos contêineres), os textos com que um widget novo começa ("Café", "Hoje", a lista de exemplo) e os das páginas de modelo. Os nomes de programas, músicas e pessoas, e o comando mostrado para aprovar, continuam letra por letra.

## 0.11.7.6 — 2026-12-22

**Configurações, uma tela por assunto:** cada item da lista lateral abre a própria tela, em vez de uma página comprida só; os cartões preenchem a janela em quantas colunas couberem, sem buracos; a busca acha tudo de qualquer tela, os editores também; barras de rolagem finas, e nenhuma ao lado da lista. "Páginas e atalhos" e "Regras e automação" saíram da lista: só repetiam os editores que estão abaixo. As mensagens que dizem onde fica uma opção dão o nome certo da tela e do cartão. Fechar a janela com mudança não salva pergunta antes; a busca aceita palavra sem acento e acha todos os campos; o campo de endereço de uma lista (feeds, câmeras, contas) nunca fica embaixo do botão Remover.

**Consertos:** um Salvar recusado abre a tela do campo que o impede; Ctrl+S e fechar a janela guardam um número que ainda está sendo digitado; dois cliques tiram uma linha, não duas; o widget Histórico de foco não faz mais todo Salvar falhar; procurar uma cidade e não escolher nenhuma não esvazia mais o Início; o Início nunca grava o que espera o Salvar em outra tela, e Atualizar pede esse Salvar antes; a regra aberta continua aberta depois de salvar; Reverter mantém o visual de todos os cartões; Salvar continua na janela enquanto uma atualização espera. O instalador, o menu da bandeja, as regras prontas e o que vem numa instalação nova estão em português.

## 0.11.7.5 — 2026-12-21

**Ícone novo do FrameLink:** o celular deitado como moldura, as barras do painel e um elo de corrente (programa, bandeja, instalador, app do celular e painel). **Editor de teclas do Star Citizen:** nada é gravado até o Salvar do alto da janela (ao lado de Abrir no telefone); Reverter descarta a mudança.

## 0.11.7.4 — 2026-12-21

**O pareamento é só pelo cabo:** parear pelo Wi-Fi com código QR (e "Colar um link de pareamento" no celular) saiu. O celular ligado uma vez pelo cabo USB recebe a chave e depois funciona também pelo Wi-Fi, sem o cabo.

## 0.11.7.3 — 2026-12-21

**O app agora se chama FrameLink** (github.com/SHIROSLAYER/framelink): o nome em todas as telas, o app do celular (com id novo no Android: o instalador põe o FrameLink no celular e tira o app antigo), a bandeja, o instalador e os atalhos dele. As configurações passam para %APPDATA%\FrameLink e %LOCALAPPDATA%\FrameLink na primeira vez (copiadas; as pastas antigas ficam como estavam). **Janela de configurações:** tela de início e lista lateral novas, um visual só para todos os cartões, tudo em português do Brasil (o inglês fica de reserva) e as regras em quatro blocos, com "Por que não agiu?". **Star Citizen:** teclas com tamanho próprio (grade de meia tecla), escolha da nave e a lista de teclas ao lado da prévia.

## Não publicada à parte: 0.11.7.2 — 2026-12-19

**Instalador:** um atalho na área de trabalho (já marcado). **Primeiros passos:** um passo para Jogos (a página de jogos e a regra dela; o Star Citizen preparado, com a telemetria no user.cfg e uma senha criada para cada PC) e um para o Clima (busca da cidade).

## 0.11.7.1 — 2026-12-19

**Primeira versão:** o widget do Star Citizen, o brilho suave, as configurações numa janela do programa e as atualizações vindas deste repositório (o programa avisa, e instalar é um toque).

