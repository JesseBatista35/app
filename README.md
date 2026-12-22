
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# ip -br a show ens224
ens224           UP             192.168.243.75/19 fe80::250:56ff:fe82:16f4/64
[root@caddeapllx2896 p585600]# df -hT /sigov
df: /sigov: Arquivo ou diretório inexistente
[root@caddeapllx2896 p585600]# grep sigov /etc/fstab
hypernprd12.ad.caixa:/fs_sigov \040/sigov nfs rw,sync,hard,timeo=50,retrans=2 0 0
[root@caddeapllx2896 p585600]# jboss sh -c 'touch /sigov/teste && rm /sigov/teste' && echo OK
bash: jboss: comando não encontrado
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# sudo -u jboss sh -c 'touch /sigov/teste && rm /sigov/teste' && echo OK
touch: não foi possível tocar '/sigov/teste': Arquivo ou diretório inexistente
[root@caddeapllx2896 p585600]#
