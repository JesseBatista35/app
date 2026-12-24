Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Library
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings

Library

SIPDM-BATCH-DES*

Variable group
Properties
Variable group name
SIPDM-BATCH-DES
Description
INCLUINDO AS VARIAVEIS NFS_DIRETORIO e NFS_DIRETORIO_B2B


Variables
AGCMNDATA
7006
API_KEY
l77eb59735a0c1499fb249d918b8587d86
APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=99ee6c02-0bc8-4c2e-8109-b744a54e07ae;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/"
APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
APPLICATIONINSIGHTS_ROLE_NAME
SIPDM-batch-des
APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
APPLICATIONINSIGHTS_SELF_DIAGNOSTICS
DEBUG
ATCMNDATA
7005
CAMINHO_LOG
log
CHUNK_QUANT_ITENS_POR_PROCESSO
10000
CLIENT_ID
cli-ser-pdm
CLIENT_SECRET
40bf7bd7-c45e-4312-9838-fde68a9a412e
CTMPERMHOSTS
10.116.99.99
CTMSHOST
10.116.99.99
DB_INSERT_SIZE
1000
JAVA_OPTIONS_APPEND
-Djavax.net.ssl.trustStore=/opt/batch/securefiles/caixa-truststore-acteste-nprd.jks -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=JKS -Xms1024m -Xmx4096m -XX:+UseG1GC -XX:MaxGCPauseMillis=200
LOG_LEVEL
DEBUG
LOG4J_APPENDER_CHAINSAW_APPEND
false
LOG4J_APPENDER_CHAINSAW_MAXBACKUPINDEX
2
LOG4J_APPENDER_CHAINSAW_MAXFILESIZE
100MB
LOG4J_APPENDER_CHAINSAW_THRESHOLD
debug
LOG4J_LOGGER_ORG_SPRINGFRAMEWORK_BATCH_SAMPLE
debug
LOG4J_LOGGER_ORG_SPRINGFRAMEWORK_JDBC
info
NFS_DIRETORIO
/sistemas/sipdm
NFS_DIRETORIO_B2B
/NFS/PARCEIROS/SIPDM
NFS_ENDPOINT_ISILON
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM
NFS_ENDPOINT_ISILON_2
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CETAD/SIPDM_TQS_FGW
NFS_MOUNT_POINT_ISILON
/sistemas/sipdm
NFS_MOUNT_POINT_ISILON_2
/NFS/PARCEIROS/SIPDM
NSGD_ENDPOINT
https://api.des.caixa:8443/conta-deposito/bloqueios
SIPDM_MAIL_ENABLED
true
SIPDM_MAIL_FROM
SIPDM_MAIL_HOST
smtptest.correiolivre.caixa
SIPDM_MAIL_PASSWORD
SIPDM_MAIL_PORT
25
SIPDM_MAIL_TO
SIPDM_MAIL_USERNAME
SIZE_VOLUME
2GB
SPRING_BATCH_JDBC_TABLE_PREFIX
pdm_bch_
SPRING_DATASOURCE_PASSWORD
${SQLSERVER_PASSWORD}
SPRING_DATASOURCE_TIMEOUT
600000
SPRING_DATASOURCE_URL
"jdbc:sqlserver://10.116.100.127:1433;databaseName=PDMDB001;encrypt=false;"
SPRING_DATASOURCE_USERNAME
spdmds01
SPRING_METRICS_EXPORT_ENABLED
true
SQLSERVER_PASSWORD
********
URL_ACCESS_TOKEN
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
NFS_ENDPOINT_VM
nprdnfs01.ad.caixa:/fs_sipdm_des
NFS_MOUNT_POINT_VM
/sipdm




Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
/
Releases
/
SICCV-batch
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings
All pipelines

SICCV

SICCV-batch
Predefined variables
Usuario-Azure-DevOps (12)
Scopes: Release
OKD-PRODUTOS (8)
Credenciais para o Cluster OKD4 de PRODUTOS
Scopes: Release
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
TERRAFORM-ESTEIRA-COMMON (11)
WO0000079295714 - add variável INFRAFACIL
Scopes: Release
ANSIBLE_JBOSS_VM_VERSION_3 (11)
WO0000072264656 - Config Portal Infrafácil NO_PROXY cadsvgerap027-1.intra.caixa.gov.br, 10.122.144.168
Scopes: Release
ADAPTER_VARIABLES (9)
Variáveis disponíveis para todas os projetos do tipo ADAPTER.
Scopes: Release
TERRAFORM-ESTEIRA-NPRD (15)
Variáveis do terraform para automação de ambientes
Scopes: EC DES,EC TQS,EC HMP
sample-java-des (18)
WO0000081293906 - SISME
Scopes: EC DES,EC TQS
Compartilhamentos (4)
Scopes: EC DES,EC TQS,EC HMP,EC PRD CTC,EC PRD DTC
SICCV-batch-des (28)
WO0000079799413

Scopes: EC DES
BASECM
10.192.230.39
CV_SENHAORACLE
********
CV_USUARIOORACLE
CCVUSR02
DATABASENAME
orad01bc
HOSTNAME
cnpexdadvm01-scan8.extra.caixa.gov.br
HOSTNAME2
10.116.101.25
MAQUINA
10.116.89.184
MQCHANNEL
CHANNEL.FRONTEND.DES
MQHOSTNAME
mqdes.desenvolvimento.extracaixa
MQNOMEFILAREQ
LQ.REQ.SERVICO.SISGD.SICCV
MQNOMEFILARSP
LQ.RSP.SERVICO.SISGD.SICCV
MQPORTNUMBER
1414
MQUSER
C071002
NFS_ENDPOINT_ISILON
nfsctcnprd.ctc.caixa:/ifs/CADSVISISD4/SERVIDORES/CEPTISP/SICCV
NFS_MOUNT_POINT_ISILON
/SICCV
PORTNUMBER
1521
PORTNUMBER2
1521
QUEUEMANAGER
QM_broker01_DES
REPOSITORIO
OD
SENHASERVICO
********
SENHASERVICOBATCH
12314678
SONAR_HOST_UR
https://sonar-esteira.apps.produtos4.caixa/dashboard?&id=SICCV-batch
SONAR_PROJECT_KEY
SICCV-batch
SONAR_PROJECT_NAME
SICCV-batch
SONAR_TOKEN
[![Quality Gate Status](https://sonar-esteira.apps.produtos4.caixa/api/project_badges/measure?branch=develop&project=SICCV-batch&metric=alert_status&token=sqb_395d0d48142a87f2a9794bccc685f4329483f911)](https://sonar-esteira.apps.produtos4.caixa/dashboard?id=SICCV-batch)
USUARIOSERVICO
SCCVD001
USUARIOSERVICOBATCH
TESTE001
aaaaaaa
aaaa
SICCV-batch-tqs (24)
WO0000081782658
Scopes: EC TQS
sample-java-hmp (13)
WO0000081430821
Scopes: EC HMP
SICCV-batch-hmp (21)
RTSK00015495 RLSE00012650
Scopes: EC HMP
TERRAFORM-ESTEIRA-PRD-CTC-NPCN (15)
Variáveis do terraform para automação de ambientes TERRAFORM_VSPHERE_POOL - RP_ESTEIRAS_AGEIS_NPCN_CTC_V7 13/03/2025
Scopes: EC PRD CTC
sample-java-prd (10)
Scopes: EC PRD CTC,EC PRD DTC
TERRAFORM-ESTEIRA-PRD-DTC-PCN (13)
Variáveis do terraform para automação de ambientes
Scopes: EC PRD DTC
|Manage variable groups
Expanded

Collapsed

Collapsed

Expanded

4 pipelines found

Row 4

Showing filters 1 through 2

Showing 26 deployments

Row 2

Row 5

Row 2

Showing filters 1 through 2

126 pipelines found

Select a release pipeline to view its releases

5 pipelines found

Row 3

Showing filters 1 through 2


