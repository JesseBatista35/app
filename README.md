Descubra os IPs pelo que já funciona. SITCH e SISIB já montam NFS do nprdnfs01.ad.caixa no OKD DES. Veja o que foi liberado para eles:

bash
showmount -e nprdnfs01.ad.caixa | grep -iE 'sitch|sisib'

O que aparecer ao lado do caminho (faixa ou lista de IPs) é o que o time deve pedir igual. Se o comando não responder, liste os nós:

bash
oc get nodes -o wide
