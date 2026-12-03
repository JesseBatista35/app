Release SIACG-agenda-gde (definitionId 6743) ajustada para o modelo VM no EC DES, conforme solicitado:

Library: criada a SIACG-AGENDA-GDE-DES, com as variáveis do arquivo informado (banco, proxy, SSO e NFS), complementada com as variáveis de batch e JVM, e vinculada ao EC DES.

Stage EC DES: as tasks de OKD4 foram substituídas pelas tasks da esteira VM, no mesmo padrão de releases batch com Control-M:

Recupera Download Secure File Default NPRD
Cria_VM_Terraform (template controlm-21.300-AG-DATA-openjdk21-rhel93-v003, com OpenJDK 21 e agente Control-M)
Recupera_Pacote_AlteraConfig
NFS (nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIACG → /SIACG)
Deploy Batch
CONTROL-M (servidor sspdeaprlx0028)

Também foram incluídos os artifacts da esteira (esteira-jboss-vm-v2 e terraform-esteira) e as variáveis de VM e Control-M com escopo EC DES. Os grupos de variáveis de OKD ficaram restritos aos stages TQS, HMP e PRD.

EC TQS: mantido em OKD4, conforme solicitado. A migração pode ser feita após a validação em DES.

Observações:

A primeira execução do EC DES vai provisionar uma VM nova. Fica a cargo do time de desenvolvimento executar a release e validar.
Não existe repositório de config do SIACG-agenda-gde. Se a task Recupera_Pacote_AlteraConfig exigir esse repositório, será necessário criar o SIACG-agenda-gde-config.
Por ser uma VM nova, podem ser necessárias liberações de firewall (comunicação com o Control-M e com os bancos) e a liberação do export NFS para o IP da VM.

Em caso de falha na execução, favor abrir nova demanda informando a task e o log do erro.
