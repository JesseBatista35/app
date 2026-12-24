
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
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# cp -p /etc/fstab /etc/fstab.bkp_$(date +%Y%m%d_%H%M)
grep -qE '[[:space:]]/sipdm[[:space:]]' /etc/fstab || echo 'nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs vers=3,hard,_netdev 0 0' >> /etc/fstab
tail -3 /etc/fstab
systemctl daemon-reload
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM /sistemas/sipdm nfs rw,sync,hard,timeo=50,retrans=2 0 0
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW /NFS/PARCEIROS/SIPDM nfs rw,sync,hard,timeo=50,retrans=2 0 0
nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs vers=3,hard,_netdev 0 0
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# umount /sipdm && mount /sipdm && df -hT /sipdm
Sist. Arq.                       Tipo  Tam. Usado Disp. Uso% Montado em
nprdnfs01.ad.caixa:/fs_sipdm_des nfs    50G     0   50G   0% /sipdm
[root@caddeapllx1958 p585600]# ps -eo user,cmd | grep -Ei 'java|ctm|sipdm' | grep -v grep
ls -ld /sistemas/sipdm
root     /opt/ctmage/JRE/bin/java -Xmx256m -XX:+UseG1GC -XX:+CrashOnOutOfMemoryError -agentpath:/opt/ctmage/ctm/exe/libBMCJW.so -Djava.io.tmpdir=/tmp -Djava.net.preferIPv4Stack=true -Doverride.default.services= -Dspring.profiles.active=tcp -DCTMAG.CONFIG.DBGLVL=0 -Dctm.logs.dir=/opt/ctmage/ctm/proclog -Dlogging.config=/opt/ctmage/ctm/data/logback.xml -Dctm.data.dir=/opt/ctmage/ctm/data -XX:+HeapDumpOnOutOfMemoryError -Dstdout=/opt/ctmage/ctm/proclog/agjstd_17888-2026-12-18.0.tmp -DLIMIT_LOG_VERSIONS=8 -DLIMIT_LOG_FILE_SIZE=10 -jar /opt/ctmage/ctm/exe/ag-app.jar
root     /opt/ctmage/ctm/exe/p_ctmag
root     /opt/ctmage/ctm/exe/p_ctmat
root     /opt/ctmage/ctm/exe/p_ctmatw -ATW_NAME ATW000
drwxrwxrwx+ 5 1546996 20000706 70 set  9  2025 /sistemas/sipdm
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# sudo -u <usuario_app> sh -c 'touch /sipdm/.teste && ls -ln /sipdm/.teste && rm /sipdm/.teste && echo OK'
bash: usuario_app: Arquivo ou diretório inexistente
[root@caddeapllx1958 p585600]#
