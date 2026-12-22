
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# ip -br a
ip route get $(getent hosts hypernprd12.ad.caixa | awk '{print $1; exit}')
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             10.116.202.82/19 fe80::250:56ff:fe82:4d60/64
ens224           UP             192.168.243.75/19 fe80::250:56ff:fe82:16f4/64
ens256           UP             10.188.8.233/16 fe80::250:56ff:fe82:cc83/64
10.188.0.13 dev ens256 src 10.188.8.233 uid 0
    cache
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]# mkdir -p /sigov
mount -t nfs hypernprd12.ad.caixa:/fs_sigov /sigov
sudo -u jboss sh -c 'touch /sigov/teste && rm /sigov/teste' && echo OK
umount /sigov
sed -i.bkp '/fs_sigov/d' /etc/fstab
grep sigov /etc/fstab
OK
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
[root@caddeapllx2896 p585600]#
