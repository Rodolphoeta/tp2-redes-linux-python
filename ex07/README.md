# Exercício 07 — Captura controlada com tcpdump (.pcap)

## 1. Identificação das interfaces ativas
Comando executado:
~~~bash
ip -br a
~~~

Evidência coletada:
~~~text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens33            UP             192.168.244.129/24 fe80::20c:29ff:fe4d:3e6d/64
docker0          DOWN           172.17.0.1/16
~~~

- **Interface ativa de rede externa:** `ens33` (`192.168.244.129/24`).
- **Interface utilizada na captura local:** `lo` (`127.0.0.1/8`), pois o cliente e o servidor `nc` comunicam-se via loopback.

## 2. Captura controlada na porta do `nc` (`55555`) e arquivo `.pcap` gerado
Comando de captura:
~~~bash
sudo tcpdump -i lo -nn -Z root tcp port 55555 -w captura_ex07.pcap
~~~

Resumo da captura e evidência do arquivo gerado (`ls -lh captura_ex07.pcap`):
~~~text
tcpdump: listening on lo, link-type EN10MB (Ethernet), snapshot length 262144 bytes
8 packets captured
16 packets received by filter
0 packets dropped by kernel

-rw-r--r-- 1 rodolpho rodolpho 732 Dec  1 00:33 captura_ex07.pcap
~~~

## 3. Leitura do `.pcap` (`tcpdump -r`) — 8 pacotes capturados
Comando executado:
~~~bash
tcpdump -nn -r captura_ex07.pcap -c 10
~~~

Evidência coletada:
~~~text
reading from file captura_ex07.pcap, link-type EN10MB (Ethernet), snapshot length 262144
00:33:37.535395 IP 127.0.0.1.59360 > 127.0.0.1.55555: Flags [S], seq 198377037, win 65495, options [mss 65495,sackOK,TS val 814193615 ecr 0,nop,wscale 10], length 0
00:33:37.535406 IP 127.0.0.1.55555 > 127.0.0.1.59360: Flags [S.], seq 1398719664, ack 198377038, win 65483, options [mss 65495,sackOK,TS val 3383183975 ecr 814193615,nop,wscale 10], length 0
00:33:37.535414 IP 127.0.0.1.59360 > 127.0.0.1.55555: Flags [.], ack 1, win 64, options [nop,nop,TS val 814193615 ecr 3383183975], length 0
00:33:37.535541 IP 127.0.0.1.59360 > 127.0.0.1.55555: Flags [P.], seq 1:37, ack 1, win 64, options [nop,nop,TS val 814193615 ecr 3383183975], length 36
00:33:37.535545 IP 127.0.0.1.55555 > 127.0.0.1.59360: Flags [.], ack 37, win 64, options [nop,nop,TS val 3383183975 ecr 814193615], length 0
00:33:37.535550 IP 127.0.0.1.59360 > 127.0.0.1.55555: Flags [F.], seq 37, ack 1, win 64, options [nop,nop,TS val 814193615 ecr 3383183975], length 0
00:33:37.535564 IP 127.0.0.1.55555 > 127.0.0.1.59360: Flags [F.], seq 1, ack 38, win 64, options [nop,nop,TS val 3383183975 ecr 814193615], length 0
00:33:37.535570 IP 127.0.0.1.59360 > 127.0.0.1.55555: Flags [.], ack 2, win 64, options [nop,nop,TS val 814193615 ecr 3383183975], length 0
~~~

## 4. Análise do tráfego observado
- **Pacotes 1 a 3 (`[S]`, `[S.]`, `[.]`):** estabelecimento da conexão (3-way handshake) entre o cliente (`127.0.0.1:59360`) e o servidor `nc` (`127.0.0.1:55555`).
- **Pacotes 4 e 5 (`[P.]` length 36 e `[.]` ack 37):** transmissão efetiva da mensagem enviada pelo cliente (`36 bytes`) e confirmação de recebimento pelo servidor.
- **Pacotes 6 a 8 (`[F.]`, `[F.]`, `[.]`):** encerramento ordenado da sessão TCP em ambas as direções.
