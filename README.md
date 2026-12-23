1. Acessem Serviços > Armazenamento > Armazenamento NAS.
2. Selecionem o sistema SIAVL, módulo SIAVL-backend-tradicional, ambiente DES, NAS do tipo Sistema.
3. Escolham Nova solicitação de armazenamento.
4. Marquem "cadastrar mais IPs" e informem os workers do OKD4 NPRD: 10.116.208.39 a 10.116.208.106.
5. Tipo de compartilhamento: NFS. Informem também o tamanho, a unidade solicitante e o ponto de montagem.
6. Em Observações, colem:
"Disco NFS para aplicação em OKD4, cluster NPRD (api.nprd.caixa), namespace siavl-des. Liberar leitura e escrita para todos os 68 workers do cluster: 10.116.208.39 a 10.116.208.106 (ceadecldlx019 a ceadecldlx086). Seguir o mesmo padrão dos exports fs_sitch e fs_sisib do nprdnfs01.ad.caixa, já montados no OKD."
7. Confiram e cliquem em Solicitar Disco.

Os caminhos configurados hoje são /siavl/imagens (WhatsApp) e /apl/siavl/email/ (e-mail). Me confirmem se os dois precisam de disco e se vocês precisam dos arquivos antigos ou podemos começar com o disco vazio.
