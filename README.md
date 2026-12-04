# Console remoto `v2.0.2` (Windows)

Ponte segura da porta serial (**COM / USB-Serial**) e de equipamentos de rede (**SSH, Telnet e RDP**) do cliente para o técnico, com criptografia **TLS 1.3 obrigatória**, relé seguro pela internet sem abrir porta no roteador e autorização visual em tempo real.

## Novidades da linha `2.0.0`
- **100% Rust puro (Win32 + Direct2D + DirectWrite + DWM):** interface e motor TLS 1.3 compilados no **mesmo executável único de ~485 KB** (`~248 KB` no `.zip`), sem runtime externo e sem DLLs adicionais.
- **3 Visuais Oficiais integrados** com troca imediata em **Configurações → Aparência**:
  - **Moderno** (Windows 11 Fluent 2 / Carbon Pro — Escuro e Claro);
  - **Windows 7 Normal** (moldura opaca em 10 cores selecionáveis e barra de menus tradicional);
  - **Windows 7 Clássico** (relevo 3D `#D4D0C8` e cantos retos pixel-perfect).
- **Máscara Comum e Configurações Unificadas:** busca global (`Ctrl+K`), barra superior de `36 px`, página `Aparência` com 3 cartões gráficos, `Windows e Bandeja`, `Atualizações` com assinatura **`ECDSA P-256`** e `Backup e Dados`.
- **Duas edições:** completa (`ConsoleRemoto.exe`) e somente serial (`ConsoleRemotoSerial.exe`).

---

## Downloads (`v2.0.2`)
- **Instalador Windows (por usuário, sem admin):** `ConsoleRemoto_v2.0.2_instalador_sem-runtime.msi`
- **Portátil completo (1 único `.exe`):** `ConsoleRemoto_v2.0.2_executavel_sem-runtime.zip`
- **Portátil somente serial (1 único `.exe`):** `ConsoleRemoto_v2.0.2_serial_executavel_sem-runtime.zip`
- **Portátil edição C (1 único `.exe`):** `ConsoleRemoto_v2.0.2_c-puro_executavel_sem-runtime.zip`
- **Integridade e assinatura:** `SHA256.txt` + `SHA256.txt.sig` (`ECDSA P-256`) + `versao.json` + `CHANGELOG.txt`

---

## Galeria real (`v2.0.0` — Os 3 Visuais Integrados)

### Moderno — Escuro
![Moderno Escuro](telas/v200-moderno-escuro-painel.png)

### Moderno — Claro
![Moderno Claro](telas/v200-moderno-claro-painel.png)

### Windows 7 Normal (Basic)
![Windows 7 Normal](telas/v200-w7-normal-painel.png)

### Windows 7 Clássico
![Windows 7 Classico](telas/v200-w7-classico-painel.png)

### Configurações Unificadas (`Aparência`) e Paleta `Ctrl+K`
![Configuracoes Aparencia - Moderno](telas/v200-moderno-config-aparencia.png)
![Configuracoes Aparencia - W7 Normal](telas/v200-w7-normal-config-aparencia.png)
![Paleta Ctrl+K](telas/v200-moderno-paleta.png)
![Menu da Bandeja](telas/v200-moderno-tray.png)

---

*Fabio Fernando Giacomelli © 2024–2026 — Todos os direitos reservados.*
