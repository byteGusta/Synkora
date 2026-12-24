<p align="center"><img src="synkora.png" width="340" alt="Synkora"></p>

# Synkora 1.0.0

**Distâncias diferentes. O mesmo momento.**

Junte até quatro pessoas para assistir a um filme, mostrar uma partida ou compartilhar uma janela com áudio. Qualquer participante pode transmitir. Com o controle compartilhado, até quem está assistindo pode pausar o vídeo para todo mundo.

**100% grátis, sem anúncios e sem assinatura.** Entre com um apelido ou crie uma conta para levar suas preferências a outro dispositivo.

## Downloads oficiais

| Escolha | Como usar |
| --- | --- |
| [Windows x64 com atualizador](https://github.com/byteGusta/DuoPlay/releases/download/v1.0.0/Synkora-Windows.zip) | Extraia tudo em uma pasta permanente e abra **Abrir-Synkora.exe**. O programa verifica atualizações ao abrir. |
| **[Extensão do navegador](https://github.com/byteGusta/DuoPlay/raw/refs/heads/main/downloads/Synkora-Controle-1.0.0.zip)** | Recomendada para transmitir e controlar uma guia. Também serve para assistir. Dispensa o executável. |
| [HTML independente](https://github.com/byteGusta/DuoPlay/raw/refs/heads/main/downloads/Synkora-HTML-1.0.0.zip) | Extraia e abra Synkora.html no navegador do computador. |
| [Windows x64 portátil](https://github.com/byteGusta/DuoPlay/raw/refs/heads/main/downloads/Synkora-Windows-1.0.0-Portatil.zip) | Extraia e abra Synkora.exe com o Microsoft Edge instalado. Atualização manual. |

[Conferir os códigos SHA-256 dos downloads manuais](downloads/SHA256SUMS.txt) · [Licença do PeerJS](LICENSE-PeerJS.txt)

A extensão, o HTML avulso e a versão portátil são atualizados manualmente. Se você já usa **Abrir-DuoPlay.exe** com o atualizador da byteGusta, abra o mesmo atalho para receber o Synkora. Gerenciar.cmd permite localizar os arquivos instalados pela opção 5. A assinatura do pacote é conferida pelo atualizador. O programa para Windows não tem assinatura Authenticode e pode gerar um aviso do SmartScreen. Distribuímos o Synkora neste repositório da byteGusta. O nome anterior, DuoPlay, permanece no endereço para manter o canal de atualização dos usuários antigos.

## Instalar a extensão

1. Extraia o ZIP em uma pasta permanente.
2. Abra a página de extensões do navegador. No Opera GX, digite `opera://extensions` na barra de endereço. No Chrome, use `chrome://extensions`. No Edge, use `edge://extensions`.
3. Ative o modo do desenvolvedor e escolha a opção de carregar uma extensão sem compactação. Selecione a pasta **Synkora-Controle** que contém o arquivo manifest.json.
4. Abra o vídeo e clique no ícone do Synkora nessa guia. Quem vai assistir pode abrir a extensão a partir de uma página comum.

Para atualizar uma instalação manual, substitua os arquivos na mesma pasta e recarregue a extensão na página de extensões. Desative cópias antigas.

## Primeira sessão

1. Escolha um apelido, clique em **Criar sala** e envie o código em particular para até três pessoas. Use o Synkora em todos os dispositivos. As salas do DuoPlay antigo são separadas.
2. Confira o código pessoal de cada visitante antes de aceitar. Apelidos podem se repetir. Se o anfitrião sair, a sessão termina.
3. Selecione **Transmitir guia do filme**, **Transmitir tela** ou **Abrir vídeo**. Para transmitir com áudio isolado, prefira uma guia com som. Cada espectador pode ajustar a qualidade. Com a sala cheia, comece em 720p a 30 FPS.
4. Para compartilhar o controle de uma guia, quem transmite precisa abrir o Synkora pelo ícone da extensão nessa guia e marcar a autorização. Desmarque para revogar. Para arquivos de vídeo compatíveis abertos no app, o controle é compartilhado automaticamente.

O **Modo cinema** exibe a prévia em tela cheia para quem transmite uma guia. Mova o mouse para mostrar os controles. Esc volta à sala. O navegador pode exibir seus próprios indicadores de compartilhamento.

## Chat e apoio

A coroa identifica o anfitrião, a tela rosa indica quem está transmitindo e o ícone verde mostra quem pode pausar e dar play. O aviso de digitação desaparece após cerca de cinco segundos sem atividade. Minimize a conversa pelo botão de menos. No Windows, use **Win + .** para escolher emojis.

Se o Synkora fez parte da sua noite, indique o app a um amigo. Quem quiser também pode contribuir por Pix em **Apoiar o Synkora**. Todas as funções estão disponíveis sem pagamento.

## Privacidade e permissões

- **Conta opcional.** O serviço sincroniza apelido, qualidade de transmissão, som e volume. Guarda um verificador de senha, informações de sessão e contadores temporários de tentativas. Sem e-mail ou recuperação de senha. Use uma senha exclusiva. Em aparelhos compartilhados, use **Sair da conta**.
- **Sessão.** Lembrar usuário preenche o nome neste aparelho. Manter conectado conserva a sessão por até 30 dias. Sem essa opção, a sessão vale por até 24 horas na aba. Programa, HTML e extensão têm sessões separadas.
- **Sala.** O serviço de contas não armazena IP, salas, códigos, conversas ou vídeos. Provedores de rede podem processar IPs e registros técnicos. Conexões WebRTC podem revelar endereços de rede entre participantes, inclusive durante a solicitação de entrada. Compartilhe o código somente com pessoas de confiança.
- **Mensagens.** Cada janela mantém em memória até 150 mensagens recebidas desde a entrada. Os participantes podem copiar o que veem.
- **Extensão.** O acesso à guia selecionada permite capturar som e imagem e executar os comandos de reprodução autorizados. A extensão também se comunica com o serviço de contas. Pare a transmissão antes de navegar para outro site na guia compartilhada. Ao transmitir um monitor, tudo que aparecer nele pode ser visto.

O Synkora não fornece conteúdo. Compartilhe apenas o que tiver autorização para transmitir. A captura, o áudio e o controle dependem do navegador e das permissões da fonte.

© 2026 byteGusta. Aplicativo gratuito de código fechado. A byteGusta reserva os direitos sobre seu código próprio. Os componentes de terceiros seguem suas respectivas licenças.
