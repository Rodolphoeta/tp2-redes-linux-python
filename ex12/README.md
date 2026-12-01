# Exercício 12 — Diagnóstico integrado: uma evidência por ferramenta

## 1. Cenário controlado (`nc` servidor + cliente na porta `55555`)
Saída registrada no servidor (`nc -lvkn 55555`) ao receber a mensagem do cliente (`127.0.0.1:36660`):
~~~text
Listening on 0.0.0.0 55555
Connection received on 127.0.0.1 36660
Diagnostico integrado - Ex12 TP2
~~~

## 2. Evidência por ferramenta

### 2.1 `netstat` — Estados `LISTEN` e `ESTABLISHED` na porta `55555`
~~~text
tcp        0      0 0.0.0.0:55555           0.0.0.0:*               OUÇA       36315/nc
tcp        0      0 127.0.0.1:55555         127.0.0.1:36660         ESTABELECIDA 36315/nc
tcp        0      0 127.0.0.1:36660         127.0.0.1:55555         ESTABELECIDA 36328/nc
~~~

### 2.2 `lsof` — PID, usuário e descritores donos da porta `55555`
~~~text
COMMAND   PID     USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nc      36315 rodolpho 3u  IPv4 142318      0t0  TCP *:55555 (LISTEN)
nc      36315 rodolpho 4u  IPv4 142319      0t0  TCP 127.0.0.1:55555->127.0.0.1:36660 (ESTABLISHED)
nc      36328 rodolpho 3u  IPv4 143640      0t0  TCP 127.0.0.1:36660->127.0.0.1:55555 (ESTABLISHED)
~~~

### 2.3 `nmap` — Porta aberta detectada no host (`127.0.0.1`)
~~~text
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000042s latency).

PORT      STATE SERVICE
55555/tcp open  unknown
~~~

### 2.4 `tcpdump` — Prova de tráfego TCP na porta `55555` (`captura_ex12.pcap`)
~~~text
01:54:27.879898 IP 127.0.0.1.36660 > 127.0.0.1.55555: Flags [S], seq 2480735425, win 65495, options [mss 65495,sackOK,TS val 1684731587 ecr 0,nop,wscale 10], length 0
01:54:27.879910 IP 127.0.0.1.55555 > 127.0.0.1.36660: Flags [S.], seq 991121756, ack 2480735426, win 65483, options [mss 65495,sackOK,TS val 1063631959 ecr 1684731587,nop,wscale 10], length 0
01:54:27.879919 IP 127.0.0.1.36660 > 127.0.0.1.55555: Flags [.], ack 1, win 64, options [nop,nop,TS val 1684731587 ecr 1063631959], length 0
01:54:27.880051 IP 127.0.0.1.36660 > 127.0.0.1.55555: Flags [P.], seq 1:34, ack 1, win 64, options [nop,nop,TS val 1684731588 ecr 1063631959], length 33
01:54:27.880067 IP 127.0.0.1.55555 > 127.0.0.1.36660: Flags [.], ack 34, win 64, options [nop,nop,TS val 1063631960 ecr 1684731588], length 0
01:54:30.882186 IP 127.0.0.1.36660 > 127.0.0.1.55555: Flags [F.], seq 34, ack 1, win 64, options [nop,nop,TS val 1684734590 ecr 1063631960], length 0
01:54:30.882269 IP 127.0.0.1.55555 > 127.0.0.1.36660: Flags [F.], seq 1, ack 35, win 64, options [nop,nop,TS val 1063634962 ecr 1684734590], length 0
01:54:30.882303 IP 127.0.0.1.36660 > 127.0.0.1.55555: Flags [.], ack 2, win 64, options [nop,nop,TS val 1684734590 ecr 1063634962], length 0
~~~

## 3. Conclusão integrada
Em conjunto, as quatro evidências provam de ponta a ponta o funcionamento e a rastreabilidade do serviço na porta `55555/tcp`. O `nmap` confirma a exposição externa da porta como `open` no host, enquanto o `netstat` valida internamente o socket em `OUÇA` e a sessão `ESTABELECIDA` entre as portas `36660` e `55555`. O `lsof` atribui sem ambiguidade os sockets e descritores aos processos controlados `nc` (servidor PID `36315` e cliente PID `36328`, usuário `rodolpho`). Por fim, o `tcpdump` fornece a prova em nível de pacote do ciclo completo da conexão — handshake de três vias (`[S]`, `[S.]`, `[.]`), transmissão dos 33 bytes da mensagem (`[P.]`) e encerramento ordenado (`[F.]`).
