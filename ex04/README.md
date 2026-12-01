# Exercício 04 — Netstat como inventário: conexões, LISTEN e dual-stack (IPv4/IPv6)

## 1. Portas TCP em LISTEN
Comando executado:
~~~bash
sudo netstat -tlpn
~~~

Evidência coletada:
~~~text
Proto Recv-Q Send-Q Endereço Local          Endereço Remoto         Estado       PID/Program name
tcp        0      0 0.0.0.0:22              0.0.0.0:*               OUÇA       1/systemd
tcp        0      0 127.0.0.53:53           0.0.0.0:*               OUÇA       567/systemd-resolve
tcp        0      0 127.0.0.1:33145         0.0.0.0:*               OUÇA       1751/containerd
tcp        0      0 127.0.0.1:631           0.0.0.0:*               OUÇA       25136/cupsd
tcp        0      0 127.0.0.54:53           0.0.0.0:*               OUÇA       567/systemd-resolve
tcp6       0      0 ::1:631                 :::*                    OUÇA       25136/cupsd
tcp6       0      0 :::22                   :::*                    OUÇA       1/systemd
~~~

## 2. Conexões TCP ativas
Comando executado:
~~~bash
sudo netstat -tnp
~~~

Evidência coletada (conexões HTTP recentes em encerramento):
~~~text
Proto Recv-Q Send-Q Endereço Local          Endereço Remoto         Estado       PID/Program name
tcp        0      0 192.168.244.129:44688   200.236.31.4:80         TIME_WAIT   -
tcp        0      0 192.168.244.129:53178   104.20.28.246:80        TIME_WAIT   -
tcp        0      0 192.168.244.129:47586   200.236.31.4:80         TIME_WAIT   -
~~~

## 3. Visão separada IPv4 (`-4`) e IPv6 (`-6`)
IPv4 (`sudo netstat -tlpn4`):
~~~text
tcp        0      0 0.0.0.0:22              0.0.0.0:*               OUÇA       1/systemd
tcp        0      0 127.0.0.53:53           0.0.0.0:*               OUÇA       567/systemd-resolve
tcp        0      0 127.0.0.1:33145         0.0.0.0:*               OUÇA       1751/containerd
tcp        0      0 127.0.0.1:631           0.0.0.0:*               OUÇA       25136/cupsd
tcp        0      0 127.0.0.54:53           0.0.0.0:*               OUÇA       567/systemd-resolve
~~~

IPv6 (`sudo netstat -tlpn6`):
~~~text
tcp6       0      0 ::1:631                 :::*                    OUÇA       25136/cupsd
tcp6       0      0 :::22                   :::*                    OUÇA       1/systemd
~~~

**Conclusão objetiva:** O serviço SSH (porta `22`) está exposto em **ambos (IPv4 e IPv6)** — escutando em todas as interfaces IPv4 (`0.0.0.0:22`) e IPv6 (`:::22`), sob gerenciamento de socket do `systemd` (PID `1`). Já serviços locais como `cupsd` (porta `631`) e `systemd-resolve` (porta `53`) permanecem restritos ao loopback (`127.0.0.1`/`::1`).
