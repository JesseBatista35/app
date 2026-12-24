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
SIAVL-atddigital-backend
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
SIAVL

SIAVL-atddigital-backend
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (6)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SIAVL-ATDDIGITAL-BACKEND-DES (36)
Grupo de variáveis de SIAVL-ATDDIGITAL-BACKEND-DES

Scopes: EC DES
SPRING_DATASOURCE_PASSWORD
********
_ENV.AMBIENTE
des
_ENV.APIMANAGER_KEY
'${SIAVL_BT_APIKEY}'
_ENV.APIMANAGER_URL
https://api.des.caixa:8443
_ENV.APPLICATIONINSIGHTS_CONFIGURATION_CONTENT
'{"sampling":{"overrides":[{"telemetryType":"request","attributes":[{"key":"url.path","value":"^\\/actuator\\/health(?:\\/.*)?$","matchType":"regexp"}],"percentage":0}]}}'
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=b0142390-50c9-495e-85b4-7b2ade8fc1cf;IngestionEndpoint=https://brazilsoutheast-0.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsoutheast.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIAVL-ATDDIGITAL-DES
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.CERT_REQUIRED
false
_ENV.ISSUERS_REALMS_INTRANET
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks"
_ENV.PERIODO_REQUEST
60s
_ENV.QTD_REQUESTS_SMS
5
_ENV.SIAVL_BACKEND_ATDDIGITAL
https://siavl-atddigital-backend-des.apps.nprd.caixa
_ENV.SIAVL_CODIGO_CANAL
9746
_ENV.SIAVL_SIECM_SSO_CLIENT_ID
cli-ser-avl
_ENV.SIAVL_SIECM_SSO_CLIENT_SECRET
'${CLISERAVL_SSO_INTRA}'
_ENV.SIAVL_TRANSACAO_ATIVACAO
999990993
_ENV.SPRING_CONFIG_IMPORT
optional:configtree:/usr/src/app/secrets_files/
_ENV.SPRING_DATASOURCE_PASSWORD
'${SAVLSD01_ORACLE}'
_ENV.SPRING_DATASOURCE_URL
"jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/orad04bc"
_ENV.SPRING_DATASOURCE_USERNAME
SAVLSD01
_ENV.SPRING_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.SSO_INTERNET_URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.SSO_INTER_SIPER_URL
https://logindes.caixa.gov.br/auth/realms/r_inter_siper
_ENV.TIMEDOUT_REQUEST
0
_ENV.URL_GED_API
https://siecm.des.caixa/siecm-web/ECM/v1
_ENV.URL_GED_API_ECM
https://siecm.des.caixa/siecm-web/ECM
_ENV.URL_INTRANET_SSO
https://login.des.caixa/
_ENV.URL_SIGMS_TELEFONE
"sms/adesao/v4/adesoes/servico-documento?servico=ALERTA_FINANCEIRO&icCpfCnpj=CPF&cpfCnpj="
_ENV.URL_SIPNC_LOG
plataforma-unificada/trilha/v1/registros
_ENV.URL_SISET_ENVIAR_TOKEN
"login-caixa/intranet/codigos/v5/codigos/sms"
_ENV.URL_SISET_VALIDAR_TOKEN
login-caixa/intranet/codigos/codigos/%s/validar
_ENV.URL_XID
https://api.des.caixa:8443
SIAVL-ATDDIGITAL-BT-VAULT-DES (1)
WO0000081167000 - Criação de library
Scopes: EC DES
BT_SECRETS_LIST
SIAVL_DES/CLISERAVL_SSO_INTRA,SIAVL_DES/SAVLSD01_ORACLE,SIAVL_DES/SIAVL_BT_APIKEY
SIAVL-BT-VAULT-SECRET-DES (2)
WO0000081317011
Scopes: EC DES
BT_CLIENT_ID
0df21669-5cc8-48c4-852d-4bac699fe692
BT_CLIENT_SECRET
********
SIAVL-ATDDIGITAL-BACKEND-TQS (34)
Grupo de variáveis de SIAVL-ATDDIGITAL-BACKEND-TQS
Scopes: EC TQS
SIAVL_SIECM_SSO_CLIENT_SECRET
04908642-8015-422f-af4c-bc9269464913
SPRING_DATASOURCE_PASSWORD
********
_ENV.AMBIENTE
tqs
_ENV.APIMANAGER_KEY
l7xx2b6f4c64f3774870b0b9b399a77586f5
_ENV.APIMANAGER_URL
https://api.des.caixa:8443
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=b0142390-50c9-495e-85b4-7b2ade8fc1cf;IngestionEndpoint=https://brazilsoutheast-0.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsoutheast.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIAVL-ATDDIGITAL-TQS
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.CERT_REQUIRED
false
_ENV.ISSUERS_REALMS_INTRANET
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks"
_ENV.PERIODO_REQUEST
60s
_ENV.QTD_REQUESTS_SMS
5
_ENV.SIAVL_BACKEND_ATDDIGITAL
https://siavl-atddigital-backend-tqs.apps.nprd.caixa
_ENV.SIAVL_CODIGO_CANAL
9746
_ENV.SIAVL_SIECM_SSO_CLIENT_ID
cli-ser-avl
_ENV.SIAVL_SIECM_SSO_CLIENT_SECRET
04908642-8015-422f-af4c-bc9269464913
_ENV.SIAVL_TRANSACAO_ATIVACAO
999990993
_ENV.SPRING_DATASOURCE_URL
"jdbc:oracle:thin:@cnpexdadvm01-scan11.extra.caixa.gov.br:1521/orat04bc"
_ENV.SPRING_DATASOURCE_USERNAME
SAVLST02
_ENV.SPRING_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.SSO_INTERNET_URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.SSO_INTER_SIPER_URL
https://logindes.caixa.gov.br/auth/realms/r_inter_siper
_ENV.TIMEDOUT_REQUEST
0
_ENV.URL_GED_API
https://siecm.des.caixa/siecm-web/ECM/v1
_ENV.URL_GED_API_ECM
https://siecm.des.caixa/siecm-web/ECM
_ENV.URL_INTRANET_SSO
https://login.des.caixa/
_ENV.URL_SIGMS_TELEFONE
"sms/adesao/v4/adesoes/servico-documento?servico=ALERTA_FINANCEIRO&icCpfCnpj=CPF&cpfCnpj="
_ENV.URL_SIPNC_LOG
plataforma-unificada/trilha/v1/registros
_ENV.URL_SISET_ENVIAR_TOKEN
"login-caixa/intranet/codigos/v5/codigos/sms"
_ENV.URL_SISET_VALIDAR_TOKEN
login-caixa/intranet/codigos/codigos/%s/validar
_SECRET.SPRING_DATASOURCE_PASSWORD
#{SPRING_DATASOURCE_PASSWORD}#
SIAVL-ATDDIGITAL-BACKEND-HMP (1)
Grupo de variáveis de SIAVL-ATDDIGITAL-BACKEND-HMP
Scopes: EC HMP
OKD-4-APL (12)
Scopes: EC PRD
SIAVL-ATDDIGITAL-BACKEND-PRD (35)
Grupo de variáveis de SIAVL-ATDDIGITAL-BACKEND-PRD
Scopes: EC PRD
|Manage variable groups
Select a release pipeline to view its releases

4 pipelines found

Select a release pipeline to view its releases

3 pipelines found

Row 2

Row 2

Row 2

Row 2

Row 2

33 pipelines found

Select a release pipeline to view its releases

4 pipelines found

Row 2

Row 2

Row 2

Showing filters 1 through 2

Row 2

Showing 26 deployments

Row 2

Showing filters 1 through 2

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
SIAVL-ATDDIGITAL-BACKEND-DES

Variable group
Properties
Variable group name
SIAVL-ATDDIGITAL-BACKEND-DES
Description
Grupo de variáveis de SIAVL-ATDDIGITAL-BACKEND-DES


Variables
_ENV.AMBIENTE
des
_ENV.APIMANAGER_KEY
'${SIAVL_BT_APIKEY}'
_ENV.APIMANAGER_URL
https://api.des.caixa:8443
_ENV.APPLICATIONINSIGHTS_CONFIGURATION_CONTENT
'{"sampling":{"overrides":[{"telemetryType":"request","attributes":[{"key":"url.path","value":"^\\/actuator\\/health(?:\\/.*)?$","matchType":"regexp"}],"percentage":0}]}}'
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=b0142390-50c9-495e-85b4-7b2ade8fc1cf;IngestionEndpoint=https://brazilsoutheast-0.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsoutheast.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIAVL-ATDDIGITAL-DES
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.CERT_REQUIRED
false
_ENV.ISSUERS_REALMS_INTRANET
https://login.des.caixa/auth/realms/intranet/protocol/openid-connect/token
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks"
_ENV.PERIODO_REQUEST
60s
_ENV.QTD_REQUESTS_SMS
5
_ENV.SIAVL_BACKEND_ATDDIGITAL
https://siavl-atddigital-backend-des.apps.nprd.caixa
_ENV.SIAVL_CODIGO_CANAL
9746
_ENV.SIAVL_SIECM_SSO_CLIENT_ID
cli-ser-avl
_ENV.SIAVL_SIECM_SSO_CLIENT_SECRET
'${CLISERAVL_SSO_INTRA}'
_ENV.SIAVL_TRANSACAO_ATIVACAO
999990993
_ENV.SPRING_CONFIG_IMPORT
configtree:/usr/src/app/secrets_files/
_ENV.SPRING_DATASOURCE_PASSWORD
'${SAVLSD01_ORACLE}'
_ENV.SPRING_DATASOURCE_URL
"jdbc:oracle:thin:@cnpexdadvm01-scan8.extra.caixa.gov.br:1521/orad04bc"
_ENV.SPRING_DATASOURCE_USERNAME
SAVLSD01
_ENV.SPRING_OIDC_AUTH-SERVER-URL
https://login.des.caixa/auth/realms/intranet
_ENV.SSO_INTER_SIPER_URL
https://logindes.caixa.gov.br/auth/realms/r_inter_siper
_ENV.SSO_INTERNET_URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.TIMEDOUT_REQUEST
0
_ENV.URL_GED_API
https://siecm.des.caixa/siecm-web/ECM/v1
_ENV.URL_GED_API_ECM
https://siecm.des.caixa/siecm-web/ECM
_ENV.URL_INTRANET_SSO
https://login.des.caixa/
_ENV.URL_SIGMS_TELEFONE
"sms/adesao/v4/adesoes/servico-documento?servico=ALERTA_FINANCEIRO&icCpfCnpj=CPF&cpfCnpj="
_ENV.URL_SIPNC_LOG
plataforma-unificada/trilha/v1/registros
_ENV.URL_SISET_ENVIAR_TOKEN
"login-caixa/intranet/codigos/v5/codigos/sms"
_ENV.URL_SISET_VALIDAR_TOKEN
login-caixa/intranet/codigos/codigos/%s/validar
_ENV.URL_XID
https://api.des.caixa:8443
SPRING_DATASOURCE_PASSWORD
********
