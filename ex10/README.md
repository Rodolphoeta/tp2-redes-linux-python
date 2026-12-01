# Exercício 10 — SSH: mitigação mínima com prova e rollback

## 1. Backup do `sshd_config`
Comando executado:
~~~bash
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
ls -lh /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
~~~

Evidência coletada:
~~~text
-rw-r--r-- 1 root root 4,3K Oct  8 13:36 /etc/ssh/sshd_config
-rw-r--r-- 1 root root 4,3K Oct  8 13:36 /etc/ssh/sshd_config.bak
~~~

## 2. Mitigação mínima aplicada e validação de sintaxe
Política aplicada: bloqueio de login direto como `root` via SSH (`PermitRootLogin no`), mantendo o acesso normal do usuário não-privilegiado (`rodolpho`).

Evidência da linha alterada (`diff -u`, `grep -n`, `sshd -t` e `sshd -T`):
~~~text
--- /etc/ssh/sshd_config.bak	2026-10-08 13:36:04.000000000 -0300
+++ /etc/ssh/sshd_config	2026-12-01 01:30:44.341349613 -0300
@@ -51,7 +51,7 @@
 # Authentication:
 
 #LoginGraceTime 2m
-#PermitRootLogin prohibit-password
+PermitRootLogin no
 #StrictModes yes
 #MaxAuthTries 6
 #MaxSessions 10

54:PermitRootLogin no
Sintaxe sshd_config: OK
permitrootlogin no
~~~

## 3. Reinício do serviço, status ativo e prova de conexão remota
Comandos executados:
~~~bash
sudo systemctl restart ssh
sudo systemctl status ssh --no-pager -l | head -n 15
ssh -o StrictHostKeyChecking=accept-new "$USER@127.0.0.1" "echo 'SSH OK -> host:' \$(hostname) '| user:' \$(whoami) '| kernel:' \$(uname -r)"
~~~

Evidência coletada:
~~~text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 01:30:44 -03; 11ms ago
 Invocation: dc923cc0493c409b9a3d798b3fa84940
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 35979 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 35983 (sshd)
      Tasks: 1 (limit: 3826)
     Memory: 1.4M (peak: 2.2M)
        CPU: 15ms
     CGroup: /system.slice/ssh.service
             └─35983 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

rodolpho@127.0.0.1's password:
SSH OK -> host: rfr-VM-Linux | user: rodolpho | kernel: 7.0.0-34-generic
~~~

## 4. Plano de rollback (2 passos)
Caso ocorra falha na configuração ou perda de conectividade após a alteração (via console local ou sessão SSH já mantida aberta):

1. **Restaurar o arquivo original a partir do backup e validar a sintaxe:**
~~~bash
sudo cp -a /etc/ssh/sshd_config.bak /etc/ssh/sshd_config && sudo sshd -t
~~~

2. **Reiniciar o serviço SSH e confirmar que voltou ao estado `active (running)`:**
~~~bash
sudo systemctl restart ssh && sudo systemctl status ssh --no-pager
~~~
