Problema:
A release falha na etapa "Terraform apply" com o erro "Invalid index" (main.tf, linhas 226 e 227).

Análise realizada:
- O template da VM foi alterado de controlm9p-openjdk17-rhel93-v006 para controlm-21.200-AG-DATA-openjdk17-rhel93-v004, e por isso o Terraform tenta recriar a máquina.
- A recriação falha porque as credenciais do Satellite usadas nessa etapa não constam no state do Terraform para esta VM (extra_config vazio).
- Foi feito um teste com o template anterior e com a opção vm_destroy_before_create habilitada, e o mesmo erro ocorreu na etapa "Terraform destroy".

Solicitação:
Avaliar o cenário da VM no vCenter e aplicar a solução adequada para que a release do ambiente TQS seja concluída.

Caso a solução envolva recriar a VM ou alterar seus discos, favor alinhar previamente com o solicitante, Jardiano Silva (F945155).

Permaneço à disposição para executar novamente a release e validar o ambiente após a atuação.

Atenciosamente,
Jessé Batista
