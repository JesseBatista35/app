Prezados,

Encaminhamos a demanda para análise da INFRA, pois a release do SIRSA-batch (DES) está falhando por indisponibilidade do repositório utilizado pela esteira.

Erro:
- Etapa: Configurando Monitoração (esteira-batch)
- Task: node_exporter : Copia o Apache Exporter para o servidor
- Servidor de destino: caddeapllx1369.agil.nprd.caixa.gov.br
- URL: http://10.122.154.12/deploy/node_exporter
- Mensagem: Request failed: <urlopen error timed out>
- Data/hora: 23/12/2026 às 09:44

Análise:
O IP 10.122.154.12 corresponde à VM CBRSVAPRLX017 (Repositório Red Hat Linux / Repositório script Catálogo de Software). Em consulta ao SINCC, com coleta de 21/12/2026, constam dois registros, ambos com status Desligado e sem IP:
- CBRSVAPRLX017_NAO_CONECTAR
- CBRSVAPRLX017_restore_04112026

Conforme informado anteriormente pela CAIXA, a VM foi isolada por motivo de segurança. Por isso, não realizamos nenhuma ação sobre ela e não estamos solicitando sua religação sem o aval da Segurança.

Solicitamos:
1. Informar se há previsão de retorno do repositório ou um servidor substituto homologado.
2. Havendo substituto, disponibilizar o node_exporter nele, informar a nova URL e garantir o acesso a partir dos servidores NPRD.
3. Caso não haja previsão, orientar como proceder com as esteiras que dependem desse repositório.

Impacto:
A release do SIRSA-batch em DES não é concluída. Outras releases que baixam arquivos desse mesmo endereço também podem falhar.

O log da execução segue em anexo.
