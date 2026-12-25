# Privacidade do Synkora

**byteGusta · 24 de dezembro de 2026**  
Esta página cobre o Synkora para navegador e computador, a extensão de controle e o bot do Discord. O programa é gratuito, sem anúncios e sem venda de dados dos participantes.

## Durante a sessão

- **Sala independente.** Você escolhe um apelido e usa um código de sala. Ao solicitar entrada, o anfitrião recebe a identificação do participante. Os dados da sala circulam entre os participantes via WebRTC. O serviço de sinalização PeerJS ajuda a estabelecer as conexões. Outros participantes e provedores de rede podem ter acesso a endereços IP.
- **Discord.** O bot processa o nome de exibição, os identificadores de usuário, canal e servidor e a presença na chamada. O convite vale dois minutos e só pode ser usado uma vez. O navegador ou a extensão envia o identificador do convite ao serviço Synkora para confirmar a entrada e recebe uma credencial temporária. O bot mantém convites, participantes e sessões em memória. A saída detectada da chamada, o encerramento da sala ou a perda prolongada da conexão revogam o acesso.
- **Chat e transmissão.** Nome, texto, emojis, indicação de digitação, estado do player, imagem e áudio escolhidos para compartilhar são enviados aos demais participantes conforme o uso. O aviso de digitação comunica ao grupo se alguém está digitando, sem transmitir o rascunho por esse recurso. Os pedidos de pausa, reprodução e ajuste de qualidade circulam entre os participantes para controlar a sessão. Cada janela mantém até 150 mensagens em memória. O Synkora não grava a transmissão no servidor do bot. Outros participantes podem fazer suas próprias cópias.

## Permissões da extensão

Clicar no ícone vincula a guia selecionada ao Synkora. O título identifica a guia na interface local. A extensão consulta o endereço da guia para verificar se a captura é compatível. Ao vincular o controle, compara a origem e o caminho da página para interromper o controle se a página mudar. Essa verificação ocorre no dispositivo e não cria uma lista das páginas visitadas. A extensão permite capturar a guia em navegadores compatíveis. Ao autorizar o controle, um script na guia identifica o vídeo, verifica o estado da reprodução e responde aos pedidos de pausa e reprodução. Desmarque a autorização para revogar o controle. Pare a transmissão antes de navegar para outra página. O compartilhamento de uma janela ou tela pode mostrar notificações e outras informações.

## Conta opcional

No modo independente, o serviço de contas recebe as credenciais para cadastro e autenticação. Mantém apelido, verificador de senha, sessões, contadores temporários de tentativas e preferências de qualidade, som e volume. Códigos de sala, IPs, vídeos e conversas não são gravados no perfil. Lembrar usuário grava o apelido neste dispositivo. A sessão pode durar até 24 horas na aba ou até 30 dias se você escolher manter a conexão. Sair da conta encerra a sessão. Limpar os dados locais remove as informações deste navegador, mas não exclui a conta no servidor.

## Serviços e contato

Discord, Northflank, serviços de autenticação, sinalização e rede podem processar registros técnicos de acordo com suas políticas. Ao escolher o link de apoio, você abre o serviço externo de pagamentos. Nenhuma contribuição é necessária para utilizar o programa.

Para falar com [byteGusta](https://github.com/byteGusta), use o contato de suporte informado na loja ou [abra uma solicitação geral no projeto](https://github.com/byteGusta/Synkora/issues). As solicitações públicas são visíveis a outras pessoas. Nunca publique dados pessoais, senhas, convites ou tokens. Para tratar dados de conta, solicite primeiro um canal privado.
