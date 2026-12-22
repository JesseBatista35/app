1. Validar, sem alterar nada
bash
hostname -f
ip -br a
NFS_IP=$(getent ahostsv4 nfsctcnprd.ctc.caixa | awk 'NR==1{print $1}'); echo "$NFS_IP"
ip route get "$NFS_IP"          # esperado: src 192.168.242.65
timeout 5 bash -c "</dev/tcp/$NFS_IP/2049" && echo "2049 OK" || echo "2049 FALHOU"
showmount -e nfsctcnprd.ctc.caixa | grep -i SIACG
rpm -q nfs-utils
ls -la /SIGEC; findmnt /SIGEC; grep -n SIGEC /etc/fstab
id jboss

Se /SIGEC já tiver arquivos locais, pare aqui: a montagem vai escondê-los.

2. Montar
bash
mkdir -p /SIGEC
mount -t nfs nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIACG /SIGEC
df -hT /SIGEC
ls -lan /SIGEC
sudo -u jboss sh -c 'touch /SIGEC/.teste_sigec && rm /SIGEC/.teste_sigec' && echo "escrita OK"
3. Persistir, se o passo 2 deu certo
bash
cp -p /etc/fstab /etc/fstab.bkp_$(date +%Y%m%d_%H%M)
echo 'nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIACG /SIGEC nfs defaults,_netdev 0 0' >> /etc/fstab
umount /SIGEC && mount -a && findmnt /SIGEC
4. Library do módulo (escopo TQS)

Se ele usar a esteira-jboss-vm-v2, siga o padrão do SIEXC:

NFS_ENDPOINT_ISILON_4 = nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIACG
NFS_MOUNT_POINT_ISILON_4 = /SIGEC

Antes, veja se já existem outras variáveis NFS_*. O nfs.py pareava endpoint e ponto de montagem pela ordem, não pelo sufixo.

Se falhar
Sintoma	Causa provável	Quem trata
src diferente de 192.168.242.65	Rota ou interface de backup	Você (ens224/port group) ou CETEL
Timeout na 2049	Rede de backup ou instabilidade do Isilon	CETEL ou Armazenamento
access denied by server	IP fora do export ou origem errada	Confira o src; se correto, Armazenamento
Export não aparece no showmount	Path não exportado nesse nível	Armazenamento
Monta, mas o jboss não grava	UID/GID ou permissão no Isilon	Armazenamento, com aval do SIACG

Me mande a saída do passo 1 e eu confirmo se dá para montar.
