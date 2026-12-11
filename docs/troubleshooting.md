# Problemas comuns

### O ícone não aparece

- **Não está rodando.** Teste com `pgrep -af vpn-tray` e abra com `~/.local/bin/vpn-tray &`.
- **Falta a biblioteca de bandeja.** Veja os requisitos em [installation.md](installation.md):
  - XApp, no Cinnamon/Mint;
  - AyatanaAppIndicator, no GNOME (que também precisa da extensão AppIndicator) e no KDE.
- **Ele não abre ao iniciar a sessão.** Confira se existe `~/.config/autostart/vpn-tray.desktop`.

### "VPN Tray não está instalado: rode o install.sh"

O helper root não foi instalado. Rode `./install.sh` na pasta do repositório.

### Pede senha toda vez que conecto

Isso é a política **pedir senha ao conectar**. Para desligar, use o menu **Segurança** ou `vpnctl policy require-password off` (pede senha de administrador).

### O navegador não abriu no login SAML

- Use o item **Abrir login no navegador** no menu, ou `vpnctl status --json`, que mostra o `login_url`.
- Pela CLI, `vpnctl connect --no-browser` imprime a URL.
- Confira se `xdg-open https://example.com` abre o seu navegador.

### "Gateway certificate validation failed"

O servidor apresentou um certificado fora da lista de confiança. Use **Confiar no certificado e reconectar…** no menu, mas só depois de conferir o SHA256 com quem administra a VPN.

### A VPN conecta mas não alcanço um serviço interno

O VPN Tray só garante o túnel. Com `vpnctl status` em `conectada`, o problema está em rota, DNS ou no próprio serviço. Para conferir a rota e o DNS que a VPN aplicou, veja `vpnctl logs -n 40` e o [DNS da VPN](#dns-da-vpn) abaixo.

### DNS da VPN

A unit não chama o openfortivpn direto: passa pelo lançador `vpn-tray-run`, que escolhe como a VPN mexe no DNS pelo `DNS_MODE` do perfil.

| `DNS_MODE` | O que faz |
|---|---|
| `auto` (padrão, também quando falta) | Se o sistema usa o **systemd-resolved** (o `/etc/resolv.conf` aponta para `/run/systemd/resolve/…` e existe o `/usr/sbin/resolvconf`), passa `--use-resolvconf=1`. Senão, não acrescenta nada: vale o que o openfortivpn e o `.conf` já fazem. |
| `resolvconf` | Sempre `--use-resolvconf=1`. |
| `file` | `--use-resolvconf=0`: o openfortivpn põe os DNS da VPN no topo do `/etc/resolv.conf` (o jeito antigo). |
| `off` | `--set-dns=0`: a VPN não mexe em DNS. |

**Por que o `auto` existe.** Com o systemd-resolved, o openfortivpn escrevia os DNS da VPN antes do `127.0.0.53` no `/etc/resolv.conf`. O glibc pergunta primeiro a eles, e um NXDOMAIN deles derruba nome que outra interface resolveria (ex.: `*.ts.net` do MagicDNS do Tailscale, ou um domínio da rede de casa). Pelo `resolvconf`, que no resolved é o `resolvectl`, os DNS da VPN viram **DNS da interface** (`ppp0`), e o resolved decide para onde vai cada consulta. Um domínio que outra interface reivindica (ex.: `~ts.net`) continua indo para ela. O resto vai para todos os DNS ao mesmo tempo, valendo a primeira resposta positiva.

**Para mudar o modo de um perfil**, acrescente a linha no `.args` dele (pede `sudo`, porque o arquivo é do root) e reconecte:

```bash
echo DNS_MODE=file | sudo tee -a /etc/openfortivpn/work.args
```

O `.args` não tem segredo. O lançador só aceita os quatro valores acima e recusa a conexão com qualquer outro. Regravar o perfil pelo ícone mantém o `DNS_MODE`.

Para conferir com a VPN ligada:

```bash
resolvectl dns ppp0               # com resolvconf: os DNS da VPN na interface
grep nameserver /etc/resolv.conf  # com resolvconf: só 127.0.0.53
getent hosts <nome-interno>       # resolve pela VPN
```

Quem instalou antes desta mudança precisa rodar o `./install.sh` de novo, que instala o lançador e regrava a unit, e reconectar a VPN.

### O agente não vê as ferramentas `vpn_*`

1. Confira o registro: `claude mcp get vpn-tray` ou o arquivo `~/.kiro/settings/mcp.json`.
2. Abra uma **sessão nova** do agente, porque os MCPs são carregados ao iniciar.
3. Refaça o registro com `vpnctl setup-agents`.

### Usei um alias com `sudo openfortivpn` antes

O app mostra "openfortivpn rodando fora do app" e não consegue controlar essa conexão. Encerre o processo antigo e passe a usar o ícone ou o `vpnctl`. Coloque a config em `/etc/openfortivpn/<nome>.conf` e rode `./install.sh`, ou use `vpnctl import`.

### Ver o que está acontecendo

```bash
vpnctl status
vpnctl logs -f
journalctl -u 'vpn-tray@*' -n 100
```

- `vpnctl status`: estado de tudo.
- `vpnctl logs -f`: log ao vivo da VPN padrão.
- `journalctl -u 'vpn-tray@*' -n 100`: todas as VPNs.
