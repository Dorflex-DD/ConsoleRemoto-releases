# Console Remoto para Windows

Compartilhe uma porta serial ou um equipamento de rede com o técnico pelo TCPExec. Você escolhe os equipamentos e confirma o pedido de acesso no seu computador.

**[Baixar a versão portátil v2.0.5](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/download/v2.0.5/ConsoleRemoto_v2.0.5_executavel_sem-runtime.zip)** · [Download pelo GitLab](https://gitlab.com/fabioffg/ConsoleRemoto/-/releases/v2.0.5/downloads/ConsoleRemoto_v2.0.5_executavel_sem-runtime.zip) · [Novidades](CHANGELOG.txt) · [Verificar o arquivo](SHA256.txt)

Windows 10 e 11 de 64 bits. O programa funciona sem instalação e sem .NET. O uso requer [autorização escrita do titular](LICENSE).

![Janela do Console Remoto com equipamento de laboratório local](telas/console-remoto-2.0.5.png)

## Qual arquivo abrir?

Extraia o ZIP em uma pasta nova. As duas edições estão no mesmo pacote.

| Executável | Quando usar |
| --- | --- |
| `ConsoleRemoto.exe` | Para porta serial, SSH, Telnet ou RDP |
| `ConsoleRemotoSerial.exe` | Para atendimento apenas pelo cabo de console |

## Iniciar um atendimento

1. Em **Escutar em**, selecione o endereço da interface desejada. O padrão `127.0.0.1` aceita apenas conexões deste computador.
2. Clique em **Adicionar**, informe o destino e marque os equipamentos que deseja compartilhar.
3. Clique em **Iniciar servidor**. Envie o endereço e o código apenas ao técnico de confiança.
4. Confira a origem do pedido antes de autorizar. Ao terminar, clique em **Parar servidor** para encerrar o acesso e cancelar as autorizações.

**Arquivo > Salvar preferências** guarda os cadastros no perfil do Windows. A lista reabre desmarcada. A versão atual não importa as configurações antigas. Pressione **F1** para consultar a ajuda.

Para usar uma Central remota, configure a chave de registro no cliente e no servidor. Use um certificado confiável para o nome da Central. O pacote contém apenas os aplicativos do cliente.

© 2024–2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
