# Exercício 08 — Varredura controlada no host e validação cruzada

## 1. Varredura TCP completa em localhost (`nmap`)
Comando executado:
~~~bash
sudo nmap -sS -p- 127.0.0.1
~~~

Evidência coletada (portas TCP abertas):
~~~text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-01 01:13 -0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0000020s latency).
Not shown: 65531 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
631/tcp   open  ipp
33145/tcp open  unknown
55555/tcp open  unknown
~~~

## 2. Identificação da porta do listener `nc` (`55555`)
Comando executado:
~~~bash
sudo nmap -sS -p 55555 127.0.0.1
~~~

Evidência coletada:
~~~text
PORT      STATE SERVICE
55555/tcp open  unknown
~~~

## 3. Validação cruzada local (`lsof` e `netstat`)
Comandos executados durante o experimento:
~~~bash
sudo lsof -i :55555 -n -P
sudo netstat -tlpn | grep 55555
~~~

Evidência coletada:
~~~text
COMMAND   PID     USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nc      35741 rodolpho 3u  IPv4 134062      0t0  TCP *:55555 (LISTEN)

tcp        0      0 0.0.0.0:55555           0.0.0.0:*               OUÇA       35741/nc
~~~

## 4. Conclusão operacional
A visão externa (`nmap`) confirmou a porta `55555/tcp` em estado `open` sem serviço padrão catalogado (`unknown`). O cruzamento com `lsof` e `netstat` eliminou qualquer ambiguidade ao provar que o socket em `0.0.0.0:55555` (`LISTEN`) era mantido pelo processo controlado `nc` (PID `35741`, usuário `rodolpho`).
