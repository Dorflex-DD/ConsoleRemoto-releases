# Console Remoto para Windows

Compartilhe uma porta serial ou um equipamento de rede com o técnico pelo TCPExec. Você cadastra os equipamentos e confirma o pedido de acesso no seu computador.

**[Baixar a versão portátil v2.0.11](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/download/v2.0.11/ConsoleRemoto_v2.0.11_executavel_sem-runtime.zip)** · [Download pelo GitLab](https://gitlab.com/fabioffg/ConsoleRemoto/-/releases/v2.0.11/downloads/ConsoleRemoto_v2.0.11_executavel_sem-runtime.zip) · [Novidades](CHANGELOG.txt) · [Verificar o arquivo](SHA256.txt)

Windows 10 e 11 de 64 bits. O programa funciona sem instalação e sem .NET. O uso requer [autorização escrita do titular](LICENSE).

**Novidades da v2.0.11** — Tela medida em grade, com margens, espaços e alturas iguais. Servidor bore próprio e Central própria viraram uma opção só, **Servidor próprio**, com a escolha bore ou Central ao lado do endereço. O **Ver tela** já funciona com o Liberar tela do TCPDesk a partir da 3.1.52.

**Da v2.0.10** — O Pinggy volta a conectar, a janela pode ser aumentada, todo equipamento cadastrado fica liberado sem marcar e chegou o **Ver tela**, para acompanhar a imagem que o técnico libera, como a área de trabalho remota (RDP).

![Console Remoto v2.0.11 na edição Completa com o servidor parado](telas/console-remoto-2.0.11.png)

[Ver a tela da edição Serial](telas/console-remoto-serial-2.0.11.png) · [Ver a opção Pinggy](telas/console-remoto-pinggy-2.0.11.png)

## Qual arquivo abrir?

Extraia o ZIP em uma pasta nova. As duas edições estão no mesmo pacote.

| Executável | Quando usar |
| --- | --- |
| `ConsoleRemoto.exe` | Para porta serial, SSH, Telnet ou RDP |
| `ConsoleRemotoSerial.exe` | Para atendimento apenas pelo cabo de console |

## Iniciar um atendimento

1. Em **Como o técnico chega**, escolha o endereço de escuta. O padrão `127.0.0.1` aceita apenas conexões deste computador.
2. Clique em **Adicionar** e informe o destino. Todo equipamento da lista fica liberado para o técnico; para tirar um, use **Remover**.
3. Para acesso externo, marque **Também pela internet** e escolha o serviço. Clique em **Iniciar servidor** e aguarde o endereço em **Passe para o técnico**. Use **Copiar os dois** e envie os dados apenas ao técnico de confiança.
4. Confirme o pedido com o técnico antes de autorizar. Ao terminar, clique em **Parar servidor** para encerrar o acesso e cancelar as autorizações.

A janela pode ser aumentada: a área de **Atividade** cresce junto e mostra mais linhas.

## O que aparece em Atividade?

A conexão do técnico com o Console exige TLS. O trecho do Console até o equipamento usa o protocolo escolhido. A tela confirma a negociação TLS e mostra o IP de origem em conexões diretas ou quando a Central o informa. Um serviço público pode ocultar esse IP.

**Proteja o código de acesso.** O endereço e o código aparecem juntos enquanto o servidor está ativo. Evite compartilhar capturas dessa tela. Parar o servidor remove o resumo. Para gerar outro código, feche e abra o aplicativo.

## Preferências e acompanhamento

**Arquivo > Salvar preferências** guarda os cadastros, a porta e os endereços do Servidor próprio (bore e Central) no perfil do Windows. A versão atual não importa as configurações antigas. Pressione **F1** para consultar a ajuda.

**Ver console** e **Ver tela** ficam disponíveis quando o técnico libera a visualização em uma versão compatível. Ver console mostra o texto do terminal; Ver tela mostra a imagem da tela do técnico, como a área de trabalho remota (RDP). As duas janelas são somente leitura.

## Acesso pela internet

**Também pela internet** oferece três opções. O aplicativo não troca de serviço se houver falha.

- **bore.pub** é a opção inicial quando não existe Servidor próprio configurado. Se não responder, pare o servidor e escolha outro serviço.
- **Pinggy** usa o recurso Cliente OpenSSH do Windows. Cada conexão dura no máximo 60 minutos. Se a conexão cair ou o tempo acabar, pare e inicie o servidor, aguarde o endereço novo e clique em **Copiar os dois**. O código pode permanecer igual enquanto o aplicativo estiver aberto. Para trocar o código, feche o aplicativo e abra novamente.
- **Servidor próprio** usa um servidor da sua organização. Ao lado do endereço, escolha **bore** ou **Central**. No bore, informe `servidor` ou `servidor:porta`; sem porta, o aplicativo usa a 7835. Na Central, informe `servidor:porta` e use a chave de registro da sua organização. Se já houver uma Central configurada, ela vem marcada.

Nos serviços públicos, o tráfego da sessão passa pelo provedor selecionado. O Console mantém o código e exige aprovação local a cada novo acesso público. Compartilhe os dados somente com o técnico de confiança. A opção Pinggy usa a conexão do próprio usuário com o serviço e está sujeita aos [termos do provedor](https://pinggy.io/terms_of_service/).

Para usar a Central no Servidor próprio, configure a chave de registro no cliente e no servidor. Use um certificado confiável para o nome da Central. O pacote contém apenas os aplicativos do cliente.

© 2024–2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
