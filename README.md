Vou conferir como foram resolvidos os casos parecidos de NFS em VM da esteira e já te trago a análise.

O storage já fez a parte dele nesta WO. Falta montar o NFS na VM do sipdm-batch-vm e deixar a montagem configurada na esteira. Mainframe e conversão EBCDIC/ASCII não são tratados na VM.

Item	Valor
VM	caddeapllx1958 (10.116.198.220)
Export	nprdnfs01.ad.caixa:/fs_sipdm_des (50 GB)
Ponto de montagem	/sipdm
Versão	NFS 3

IPs liberados no export

Os 36 IPs do mainframe conferem com o pedido.
Da VM, só entrou o 10.188.254.127. O 192.168.224.155 e o IP real (10.116.198.220) ficaram de fora.
A montagem só deve funcionar se a VM sair pelo 10.188.254.127. Se sair por outro IP, o provável é "access denied" ou timeout.
A nota cita 10.184.0.0/14, faixa que vai até 10.187.255.255 e não inclui o 10.188.254.127. Se for a rede do storage, a VM precisa de rota até ela pela interface de backup.

1. Validar rede e export na VM

bash
ip -br a
NFS_IP=$(getent ahostsv4 nprdnfs01.ad.caixa | awk 'NR==1{print $1}'); echo "$NFS_IP"
ip route get "$NFS_IP"
timeout 5 bash -c "</dev/tcp/$NFS_IP/2049" && echo "2049 OK" || echo "2049 FALHOU"
showmount -e nprdnfs01.ad.caixa | grep sipdm
ls -la /sipdm; findmnt /sipdm; grep -n sipdm /etc/fstab

No ip route get, o src precisa ser 10.188.254.127.

2. Se estiver tudo certo, testar a montagem

bash
sudo mkdir -p /sipdm
sudo mount -t nfs -o vers=3 nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm
df -hT /sipdm; ls -ld /sipdm
sudo -u jboss sh -c 'touch /sipdm/.teste && rm /sipdm/.teste' && echo "escrita OK"

Troque jboss se o batch rodar com outro usuário.

3. Deixar definitivo pela esteira

Inclua o endpoint e o ponto de montagem na Library do sipdm-batch-vm em DES e rode a release. Use como modelo as variáveis NFS_*_VM do grupo SICCV-batch-tqs, que também não é Isilon. Se ficar só no fstab, a montagem pode se perder caso a VM seja recriada.

Se falhar

src diferente ou sem rota: é rede. No SICCV-batch, a solução foi ajustar a máscara e o port group da ens224.
src certo, mas 2049 falhando: verifique rota e firewall com a CETEL.
"access denied" ou export ausente: devolva à CESTI53 para corrigir a liberação.
Monta, mas não grava: peça à CESTI53 para ajustar dono e permissão do export.

Me manda a saída do passo 1 que eu te digo qual é o caso.
