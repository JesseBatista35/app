📚 LIBRARY SIACG-AGENDA-GDE-DES

No caixinhas ficam na library as variáveis da aplicação: banco, NFS, JVM, batch. As 19 que você já cadastrou continuam lá. Acrescente:

Nome	Valor
BATCH_HOME	/opt/batch/deploy
BATCH_LOG_DIR	/logs/siacg-agenda-gde
BATCH_PROFILE	des
JVM_HEAP_MIN	1024m
JVM_HEAP_MAX	2048m
JVM_METASPACE_MIN	256m
JVM_METASPACE_MAX	512m
VERSAO	$(Build.BuildNumber)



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
SIACG-agenda-gde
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
SIACG

SIACG-agenda-gde
Predefined variables
Filter by keywords
Scope


AG_JAVA_HOME
/opt/ctmage/JRE
AGCMNDATA
18008
AMBIENTE
des
AMBIENTE
tqs
AMBIENTE
hmp
AMBIENTE
prd
AMBIENTE_BUILD
build-images-ads
ATCMNDATA
8007
CGC_UNIDADE_DES
7390
CGC_UNIDADE_OPS
7259
CM_64_LIST
OS | AI | DATABASE
CM_LIST_SENT2CTMS
OS | AI | DATABASE
CMLIST
CMLIST
CODE_VERSION
9.0.21.200
CTMPERMHOSTS
sspdeaprlx0028
CTMSHOST
sspdeaprlx0028
FD_NUMBER
DRKAI.9.0.21.200
fortify_disable
false
http_context_additional
http_context_default
/siacg-agenda-gde
http_sso
no
PASSWORD_TRUSTSTORE
changeit
produto_nome_vm
Jboss EAP
produto_versao_vm
7.1

sistema_ambiente
des
sistema_nome
siacg-agenda-gde
SISTEMAAMBIENTE
des
SISTEMAAMBIENTE
tqs
SISTEMAAMBIENTE
hmp
SISTEMAAMBIENTE
prd
SISTEMANOME
SIACG-agenda-gde
SITE
ctc_nprd
SITE
okd4_nprd
SITE
okd4_nprd
SITE
okd4_prd
TemplateRelease_OKD
openshift/quarkus-caixa-release
tf_var_template_name
controlm-21.300-AG-DATA-openjdk21-rhel93-v003
UNIDADE
BR
vm_destroy_before_create

5 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

1 pipelines found

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Showing filters 1 through 2

Expanded

Collapsed

Expanded

Collapsed

Expanded

Collapsed

Expanded

Collapsed

Expanded

Collapsed

Skip to main content
projetos
/
Caixa
/
Pipelines
/
Library
Search









Library

SIACG-AGENDA-GDE-DES

Variable group
Properties
Variable group name
SIACG-AGENDA-GDE-DES
Description
WO0000082534383


Variables
AUTH_SERVER_URL
https://login.des.caixa/auth
BATCH_HOME
/opt/batch/deploy
BATCH_LOG_DIR
/logs/siacg-agenda-gde
BATCH_PROFILE
des
HTTP_NON_PROXY_HOSTS
*.caixa|*.corecaixa|*.extranet.caixa
HTTP_PROXY_HOST
proxydes.caixa
HTTP_PROXY_PORT
80
HTTPS_NON_PROXY_HOSTS
*.caixa|*.corecaixa|*.extranet.caixa
HTTPS_PROXY_HOST
proxydes.caixa
HTTPS_PROXY_PORT
80
JDBC_ORACLE_CONNECTION_URL
jdbc:oracle:thin:@cnpexdadvm01-scan4.extra.caixa.gov.br:1521/CDBD08NGPDB007
JDBC_ORACLE_PASSWORD
********
JDBC_ORACLE_USERNAME
ACG_DES_001
JDBC_SQLSERVER_CONNECTION_URL
jdbc:sqlserver://;serverName=cbrdedadnt006.extra.caixa.gov.br;port=21155;databaseName=ACGDB001;trustServerCertificate=true;useBulkCopyForBatchInsert=true
JDBC_SQLSERVER_PASSWORD
********
JDBC_SQLSERVER_USER
acg_des_001
JVM_HEAP_MAX
2048m
JVM_HEAP_MIN
1024m
JVM_METASPACE_MAX
512m
JVM_METASPACE_MIN
256m
PATH_DESTINO
/SIACG
PATH_NFS
/ifs/CADSVISISD4/SERVIDORES/CEPTIRJ/NPRD/B2B/SIACG
SERVER_NFS
nfsctcnprd.ctc.caixa
SIZE_VOLUME
200Gi
SSO_URL_INTERNET
https://logindes.caixa.gov.br
SSO_URL_INTRANET
https://login.des.caixa
VERSAO
$(Build.BuildNumber)
