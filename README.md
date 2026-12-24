 login: Thu Dec 24 13:59:45 2026 from 10.111.12.2
[p585600@cadsvitrlx100 ~]$ ssh 10.116.198.220
p585600@10.116.198.220's password:
Last login: Thu Dec 24 12:53:24 2026 from 10.122.150.31
[p585600@caddeapllx1958 ~]$
[p585600@caddeapllx1958 ~]$
[p585600@caddeapllx1958 ~]$ sudo su

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# ip -br a
NFS_IP=$(getent ahostsv4 nprdnfs01.ad.caixa | awk 'NR==1{print $1}'); echo "$NFS_IP"
ip route get "$NFS_IP"        # o "src" tem que ser 10.188.254.127
timeout 5 bash -c "</dev/tcp/$NFS_IP/2049" && echo "2049 OK" || echo "2049 FALHOU"
showmount -e nprdnfs01.ad.caixa | grep sipdm
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.198.220/19 fe80::250:56ff:fe82:213e/64
ens224           UP             192.168.224.155/19 fe80::250:56ff:fe82:189d/64
ens256           UP             10.188.254.127/16 fe80::250:56ff:fe82:3728/64
10.188.5.144
10.188.5.144 dev ens256 src 10.188.254.127 uid 0
    cache
2049 OK
/fs_sipdm_des                      10.188.254.127,10.188.5.252,10.188.5.251,10.188.5.250,10.188.5.249,10.188.5.248,10.188.5.247,10.188.5.246,10.188.5.245,10.188.5.244,10.188.5.243,10.188.5.242,10.188.5.241,10.188.5.240,10.188.5.239,10.188.5.238,10.188.5.237,10.188.5.236,10.188.5.235,10.188.5.234,10.188.5.233,10.188.5.232,10.188.5.231,10.188.5.230,10.188.5.229,10.188.5.228,10.188.5.227,10.188.5.226,10.188.5.225,10.188.5.224,10.188.5.223,10.188.5.222,10.188.5.221,10.188.5.220,10.188.5.219,10.188.5.218,10.188.5.217
/ifs/cpwsprd01/nprd/fs_sipdm_des   10.188.254.127,10.188.5.252,10.188.5.251,10.188.5.250,10.188.5.249,10.188.5.248,10.188.5.247,10.188.5.246,10.188.5.245,10.188.5.244,10.188.5.243,10.188.5.242,10.188.5.241,10.188.5.240,10.188.5.239,10.188.5.238,10.188.5.237,10.188.5.236,10.188.5.235,10.188.5.234,10.188.5.233,10.188.5.232,10.188.5.231,10.188.5.230,10.188.5.229,10.188.5.228,10.188.5.227,10.188.5.226,10.188.5.225,10.188.5.224,10.188.5.223,10.188.5.222,10.188.5.221,10.188.5.220,10.188.5.219,10.188.5.218,10.188.5.217
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# ls -la /sipdm 2>/dev/null; grep sipdm /etc/fstab   # ver se já existe algo
sudo mkdir -p /sipdm
sudo mount -t nfs -o vers=3 nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm
df -hT /sipdm                 # esperado: cerca de 50 GB
ls -ldn /sipdm
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM /sistemas/sipdm nfs rw,sync,hard,timeo=50,retrans=2 0 0
Created symlink /run/systemd/system/remote-fs.target.wants/rpc-statd.service → /usr/lib/systemd/system/rpc-statd.service.
Sist. Arq.                       Tipo  Tam. Usado Disp. Uso% Montado em
nprdnfs01.ad.caixa:/fs_sipdm_des nfs    50G     0   50G   0% /sipdm
drwxrwxrwx 2 1000446 1000516 0 dez 21 18:18 /sipdm
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs vers=3,hard,_netdev 0 0
bash: nprdnfs01.ad.caixa:/fs_sipdm_des: Arquivo ou diretório inexistente
[root@caddeapllx1958 p585600]#
