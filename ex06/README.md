# Exercício 06 — Serviço TCP mínimo e validação de conectividade local

## 1. Servidor TCP mínimo (`nc`)
Comando executado no Terminal 1:
~~~bash
nc -lvn 55555
~~~

Evidência recebida no servidor (Terminal 1):
~~~text
Connection received on 127.0.0.1 39832
Ola servidor TCP - Ex06 TP2
~~~

## 2. Comprovação de porta em `LISTEN` (`netstat` e `lsof`)
Comandos executados no Terminal 2 antes da conexão do cliente:
~~~bash
sudo netstat -tlpn | grep 55555
sudo lsof -i :55555 -n -P
~~~

Evidência coletada:
~~~text
tcp        0      0 0.0.0.0:55555           0.0.0.0:*               OUÇA       34769/nc
COMMAND   PID     USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nc      34769 rodolpho 3u  IPv4 124597      0t0  TCP *:55555 (LISTEN)
~~~

## 3. Teste de conectividade cliente-servidor
Comando executado no Terminal 2:
~~~bash
echo "Ola servidor TCP - Ex06 TP2" | nc -vN 127.0.0.1 55555
~~~

Evidência coletada no cliente:
~~~text
Connection to 127.0.0.1 55555 port [tcp/*] succeeded!
~~~

## 4. Conclusão
O processo `nc` (PID `34769`, usuário `rodolpho`) realizou `bind` e `listen` na porta TCP `55555` em todas as interfaces IPv4 (`0.0.0.0:55555`). O cliente conectou-se via interface de loopback (`127.0.0.1`) utilizando a porta efêmera `39832`, concluiu o handshake TCP e entregou a mensagem ao servidor com sucesso.
