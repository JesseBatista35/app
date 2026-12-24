1. Validar rede e export no caddeapllx1958

bash
ip -br a
NFS_IP=$(getent ahostsv4 nprdnfs01.ad.caixa | awk 'NR==1{print $1}'); echo "$NFS_IP"
ip route get "$NFS_IP"        # o "src" tem que ser 10.188.254.127
timeout 5 bash -c "</dev/tcp/$NFS_IP/2049" && echo "2049 OK" || echo "2049 FALHOU"
showmount -e nprdnfs01.ad.caixa | grep sipdm

2. Se estiver tudo OK, montar em NFSv3

bash
ls -la /sipdm 2>/dev/null; grep sipdm /etc/fstab   # ver se já existe algo
sudo mkdir -p /sipdm
sudo mount -t nfs -o vers=3 nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm
df -hT /sipdm                 # esperado: cerca de 50 GB
ls -ldn /sipdm

3. Testar a escrita com o usuário do batch

bash
sudo -u <usuario_app> sh -c 'touch /sipdm/.teste && rm /sipdm/.teste && echo OK'

4. Persistir no /etc/fstab e validar

nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs vers=3,hard,_netdev 0 0
bash
sudo umount /sipdm && sudo mount -a && df -hT /sipdm

Depois, configure o mesmo ponto nas variáveis NFS da release do sipdm-batch-vm, para a montagem não depender só do ajuste manual. O SICCV-batch, com as variáveis NFS_*_VM, serve de modelo.

Se falhar

Sintoma	Causa provável	Quem resolve
src diferente de 10.188.254.127	Rota ou interface	Rota no host. Se for port group, Infra, já que você está sem vCenter
src certo, mas 2049 falha	Rede de backup, como no SICCV	CETEL/Infra
access denied	IP de origem fora do export	Storage
Monta, mas não grava	Dono, permissão ou root_squash	Ajustar UID/GID; se for root_squash, Storage

A conversão EBCDIC/ASCII normalmente é definida na montagem do lado z/OS, não na VM. Vale confirmar com o time de mainframe quem vai montar lá.

Me manda a saída do passo 1 que eu digo se dá para montar ou para quem encaminhar.
