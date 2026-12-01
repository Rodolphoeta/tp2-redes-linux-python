# Exercício 09 — Vulnerabilidade típica: serviço em claro e risco operacional

## 1. Auditoria de portas legadas em texto claro (FTP:21 e Telnet:23)

### Visão externa (`nmap`)
Comando executado:
~~~bash
sudo nmap -sS -p 21,23 127.0.0.1
~~~

Evidência coletada:
~~~text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-01 01:20 -0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000032s latency).

PORT   STATE  SERVICE
21/tcp closed ftp
23/tcp closed telnet

Nmap done: 1 IP address (1 host up) scanned in 0.04 seconds
~~~

### Validação interna (`netstat`)
Comando executado:
~~~bash
sudo netstat -tlpn | grep -E ':(21|23)\b'
~~~

Evidência coletada:
~~~text
Nenhum processo em LISTEN nas portas 21 (FTP) ou 23 (Telnet).
~~~

**Resultado da auditoria:** não há exposição de FTP (21/tcp) nem de Telnet (23/tcp) no host, comprovada de forma cruzada por varredura externa (`closed`) e inspeção local de sockets.

## 2. Motivos de segurança contra serviços em texto claro
1. **Exposição direta de credenciais e dados (sniffing):** protocolos como Telnet e FTP transmitem usuários, senhas, comandos e arquivos sem criptografia. Qualquer interceptação na rede (como uma captura de pacotes ou ataque *Man-in-the-Middle*) permite a leitura imediata das credenciais e facilita movimentação lateral.
2. **Falta de integridade e autenticidade na sessão:** sem canal criptografado e autenticação forte do servidor, a comunicação fica suscetível a sequestro de sessão (*session hijacking*), adulteração silenciosa de arquivos/comandos em trânsito e falsificação de servidor (*spoofing*).

## 3. Ações mínimas de mitigação corporativa
1. **Desativar serviços legados e migrar para alternativas cifradas:** substituir Telnet por **SSH** (preferencialmente com autenticação por chave pública) e FTP por **SFTP/FTPS**, removendo ou desabilitando definitivamente os pacotes/daemons inseguros no sistema.
2. **Aplicar bloqueio em firewall e auditoria contínua:** restringir explicitamente portas legadas (21 e 23) no firewall de host e de perímetro seguindo o princípio do menor privilégio, combinando varreduras periódicas (`nmap`) com conferência local (`netstat`/`ss`) para evitar regressões de configuração.
