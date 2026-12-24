

Last login: Thu Dec 24 09:42:08 2026 from 10.111.12.2
[p585600@cadsvitrlx100 ~]$ ssh  10.116.196.235
The authenticity of host '10.116.196.235 (10.116.196.235)' can't be established.
ED25519 key fingerprint is SHA256:W2i1ehqs2O9wR3yyq7zPiGm3LWI5hcvo2xnChU3ovTA.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:231: 10.116.202.84
    ~/.ssh/known_hosts:240: 10.116.198.172
    ~/.ssh/known_hosts:243: 10.116.202.85
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.196.235' (ED25519) to the list of known hosts.
p585600@10.116.196.235's password:
[p585600@caddeapllx1501 ~]$ grep -nE 'mount|nfs|blob|/etc/hosts|fstab' /opt/jboss-eap/standalone/configuration/custom.sh
findmnt -t nfs,nfs4
5:#Desmontando nfs
6:#umount -f /arquivos-recebidos
9:mountpoint -q /arquivos-recebidos && umount -f /arquivos-recebidos
77:mount -t nfs -o vers=3,nolock,proto=tcp stgsiopivendasonline.blob.core.windows.net:/stgsiopivendasonline/arquivosrecebidos /arquivos-recebidos
TARGET        SOURCE                                                       FSTYPE OPTIONS
/opt/sistemas nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIOPI nfs4   rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,client
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$ H=HOST_DO_NFS
getent hosts $H
ip route get $(getent hosts $H | awk '{print $1; exit}')
for p in 2049 111; do timeout 5 bash -c "</dev/tcp/$H/$p" && echo "$p OK" || echo "$p FALHOU"; done
need at least a destination address
bash: linha 1: HOST_DO_NFS: Nome ou serviço desconhecido
bash: linha 1: /dev/tcp/HOST_DO_NFS/2049: Argumento inválido
2049 FALHOU
bash: linha 1: HOST_DO_NFS: Nome ou serviço desconhecido
bash: linha 1: /dev/tcp/HOST_DO_NFS/111: Argumento inválido
111 FALHOU
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$

