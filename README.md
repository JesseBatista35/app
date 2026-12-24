
[root@caddeapllx1958 p585600]# cp -p /etc/nfsmount.conf /etc/nfsmount.conf.bkp_$(date +%Y%m%d_%H%M)
grep -q 'MountPoint "/sipdm"' /etc/nfsmount.conf || printf '\n[ MountPoint "/sipdm" ]\nNfsvers=3\n' >> /etc/nfsmount.conf
umount /sipdm && mount /sipdm

echo "--- fstab";  grep -i sipdm /etc/fstab
echo "--- mount";  mount | grep -i sipdm
echo "--- escrita"; sudo -u p585600 sh -c 'touch /sipdm/.teste && rm /sipdm/.teste && echo OK'
mount: (hint) your fstab has been modified, but systemd still uses
       the old version; use 'systemctl daemon-reload' to reload.
--- fstab
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM /sistemas/sipdm nfs rw,sync,hard,timeo=50,retrans=2 0 0
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW /NFS/PARCEIROS/SIPDM nfs rw,sync,hard,timeo=50,retrans=2 0 0
nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs rw,sync,hard,timeo=50,retrans=2 0 0
--- mount
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM on /sistemas/sipdm type nfs4 (rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.108)
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW on /NFS/PARCEIROS/SIPDM type nfs4 (rw,relatime,sync,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,clientaddr=192.168.224.155,local_lock=none,addr=192.168.224.109)
nprdnfs01.ad.caixa:/fs_sipdm_des on /sipdm type nfs (rw,relatime,sync,vers=3,rsize=131072,wsize=524288,namlen=255,hard,proto=tcp,timeo=50,retrans=2,sec=sys,mountaddr=10.188.5.142,mountvers=3,mountport=300,mountproto=udp,local_lock=none,addr=10.188.5.142)
--- escrita
OK
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
