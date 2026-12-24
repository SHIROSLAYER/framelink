<h1 align="center">FrameLink</h1>

<p align="center"><b>Um celular Android velho vira um painel para o seu computador.</b><br>
Uso do PC, música, controles de toque, sessões de IA e jogos, pelo cabo USB ou pelo Wi-Fi.<br>
Para Windows. Sem root, sem conta e sem nuvem: tudo fica entre o seu PC e o seu celular.</p>

<p align="center">
  <a href="https://github.com/SHIROSLAYER/framelink/releases/latest"><b>Baixar</b></a> ·
  <a href="#como-instalar"><b>Como instalar</b></a> ·
  <a href="#star-citizen"><b>Star Citizen</b></a> ·
  <a href="#de-onde-vem"><b>De onde vem</b></a>
</p>

<p align="center">
  <img src="docs/readme/framelink.gif" width="888" alt="O FrameLink no celular: página inicial, uso do PC, atalhos e o painel do Star Citizen recebendo o comando de voz baixar trem de pouso">
</p>

O FrameLink tem duas partes: um **programa no Windows**, que fica na bandeja do relógio, e um **app no Android**, que
ocupa a tela inteira do celular. O programa lê o que acontece no computador e o celular mostra, com botões que você
toca para agir no PC. Você monta as páginas do painel num editor visual: **169 widgets**, **36 templates**, várias
páginas e prévia na hora.

## O que dá para fazer

| Para quê | O que aparece no celular |
|---|---|
| **Acompanhar o PC** | Processador, placa de vídeo, memória, discos, rede e ping; gráficos e controle de processos |
| **Jogos** | Biblioteca de jogos com capas, desempenho durante o jogo e um painel próprio para o **Star Citizen**, com as teclas da nave que você está pilotando |
| **Controles de toque** | Atalhos de programas e sites, combinações de teclas e macros; volume por programa, microfone, mídia e OBS |
| **Dia a dia** | O que está tocando, rádios, relógios, clima, agenda, notas, listas, pomodoro e temporizadores |
| **IA** | Cotas e sessões do Claude Code, Codex e outros; aprovar ou negar pedidos de permissão pelo celular |
| **Automação** | Regras que reagem ao que acontece no PC, webhooks, MQTT e Home Assistant |

### No celular

<table>
  <tr>
    <td width="50%"><img src="docs/readme/inicio.png" alt="Página inicial com relógio, clima, música e uso do PC"><br><sub><b>Início:</b> relógio, clima, música e uso do PC</sub></td>
    <td width="50%"><img src="docs/readme/sistema.png" alt="Gráficos do processador, da placa de vídeo, da memória e da rede"><br><sub><b>Sistema:</b> processador, placa de vídeo, memória e rede</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/atalhos.png" alt="Botões de atalho para programas e ações do PC"><br><sub><b>Atalhos:</b> programas e ações do PC a um toque</sub></td>
    <td width="50%"><img src="docs/readme/star-citizen.png" alt="Painel do Star Citizen com as teclas da nave"><br><sub><b>Star Citizen:</b> as teclas e os dados da nave</sub></td>
  </tr>
</table>

### No computador

<table>
  <tr>
    <td width="50%"><img src="docs/readme/config-inicio.png" alt="Tela de Início da janela do FrameLink"><br><sub><b>Início:</b> o essencial em uma tela</sub></td>
    <td width="50%"><img src="docs/readme/config-paginas.png" alt="Editor de páginas do FrameLink"><br><sub><b>Páginas:</b> monte o painel arrastando os widgets</sub></td>
  </tr>
</table>

## Star Citizen

O FrameLink já tem um pé dentro do Star Citizen: o celular vira um painel de toque para a nave, no estilo de um
**Stream Deck**, e também aceita **comando de voz**.

- **Teclas da nave no celular:** energia, motores, escudos, armas, trem de pouso, luzes e outras. As teclas mostram o
  estado lido do jogo (ligado, desligado, recolhido).
- **Páginas por modo:** voo, combate, quântico, mineração, salvamento, escaneamento e reabastecimento, além das teclas
  de quando você está a pé.
- **Dados do voo:** escudos, casco, combustível quântico, altitude, velocidade e destino do salto.
- **Comando de voz:** segure **FALAR** no celular, diga "baixar trem de pouso" ou "liga as luzes" e solte. Quem ouve é o
  microfone do PC. São 158 comandos, em português ou inglês, com frases que você pode mudar. O reconhecimento roda no
  seu PC, sem internet; só é preciso baixar a voz do idioma uma vez, no botão **Baixar** (cerca de 50 MB).
- **Editor de teclas:** escolha a ordem e o tamanho de cada tecla, e a cor do conjunto, para uma nave, um fabricante ou
  todas as naves.

<p align="center">
  <img src="docs/readme/config-teclas.png" width="760" alt="Editor de teclas por nave, com a prévia do celular">
</p>

O comando de voz é novo, ainda está em ajuste e vem desligado. Com o painel do Star Citizen já ligado, ative em
**Configurações › Jogos › Star Citizen › Comando de voz**. Ejetar, autodestruir, saída de emergência e soltar carga nunca saem por voz.

<sub>Projeto de fã, sem ligação com a Cloud Imperium Games. Nas imagens do README, os dados da nave, a resposta ao comando de voz, a música, a cidade e os nomes do PC e do celular são de exemplo.</sub>

## O que este projeto tem de próprio

- **Janela de configurações nova:** tela de Início com o essencial, menu lateral, Primeiros passos guiados, um visual
  só para todos os cartões e tudo em **português do Brasil**.
- **Regras mais fáceis de entender:** cada regra em quatro blocos (frase, *Se*, *Então*, *Quando vale*) e um botão
  **"Por que não agiu?"** que mostra o motivo lido do programa.
- **[Star Citizen](#star-citizen):** painel de toque com as teclas da nave, telemetria local e comandos por voz.
- **Instalação em um passo:** o instalador já traz o app do celular e o instala pelo cabo, sem baixar nada.
- **Atualizações** saem daqui (deste repositório): o programa avisa, e instalar é um toque.

## Como instalar

Você precisa de:

- um PC com **Windows 10 ou 11 (64 bits)**;
- um celular **Android 5 ou mais novo** (o 6 ou mais novo é melhor);
- um cabo USB de dados e a **depuração USB** ligada no celular (Opções do desenvolvedor). Depois de ligar pelo cabo,
  dá para usar também pelo Wi-Fi.

Passos:

1. Baixe o **`FrameLink-<versão>-win-x64-setup.exe`** na página de [versões](https://github.com/SHIROSLAYER/framelink/releases/latest)
   e abra. Não pede senha de administrador (só a instalação opcional do ADB e dos sensores pede, uma vez).
2. Ligue o celular no PC pelo cabo e aceite a depuração USB quando o celular perguntar.
3. Na janela do FrameLink, vá em **Primeiros passos** e clique em **Confiar** quando ele perguntar se o celular é seu.
   Depois ele instala o app no celular, liga o painel e mostra o que falta.

As configurações ficam em `%APPDATA%\FrameLink` e o programa em `%LOCALAPPDATA%\FrameLink\app`. O FrameLink guarda
cópias das configurações em `Documentos\FrameLink`, sem os campos de senha e as chaves de acesso, e se oferece para trazê-las de
volta se a pasta for apagada. Uma senha digitada dentro de um atalho ou página pode ir junto. Quem usava o
PhoneBox desta mesma página: na primeira vez, o FrameLink copia as configurações antigas e troca o app do celular
pelo novo.

## Segurança e privacidade

- O celular recebe os dados do seu PC: pelo cabo, ou pelo Wi-Fi da sua casa com conexão cifrada e uma chave de pareamento.
- Direto na internet o celular só busca o clima e as imagens e páginas da web que você puser no painel.
- Um celular novo no cabo só é aceito depois que você clica em **Confiar** no PC.
- O celular só pede **ações conhecidas** ao PC (nunca um comando, caminho ou endereço para o PC executar).
- Nada vai para a nuvem. Integrações (Discord, Home Assistant, Spotify e outras) só ligam se você configurar.

## De onde vem

O FrameLink é um **fork do [PhoneBox](https://github.com/ersinkoc/phonebox)**, criado por **Ersin KOÇ** e
publicado sob a licença MIT. A base (o programa, o app, os widgets e as integrações) é trabalho dele; este repositório
acrescenta as mudanças listadas acima e é mantido à parte. A documentação detalhada de
cada integração, em inglês, está na [página do PhoneBox](https://github.com/ersinkoc/phonebox/blob/main/docs/GUIDE.md).
Esta página traz o programa pronto para baixar e as novidades de cada versão.

## Licença

MIT — veja [LICENSE](LICENSE). Os avisos de terceiros estão em [THIRD-PARTY-NOTICES.txt](agent/PhoneBox.Agent/THIRD-PARTY-NOTICES.txt).
