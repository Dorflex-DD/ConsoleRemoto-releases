# Console Remoto para Windows

Compartilhe portas seriais e equipamentos de rede com um técnico. Você escolhe os equipamentos e autoriza o acesso no seu computador.

## Baixar o Console Remoto v2.0.12

**[Baixar o ZIP pelo GitHub](https://github.com/Dorflex-DD/ConsoleRemoto-releases/releases/download/v2.0.12/ConsoleRemoto_v2.0.12_executavel_sem-runtime.zip)** · **[Baixar o mesmo ZIP pelo GitLab](https://gitlab.com/fabioffg/ConsoleRemoto/-/releases/v2.0.12/downloads/ConsoleRemoto_v2.0.12_executavel_sem-runtime.zip)**

Windows 10 e 11 de 64 bits · Portátil · Sem instalação · Duas edições no mesmo ZIP

**Reconexão com o [TCPDesk 3.1.58](https://github.com/Dorflex-DD/TCPDesk-releases/releases/tag/v3.1.58)** — Quando o aviso mencionar reconexão, a primeira aprovação vale para a mesma sessão do técnico. O código de acesso e o TLS continuam obrigatórios. Atualize os dois aplicativos para usar esse recurso.

Em [Ajuda > Sobre](telas/console-remoto-sobre-2.0.12.png), consulte novas versões, veja o histórico ou entre em contato com o autor.

[Notas da versão](CHANGELOG.txt) · [Conferir o SHA-256](SHA256.txt) · [Licença de uso](LICENSE)

## Qual arquivo abrir?

| Edição | Abra este arquivo | Equipamentos e conexões |
| --- | --- | --- |
| **Completa** | `ConsoleRemoto.exe` | Porta serial, SSH, Telnet e área de trabalho remota (RDP) |
| **Serial** | `ConsoleRemotoSerial.exe` | Somente portas seriais |

![Edição Completa com o servidor parado e os campos de endereço e código](telas/console-remoto-2.0.12.png)

[Ver a edição Serial](telas/console-remoto-serial-2.0.12.png) · [Ver a configuração do Pinggy](telas/console-remoto-pinggy-2.0.12.png)

## Como iniciar um atendimento

1. Clique em **Adicionar** e cadastre os equipamentos. **O técnico poderá acessar todos os itens da lista após a autorização.** Use **Remover** para excluir o que não deseja compartilhar.
2. Em **Como o técnico chega**, escolha a interface para acesso pela rede local. O endereço `127.0.0.1` aceita conexões locais apenas deste computador. Para acesso externo, marque **Também pela internet** e escolha um serviço.
3. Clique em **Iniciar servidor**. Aguarde o endereço e o código em **Passe para o técnico**. Clique em **Copiar os dois** e envie os dados somente ao técnico de confiança.
4. Confira a solicitação antes de autorizar. **Parar servidor** interrompe o acesso. Se você iniciar o servidor novamente, a sessão aprovada poderá reconectar.
5. **Para revogar a aprovação, feche o Console pelo menu Arquivo > Sair.** Minimizar para a bandeja mantém a sessão. Alterar a lista de equipamentos também exige nova autorização.

Durante o compartilhamento, o Console pede ao Windows para manter o computador acordado e avisa antes de um desligamento normal. Ao parar, libera esse pedido. O monitor pode apagar e uma suspensão manual ou um desligamento forçado ainda podem interromper o acesso.

## Como acompanhar o técnico

O botão de visualização começa desabilitado. Quando o técnico libera a transmissão, o mesmo botão muda de acordo com o conteúdo compartilhado.

| Botão | O que você pode acompanhar |
| --- | --- |
| **Ver console** | Texto do terminal em sessões seriais, SSH ou Telnet |
| **Ver tela** | Imagem compartilhada pelo técnico, como uma sessão RDP. Requer **Liberar tela** no TCPDesk 3.1.52 ou posterior. |

A visualização é somente leitura. Você pode fechar e reabrir a janela durante a transmissão. Ela fecha automaticamente quando o técnico revoga a permissão ou a sessão termina.

## Acesso pela internet

| Serviço | Como usar |
| --- | --- |
| **bore.pub** | Opção inicial quando não há servidor próprio configurado. |
| **Pinggy** | Usa o Cliente OpenSSH do Windows. Cada conexão dura até 60 minutos. Consulte os [termos do provedor](https://pinggy.io/terms_of_service/). |
| **Servidor próprio** | Escolha **bore** ou **Central**. O aplicativo guarda os dois endereços separadamente. |

**Se o serviço cair**, pare o servidor e inicie novamente ou escolha outro serviço. A troca é manual. Aguarde o novo endereço e use **Copiar os dois** outra vez. Pela internet, a cópia traz o endereço público primeiro e o local na linha seguinte, ambos com o código.

Para **bore** próprio, informe o servidor e, se necessário, a porta. O padrão é `7835`. Para **Central**, informe `servidor:porta`, configure a chave de registro no cliente e no servidor e use um certificado confiável para o nome da Central. O ZIP inclui apenas os aplicativos do cliente.

## Autorização e privacidade

- A conexão entre o técnico e o Console exige TLS. Do Console até o equipamento, vale o protocolo escolhido.
- Em **Atividade**, confira a conexão TLS e o IP de origem quando disponível. Amplie a janela para ver mais linhas.
- Os serviços públicos podem ocultar o IP do técnico. A nova aprovação de reconexão fica na memória e é exclusiva da sessão autorizada. Fechar o TCPDesk também encerra essa sessão.
- Sem a nova sessão, a conexão direta e a Central com IP informado lembram a mesma origem até parar o servidor. Nesse modo, bore.pub, bore próprio e Pinggy pedem confirmação a cada acesso.
- **Evite compartilhar capturas com o código visível.** Parar o servidor remove o resumo de acesso de **Atividade**. Para gerar outro código, feche e reabra o aplicativo.

Use **Arquivo > Salvar preferências** para guardar os cadastros, a porta e os endereços do servidor próprio no perfil do Windows. A versão atual não importa configurações antigas. Pressione **F1** para consultar a ajuda.

O uso requer [autorização escrita do titular](LICENSE).

© 2024–2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
