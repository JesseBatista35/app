85600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con up ens256
Conexão ativada com sucesso (caminho D-Bus ativo: /org/freedesktop/NetworkManager/ActiveConnection/3212)
[p585600@caddeapllx1790 ~]$ C
-sh: C: comando não encontrado
[p585600@caddeapllx1790 ~]$ ^C
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ ip -br addr show ens256
ens256           UP             192.168.243.3/19 fe80::250:56ff:fe82:249d/64
[p585600@caddeapllx1790 ~]$ ip route get 192.168.224.102
192.168.224.102 dev ens256 src 192.168.243.3 uid 10585600
    cache
[p585600@caddeapllx1790 ~]$ timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"
2049 OK
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ grep -E "BOOTPROTO|IPADDR|PREFIX|DEFROUTE" /etc/sysconfig/network-scripts/ifcfg-ens256
BOOTPROTO=none
DEFROUTE=no
IPV6_DEFROUTE=yes
IPADDR=192.168.243.3
PREFIX=19
[p585600@caddeapllx1790 ~]$
