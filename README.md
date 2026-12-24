Prezados,

Informamos que o compartilhamento NFS solicitado foi montado no servidor do módulo sipdm-batch-vm, em DES, e incluído na configuração da esteira.

- Servidor: caddeapllx1958.agil.nprd.caixa.gov.br
- Compartilhamento: nprdnfs01.ad.caixa:/fs_sipdm_des
- Ponto de montagem: /sipdm
- Protocolo: NFS versão 3
- Capacidade: 50 GB

Atividades realizadas:
- Inclusão das variáveis NFS_ENDPOINT_VM e NFS_MOUNT_POINT_VM no grupo SIPDM-BATCH-DES;
- Execução da release SIPDM-batch-01.07.00.55 em DES com sucesso, com a montagem do /sipdm realizada pela esteira;
- Ajuste no servidor para uso do NFS versão 3 no /sipdm, conforme solicitado;
- Teste de gravação e exclusão de arquivo realizado com sucesso.

Os pontos de montagem já existentes no servidor foram mantidos.

Os 36 IPs das partições mainframe informados na solicitação constam na liberação do compartilhamento. A montagem no mainframe e a conversão EBCDIC/ASCII não foram realizadas nesta atividade e devem ser tratadas com a equipe responsável pelo mainframe.

Observação: em caso de recriação da máquina, a esteira refaz a montagem automaticamente, sendo necessário reaplicar no servidor apenas o ajuste da versão 3 do NFS.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
