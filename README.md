# SessionBridge — versão de testes 0.5.3 (Windows) · 0.4.1 (Mac)

Produção musical a distância: quem hospeda roda a DAW (FL Studio, Ableton...) e recebe até 4 visitantes; quem visita vê a janela da DAW, ouve o master em estéreo, conversa por voz, câmera e chat e assume mouse e teclado quando recebe o controle. Funciona entre Windows e Mac, em qualquer combinação.

**Guia completo para produtores (o que é, instalação, primeira sessão e o que testar):** https://fgrhbtz.github.io/sessionbridge-teste/

## Baixar

| Sistema | Arquivo |
| --- | --- |
| Windows 10/11 | [SessionBridge-Setup.exe](https://github.com/fgrhbtz/sessionbridge-teste/releases/latest/download/SessionBridge-Setup.exe) |
| Mac com chip Apple (M1 a M4) | [SessionBridge-mac-arm64.dmg](https://github.com/fgrhbtz/sessionbridge-teste/releases/latest/download/SessionBridge-mac-arm64.dmg) |
| Mac Intel | [SessionBridge-mac-x64.dmg](https://github.com/fgrhbtz/sessionbridge-teste/releases/latest/download/SessionBridge-mac-x64.dmg) |
| Manual (3 páginas) | [Manual-SessionBridge.pdf](https://github.com/fgrhbtz/sessionbridge-teste/releases/latest/download/Manual-SessionBridge.pdf) |

Use a versão mais nova do seu sistema: **0.5.3 no Windows** e **0.4.1 no Mac** (os `.dmg` são os mesmos da 0.4.1; a versão nova do Mac sai em seguida). Para testar, os dois lados no Windows devem estar na 0.5.3. Mac (0.4.1) com Windows (0.5.3) na mesma sala ainda não foi testado.

O app ainda não é assinado:
- **Windows:** na tela azul, "Mais informações" › "Executar assim mesmo".
- **Mac:** botão direito no app › Abrir. No macOS 15: Ajustes do Sistema › Privacidade e Segurança › "Abrir Mesmo Assim".

## Como testar (em dupla)

1. Os dois instalam. Quem hospeda coloca o plugin SessionBridge no master da DAW (no Mac, antes clica em "Instalar plugin" no app).
2. Quem hospeda clica em "Hospedar" e manda o código de 6 letras.
3. O outro clica em "Entrar" e digita o código; quem hospeda aceita.
4. Liguem o microfone ("Ligar microfone"), de preferência com fone de ouvido, e produzam uns 15–20 minutos passando o controle de um para o outro.

A primeira conexão do dia pode levar até 1 minuto (o servidor está acordando).

## Novidades da 0.5.3 (Windows)

- **Conta WavBox:** "Entrar com o WavBox" no app. Sem plano pago, 1 hora por dia de sessão.
- **Sessão ligada à faixa:** o botão "Sessão ao vivo" do WavBox abre o app já hospedando, e o histórico da sessão fica na faixa.
- **Convite "só assistir":** quem recebe o convite público da faixa entra só para ver e ouvir.
- **Convidado pelo navegador:** dá para entrar numa sessão sem instalar nada, pelo link do convite.
- **Só a DAW:** quem hospeda manda só a janela da DAW, e o convidado a vê em tela cheia.
- **Sala que volta sozinha** depois de suspender o PC ou de uma queda curta de internet (até 30 min), com o mesmo código.
- **Idiomas:** português, inglês e espanhol.

## Novidades da 0.4.2 (Windows)

- **A setinha de quem visita voltou:** com o controle, você vê a sua setinha sobre o vídeo; o cursor de quem hospeda aparece em cinza com "QUEM HOSPEDA".
- **Qualidade do vídeo** (quem hospeda escolhe em "Tela compartilhada"): Automática (padrão), Alta, Média e Leve. A Automática começa em Média e baixa sozinha para Leve quando a conexão está lenta.
- **Menos atraso:** vídeo em até 24 quadros por segundo, sem acumular atraso quando a internet está lenta.

## Novidades da 0.4.1

- **Mouse próprio do visitante (Windows):** quem hospeda continua com o mouse livre enquanto o visitante mexe na DAW. Clique, clique direito e teclado do visitante não movem o seu mouse; arrastar, girar knob e rolar usam o seu mouse por um instante e o devolvem no mesmo lugar. Uma seta laranja com o nome do visitante mostra onde ele está. Para voltar ao jeito antigo: "Mouse do visitante" › "Compartilhado". No Mac continua compartilhado.
- **Conexão entre redes que bloqueavam a ligação direta:** quando precisa, a sessão passa por um servidor de apoio (TURN). Se antes não conectava com alguém, tente de novo.
- **Pedido de entrada no widget:** Aceitar e Recusar sem abrir a janela principal.
- **A DAW coberta por outra janela não fica mais preta** para quem visita.
- Avisos claros quando a conexão não fecha, quando cai e quando quem hospeda tira alguém da sala; o chat não duplica mais ao entrar de novo.

## Novidades da 0.4

- **Grupos:** até 4 visitantes na mesma sala, com o mesmo código. Todos veem a DAW e ouvem o master; um controla por vez, e os pedidos de controle entram numa fila. A voz é em grupo e o chat mostra quem escreveu.
- **Câmeras:** cada um pode ligar a câmera e ver os outros em miniatura (começa desligada).
- **Só a DAW:** quem visita vê e comanda só a janela da DAW escolhida por quem hospeda, nunca o resto do computador.
- **Trava do controle:** esbarrar no mouse não tira mais o controle de quem visita; quem hospeda retoma com Ctrl+Shift+Espaço (Control no Mac) ou com "Retomar controle".
- **Widget flutuante:** quem hospeda ganha uma lingueta na borda direita da tela, por cima da DAW, com a sala, o controle, o microfone, a câmera e o "Gravar".
- **Gravar:** grava a janela da DAW e o master num MP4 em Vídeos › SessionBridge.
- **Visual novo:** o app, o widget e o plugin agora seguem a mesma identidade do guia e do manual.
- A sala não cai mais sozinha depois de 15 minutos sem ninguém entrar.

## Novidades da 0.3

- Bloco "Licença" na tela inicial. Nesta versão de testes tudo é liberado; no futuro, com chave de licença o uso é livre e sem chave é 1 hora por dia.

## Novidades da 0.2

- Conversa por voz entre os dois produtores, com redução de eco e ruído, separada do master.
- Chat de texto no app.
- Mac: botão "Instalar plugin" no próprio app.

Este repositório só distribui os instaladores e o guia; o código do projeto é privado.
