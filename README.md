1. Gravar no fstab

bash
cp -p /etc/fstab /etc/fstab.bkp_$(date +%Y%m%d_%H%M)
grep -qE '[[:space:]]/sipdm[[:space:]]' /etc/fstab || echo 'nprdnfs01.ad.caixa:/fs_sipdm_des /sipdm nfs vers=3,hard,_netdev 0 0' >> /etc/fstab
tail -3 /etc/fstab
systemctl daemon-reload

2. Validar pelo fstab

bash
umount /sipdm && mount /sipdm && df -hT /sipdm

Use mount /sipdm, e não o mount -a que passei antes. O fstab já tem o /sistemas/sipdm, do Isilon (nfsctcnprd), com hard. Se ele estiver desmontado e o Isilon não responder, o mount -a pode travar.

3. Descobrir o usuário do batch e testar a escrita

bash
ps -eo user,cmd | grep -Ei 'java|ctm|sipdm' | grep -v grep
ls -ld /sistemas/sipdm
bash
sudo -u <usuario_app> sh -c 'touch /sipdm/.teste && ls -ln /sipdm/.teste && rm /sipdm/.teste && echo OK'

Pontos de atenção

Não mexa no /sistemas/sipdm: a WO pede um compartilhamento novo em /sipdm, então os dois devem coexistir. Se a ideia era substituir o antigo, o solicitante precisa confirmar.
Permissão 777: a escrita deve funcionar, mas qualquer usuário da VM ou das partições liberadas pode conseguir gravar. Não restrinja agora, porque pode quebrar o acesso do mainframe. Se quiserem fechar, é preciso alinhar o UID/GID com o Storage e o mainframe.
Release: falta incluir o /sipdm nas variáveis NFS do sipdm-batch-vm, sem remover a entrada do Isilon.

Me manda a saída dos três passos. Com o /sipdm remontando pelo fstab e a escrita OK, a parte da VM está concluída.
