1. Confirme a rede na VM

bash
ip -br a
ip route get $(getent hosts hypernprd12.ad.caixa | awk '{print $1; exit}')

O esperado é a rota sair pela terceira placa, com src 10.188.8.233.

2. Teste a montagem e limpe a linha errada

bash
mkdir -p /sigov
mount -t nfs hypernprd12.ad.caixa:/fs_sigov /sigov
sudo -u jboss sh -c 'touch /sigov/teste && rm /sigov/teste' && echo OK
umount /sigov
sed -i.bkp '/fs_sigov/d' /etc/fstab
grep sigov /etc/fstab
