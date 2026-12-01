# Exercício 02 — Coletar e comparar evidências do fluxo HTTP

## 1. Arquivos de trace gerados
Comandos executados:
~~~bash
curl -s -o /dev/null --trace-ascii trace_sem_redirect.txt http://iana.org
curl -L -s -o /dev/null --trace-ascii trace_com_redirect.txt http://iana.org
ls -lh trace_sem_redirect.txt trace_com_redirect.txt
~~~

Evidência dos arquivos gerados (nome e tamanho):
~~~text
-rw-rw-r-- 1 rodolpho rodolpho 1,4K Nov 30 23:04 trace_sem_redirect.txt
-rw-rw-r-- 1 rodolpho rodolpho  21K Nov 30 23:04 trace_com_redirect.txt
~~~

## 2. Extração do trace inicial (sem seguir redirect)
Request line e 3 headers enviados:
~~~http
GET / HTTP/1.1
Host: iana.org
User-Agent: curl/8.18.0
Accept: */*
~~~

Status code e 3 headers recebidos:
~~~http
HTTP/1.1 301 Moved Permanently
Server: Apache
Location: https://www.iana.org/
Content-Type: text/html; charset=iso-8859-1
~~~

## 3. Comparação com redirecionamento (`curl -L`)
| Parâmetro / Evidência | Sem `-L` (`trace_sem_redirect.txt`) | Com `-L` (`trace_com_redirect.txt`) |
| :--- | :--- | :--- |
| Tamanho do trace | `1,4K` | `21K` |
| Requisições HTTP | 1 (`http://iana.org` — porta 80) | 2 (`http://iana.org` → `https://www.iana.org/` — porta 443) |
| Protocolo / Servidor final | `HTTP/1.1` / `Apache` | `HTTP/2` / `cloudflare` |
| Status final | `301 Moved Permanently` | `HTTP/2 200` |

**Conclusão operacional:** Sem a flag `-L`, o `curl` interrompe o fluxo na primeira resposta (`301 Moved Permanently`), apenas exibindo o destino no header `Location`. Ao habilitar `-L`, o cliente segue automaticamente o redirecionamento para `https://www.iana.org/`, negocia TLS e HTTP/2 na porta 443 com a Cloudflare, obtém status `200` com cabeçalhos de segurança/cache (`strict-transport-security`, `cf-cache-status: HIT`) e recebe o conteúdo completo da página, elevando o trace de `1,4K` para `21K`.
