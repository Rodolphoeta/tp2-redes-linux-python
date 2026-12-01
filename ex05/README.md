# Exercício 05 — Diagnóstico com lsof

## 1. Sockets TCP em LISTEN
Comando executado:
~~~bash
sudo lsof -iTCP -sTCP:LISTEN -n -P
~~~

Evidência coletada:
~~~text
COMMAND     PID            USER  FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd       1            root 239u  IPv4 114613      0t0  TCP *:22 (LISTEN)
systemd       1            root 241u  IPv6 114615      0t0  TCP *:22 (LISTEN)
systemd-r   567 systemd-resolve  17u  IPv4  15979      0t0  TCP 127.0.0.53:53 (LISTEN)
systemd-r   567 systemd-resolve  19u  IPv4  15981      0t0  TCP 127.0.0.54:53 (LISTEN)
container  1751            root  16u  IPv4  41157      0t0  TCP 127.0.0.1:33145 (LISTEN)
cupsd     25136            root   6u  IPv6  85373      0t0  TCP [::1]:631 (LISTEN)
cupsd     25136            root   7u  IPv4  85374      0t0  TCP 127.0.0.1:631 (LISTEN)
sshd      33620            root   3u  IPv4 114613      0t0  TCP *:22 (LISTEN)
sshd      33620            root   4u  IPv6 114615      0t0  TCP *:22 (LISTEN)
~~~

## 2. Mapeamento porta → processo (2 portas selecionadas)

### Porta 22 (SSH)
- **Processo / PID / Usuário:** `sshd` (PID `33620`, usuário `root`) e `systemd` (PID `1`, usuário `root`, via *socket activation* compartilhando os mesmos inodes `114613`/`114615`).
- **Evidência (`sudo lsof -i :22 -n -P`):**
~~~text
COMMAND   PID USER  FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd     1 root 239u  IPv4 114613      0t0  TCP *:22 (LISTEN)
systemd     1 root 241u  IPv6 114615      0t0  TCP *:22 (LISTEN)
sshd    33620 root   3u  IPv4 114613      0t0  TCP *:22 (LISTEN)
sshd    33620 root   4u  IPv6 114615      0t0  TCP *:22 (LISTEN)
~~~

### Porta 631 (CUPS — serviço de impressão)
- **Processo / PID / Usuário:** `cupsd` (PID `25136`, usuário `root`).
- **Evidência (`sudo lsof -i :631 -n -P`):**
~~~text
COMMAND   PID USER FD   TYPE DEVICE SIZE/OFF NODE NAME
cupsd   25136 root 6u  IPv6  85373      0t0  TCP [::1]:631 (LISTEN)
cupsd   25136 root 7u  IPv4  85374      0t0  TCP 127.0.0.1:631 (LISTEN)
~~~

## 3. Importância operacional antes de alterar serviços
Mapear a porta ao PID, processo e usuário com `lsof` evita encerrar ou reconfigurar o serviço errado, além de confirmar se o socket pertence ao binário legítimo esperado (e não a um processo órfão ou malicioso). Também revela dependências como *socket activation* do `systemd`, prevenindo indisponibilidade acidental e conflitos de porta durante manutenções.
