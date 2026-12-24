Prezados,

Informamos que o compartilhamento NFS solicitado foi montado no servidor do módulo sipdm-batch-vm, em DES.

- Servidor: caddeapllx1958.agil.nprd.caixa.gov.br
- Compartilhamento: nprdnfs01.ad.caixa:/fs_sipdm_des
- Ponto de montagem: /sipdm
- Protocolo: NFS versão 3
- Capacidade: 50 GB

Validações realizadas:
- Comunicação com o servidor NFS pelo IP de backup liberado (10.188.254.127);
- Montagem incluída no /etc/fstab e validada com desmontagem e remontagem;
- Teste de gravação e exclusão de arquivo realizado com sucesso;
- Release SIPDM-batch-01.07.00.55 executada em DES com sucesso, com o ponto /sipdm mantido após a execução.

Os 36 IPs das partições mainframe informados na solicitação constam na liberação do compartilhamento. A montagem no mainframe e a conversão EBCDIC/ASCII não foram realizadas nesta atividade e devem ser tratadas com a equipe responsável pelo mainframe.

Os pontos de montagem já existentes no servidor foram mantidos.

Observação: a
