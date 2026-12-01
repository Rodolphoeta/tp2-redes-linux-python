# Exercício 11 — Socket operacional: bind/listen/accept/send/recv observados com ferramentas

## 1. Evidência de `LISTEN` (`netstat`) e processo dono (`lsof`)
Comandos executados com o servidor `nc -lvn 55555` ativo:
~~~bash
sudo netstat -tlpn | grep 55555
sudo lsof -i :55555 -n -P
~~~

Evidência coletada:
~~~text
tcp        0      0 0.0.0.0:55555           0.0.0.0:*               OUÇA       36171/nc

COMMAND   PID     USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nc      36171 rodolpho 3u  IPv4 137983      0t0  TCP *:55555 (LISTEN)
~~~

## 2. Evidência do estado `ESTABLISHED` durante a conexão
Comandos executados enquanto o cliente (`PID 36184`) mantinha sessão ativa com o servidor (`PID 36171`):
~~~bash
sudo netstat -tanp | grep 55555
sudo lsof -i :55555 -n -P
~~~

Evidência coletada:
~~~text
tcp        0      0 0.0.0.0:55555           0.0.0.0:*               OUÇA       36171/nc
tcp        0      0 127.0.0.1:55658         127.0.0.1:55555         ESTABELECIDA 36184/nc
tcp        0      0 127.0.0.1:55555         127.0.0.1:55658         ESTABELECIDA 36171/nc

COMMAND   PID     USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nc      36171 rodolpho 3u  IPv4 137983      0t0  TCP *:55555 (LISTEN)
nc      36171 rodolpho 4u  IPv4 137984      0t0  TCP 127.0.0.1:55555->127.0.0.1:55658 (ESTABLISHED)
nc      36184 rodolpho 3u  IPv4 141495      0t0  TCP 127.0.0.1:55658->127.0.0.1:55555 (ESTABLISHED)
~~~

## 3. Evidência da troca de dados (cliente e servidor)
~~~text
-- Cliente --
Connection to 127.0.0.1 55555 port [tcp/*] succeeded!

-- Servidor --
Listening on 0.0.0.0 55555
Connection received on 127.0.0.1 55658
Mensagem de teste socket - Ex11 TP2
~~~

## 4. Mapeamento objetivo do ciclo de vida do socket
- **bind:** O processo `nc` (PID `36171`, usuário `rodolpho`) associou o socket (FD `3u`, inode `137983`) ao endereço local `0.0.0.0:55555`, evidenciado por `Listening on 0.0.0.0 55555` e pela entrada `*:55555` no `lsof`.
- **listen:** O socket vinculado entrou em modo passivo aguardando conexões de entrada, comprovado pelo estado `OUÇA` no `netstat` e `(LISTEN)` no descritor `3u` do `lsof`.
- **accept:** Ao receber a conexão do cliente (`127.0.0.1:55658`, PID `36184`), o servidor registrou `Connection received on 127.0.0.1 55658` e o kernel alocou o novo descritor dedicado `4u` (inode `137984`) em estado `ESTABELECIDA`/`ESTABLISHED`.
- **send/recv:** Sobre a sessão estabelecida (`127.0.0.1:55658->127.0.0.1:55555`), o cliente enviou os bytes (`send`) e o servidor realizou a leitura (`recv`), comprovada pela chegada íntegra de `Mensagem de teste socket - Ex11 TP2` no terminal do servidor.
