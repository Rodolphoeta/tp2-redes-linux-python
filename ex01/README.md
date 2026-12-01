# Exercício 01 — Sessão TCP manual e resposta HTTP mínima

## 1. Conexão TCP manual (porta 80)
Comando executado:
~~~bash
(sleep 1; printf "GET / HTTP/1.1\nHost: example.com\nConnection: close\n\n"; sleep 2) | telnet example.com 80
~~~

Evidência de conexão estabelecida:
~~~text
Trying 172.66.147.243...
Connected to example.com.
Escape character is '^]'.
~~~

## 2. Requisição HTTP mínima e resposta do servidor
Requisição enviada:
~~~http
GET / HTTP/1.1
Host: example.com
Connection: close
~~~

Status line e headers selecionados da resposta:
~~~http
HTTP/1.1 200 OK
Date: Tue, 01 Dec 2026 01:48:21 GMT
Content-Type: text/html; charset=utf-8
Server: cloudflare
Transfer-Encoding: chunked
~~~

## 3. Trecho do corpo e diagnóstico operacional
Trecho inicial do corpo HTML retornado:
~~~html
<!doctype html><html lang=en><head><meta charset=utf-8>...<title>Example Domain</title>...
~~~

**Diagnóstico:** A abertura da sessão TCP (`Connected to example.com`) comprova conectividade de rede e ausência de bloqueio na porta 80 entre o cliente e o servidor. O retorno imediato do status `HTTP/1.1 200 OK` com cabeçalhos válidos confirma que o serviço web está operante na camada de aplicação, permitindo isolar problemas de porta/serviço de eventuais falhas de navegador ou renderização.
