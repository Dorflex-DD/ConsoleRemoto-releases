# Console Remoto para Windows

Compartilhe uma porta serial ou um equipamento de rede com o técnico pelo TCPExec. Você escolhe os equipamentos e confirma o pedido de acesso no seu computador.

**[Baixar a versão portátil v2.0.7](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/download/v2.0.7/ConsoleRemoto_v2.0.7_executavel_sem-runtime.zip)** · [Download pelo GitLab](https://gitlab.com/fabioffg/ConsoleRemoto/-/releases/v2.0.7/downloads/ConsoleRemoto_v2.0.7_executavel_sem-runtime.zip) · [Novidades](CHANGELOG.txt) · [Verificar o arquivo](SHA256.txt)

Windows 10 e 11 de 64 bits. O programa funciona sem instalação e sem .NET. O uso requer [autorização escrita do titular](LICENSE).

![Janela do Console Remoto com equipamento de laboratório local](telas/console-remoto-2.0.7.png)

## Qual arquivo abrir?

Extraia o ZIP em uma pasta nova. As duas edições estão no mesmo pacote.

| Executável | Quando usar |
| --- | --- |
| `ConsoleRemoto.exe` | Para porta serial, SSH, Telnet ou RDP |
| `ConsoleRemotoSerial.exe` | Para atendimento apenas pelo cabo de console |

## Iniciar um atendimento

1. Em **Escutar em**, selecione o endereço da interface desejada. O padrão `127.0.0.1` aceita apenas conexões deste computador.
2. Clique em **Adicionar**, informe o destino e marque os equipamentos que deseja compartilhar.
3. Para acesso externo, marque **Pela internet** e escolha o serviço. Clique em **Iniciar servidor** e aguarde o endereço. Use **Copiar endereço e código** e envie os dados apenas ao técnico de confiança.
4. Confira a origem do pedido antes de autorizar. Ao terminar, clique em **Parar servidor** para encerrar o acesso e cancelar as autorizações.

**Arquivo > Salvar preferências** guarda os cadastros no perfil do Windows. A lista reabre desmarcada. A versão atual não importa as configurações antigas. Pressione **F1** para consultar a ajuda.

**Ver console** fica disponível quando o técnico libera a visualização em uma versão compatível. A janela é somente leitura.

**Pela internet** oferece três opções. O aplicativo não troca de serviço se houver falha.

- **bore.pub** é a opção inicial quando não existe Central configurada. Se estiver indisponível, pare o servidor e escolha outro serviço.
- **Pinggy** usa o recurso Cliente OpenSSH do Windows. A sessão gratuita dura até 60 minutos. Se a conexão cair ou o tempo acabar, pare e inicie o servidor. Aguarde o endereço novo e clique em **Copiar endereço e código**. A escolha vale para a janela atual. O código pode permanecer igual enquanto o aplicativo estiver aberto. Para trocar o código, feche o aplicativo e abra novamente.
- **Central própria** usa o endereço e a chave de registro da sua organização. Ela continua pré-selecionada se já estiver configurada.

Nos serviços públicos, o tráfego da sessão passa pelo provedor selecionado. O Console mantém o código e exige aprovação local a cada novo acesso público. Compartilhe os dados somente com o técnico de confiança. A opção Pinggy usa a conexão do próprio usuário com o serviço e está sujeita aos [termos do provedor](https://pinggy.io/terms_of_service/).

Para usar uma Central própria, configure a chave de registro no cliente e no servidor. Use um certificado confiável para o nome da Central. O pacote contém apenas os aplicativos do cliente.

© 2024–2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
