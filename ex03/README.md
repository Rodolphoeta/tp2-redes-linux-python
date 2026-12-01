# Exercício 03 — SSH em operação: configurar serviço e comprovar acesso remoto

## 1. Status do serviço SSH (`systemctl`)
Comando executado:
~~~bash
systemctl status ssh --no-pager -l
~~~

Evidência do serviço ativo e escutando na porta 22:
~~~text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 23:41:19 -03; 20ms ago
   Main PID: 33620 (sshd)
nov 30 23:41:19 rfr-VM-Linux sshd[33620]: Server listening on 0.0.0.0 port 22.
nov 30 23:41:19 rfr-VM-Linux sshd[33620]: Server listening on :: port 22.
~~~

## 2. Parâmetros efetivos do servidor SSH (`sshd_config` / `sshd -T`)
Linhas correspondentes em `/etc/ssh/sshd_config` (padrões comentados):
~~~text
35:#Port 22
54:#PermitRootLogin prohibit-password
78:#PasswordAuthentication yes
~~~

Valores efetivos carregados pelo daemon (`sudo sshd -T`):
~~~text
port 22
permitrootlogin prohibit-password
passwordauthentication yes
~~~

## 3. Comprovação de acesso remoto via SSH
Comando executado:
~~~bash
ssh -o StrictHostKeyChecking=accept-new "$USER@127.0.0.1" "hostname && whoami"
~~~

Saída obtida após autenticação:
~~~text
Warning: Permanently added '127.0.0.1' (ED25519) to the list of known hosts.
rodolpho@127.0.0.1's password:
rfr-VM-Linux
rodolpho
~~~

**Diagnóstico operacional:** O serviço `ssh.service` está habilitado (`enabled`) e ativo (`active (running)`), escutando na porta `22` em IPv4 (`0.0.0.0`) e IPv6 (`::`). O acesso remoto via loopback (`127.0.0.1`) autenticou com sucesso e executou `hostname` (`rfr-VM-Linux`) e `whoami` (`rodolpho`). A diretiva `PermitRootLogin prohibit-password` bloqueia acesso direto de `root` por senha, enquanto `PasswordAuthentication yes` viabiliza a autenticação do laboratório (em ambientes de produção, recomenda-se autenticação por chave pública).
