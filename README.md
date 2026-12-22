
<img width="1679" height="877" alt="image" src="https://github.com/user-attachments/assets/d46b7e04-3cd6-48e5-b7fe-f6ebd1898fb7" />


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
SIACC-pixautomatico-api-webhook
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
SIACC

SIACC-pixautomatico-api-webhook
Predefined variables
SonarQube Variables (1)
Variáveis com dados do SonarQube
Scopes: Release
Usuario-Azure-DevOps (12)
Scopes: Release
MONITORACAO_LOGS (4)
REQ000143540550 - Conforme autorizado na req por FLAVIO ALMEIDA GAGLIARDI, removido as variáveis JAVA_OPTS_MONITORING e URL_APM_SERVER, por entrar em conflitos com releases que utilizam o Application Insights
Scopes: Release
EGRESS_IP_OKD (88)
WO0000072264656 - Config Portal Infrafácil NO_PROXY
Scopes: Release
OKD-REGISTRY-CENTRALIZADO (6)
Credenciais para o Registry Centralizado - Produtos 4 (OKD)
Scopes: Release
OKD-4-NPRD (12)
Credenciais para o Cluster OKD4 de NPRD (DES/TQS/HMP)
Scopes: EC DES,EC TQS,EC HMP
SIACC-PIXAUTOMATICO-API-WEBHOOK-DES (15)
Grupo de variáveis de SIACC-PIXAUTOMATICO-API-WEBHOOK-DES
Scopes: EC DES
_ENV.APPLICATIONINSIGHTS_CONFIGURATION_CONTENT
'{"sampling":{"overrides":[{"telemetryType":"request","attributes":[{"key":"url.path","value":"/q/health/.*","matchType":"regexp"}],"percentage":0}]}}'
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIACC-PIXAUTOMATICO-API-WEBHOOK
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.NO_PROXY
".caixa,.caixa.gov.br"
_ENV.RESTCLIENT_MTLS_DELAY
5
_ENV.RESTCLIENT_MTLS_MAX_TENTATIVAS
3
_ENV.SIACC_CALLBACK_CHALLENGE_VALUE
e0f4f767ac88a9303e7317843ac20be980665a36f52397e5b26d4cc2bf54011d
_ENV.SIACC_PROXY_HOST
proxydes.caixa
_ENV.SIACC_PROXY_PORTA
80
_ENV.SIACC_PROXY_SENHA
'${s739019_proxy}'
_ENV.SIACC_PROXY_USUARIO
s739019
_ENV.SIACC_WEBHOOK_KEYSTORE
/deployments/hubservicos.des.caixa.gov.br_wo81920479.pfx
_ENV.SIACC_WEBHOOK_KEYSTORE_PASSWORD
'${webhook_keystore}'
_ENV.SWAGGER_BACEN_URL
"/bacen/swagger"
SIACC-PIXAUTOMATICO-SUPORTE-DES (57)
Grupo de variáveis de SIACC-PIXAUTOMATICO-SUPORTE-DES
Scopes: EC DES
SECRET.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
#{VAULT_LOCATION}#
VAULT_LOCATION
********
_ENV.APIM_CONFIG_APIKEY
'${SIACC_APIKEY}'
_ENV.APPLICATIONINSIGHTS_CONFIGURATION_CONTENT
'{"sampling":{"overrides":[{"telemetryType":"request","attributes":[{"key":"url.path","value":"^(\/q)?\/health\/.*","matchType":"regexp"}],"percentage":0}]}}'
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=35972efa-bef2-4613-8a3d-a577f9465fb3;IngestionEndpoint=https://brazilsoutheast-0.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsoutheast.livediagnostics.monitor.azure.com/"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
DEBUG
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIACC-API
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
OFF
_ENV.APP_ENV
DES
_ENV.APP_SWAGGER
true
_ENV.APP_SWAGGER_ADMIN
true
_ENV.CLIENT_TIMEOUT
5000
_ENV.JAVA_OPTIONS_APPEND
"-javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.7.3.jar -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks"
_ENV.NO_PROXY
".caixa,.caixa.gov.br"
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_CLIENT_ID
cli-ser-acc-pxa
_ENV.QUARKUS_OIDC_CLIENT_CREDENTIALS_SECRET
'${CLISERACCPXA_SSO}'
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_SERVICO__PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_SERVICO__TOKEN_REQUIRED_CLAIMS_AZP
cli-ser-acc-pxa
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_WEB__PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_WEB__TOKEN_REQUIRED_CLAIMS_AZP
cli-web-acc
_ENV.QUARKUS_REST_CLIENT_AUDITORIA_URL
https://siacc-pixautomatico-auditoria-des.apps.nprd.caixa
_ENV.QUARKUS_REST_CLIENT_SIACC_CENTRALIZADOR_URL
https://siacc-servicos-api-centralizador-des.apps.nprd.caixa
_ENV.SIACC_API_AUDITORIA_URL
https://siacc-pixautomatico-auditoria-des.apps.nprd.caixa
_ENV.SIACC_API_BATIMENTO_URL
https://siacc-pixautomatico-api-batimento-des.apps.nprd.caixa
_ENV.SIACC_API_CAIXA_URL
https://api.des.caixa:8443
_ENV.SIACC_API_CENTRALIZADOR_URL
https://siacc-servicos-api-centralizador-des.apps.nprd.caixa
_ENV.SIACC_API_CONTROLE_REQUISICOES_URL
https://siacc-pixautomatico-api-controle-requisicoes-des.apps.nprd.caixa
_ENV.SIACC_API_CONVENIO_URL
https://siacc-pixautomatico-api-convenio-des.apps.nprd.caixa
_ENV.SIACC_API_GERENCIADOR_ARQUIVOS_URL
https://siacc-servicos-api-gerenciador-arquivos-des.apps.nprd.caixa
_ENV.SIACC_API_PAGAMENTO_URL
https://siacc-pixautomatico-api-pagamento-des.apps.nprd.caixa
_ENV.SIACC_API_PARAMETROS_URL
https://siacc-pixautomatico-api-parametro-des.apps.nprd.caixa
_ENV.SIACC_API_SIMULADOR_URL
https://siacc-pixautomatico-api-simulador-des.apps.nprd.caixa
_ENV.SIACC_API_WEBHOOK_URL
https://siacc-pixautomatico-api-webhook-des.apps.nprd.caixa
_ENV.SIACC_BATCH_AUDITORIA_URL
https://siacc-pixautomatico-batch-auditoria-des.apps.nprd.caixa
_ENV.SIACC_BATCH_MANUTENCAO_URL
https://siacc-pixautomatico-batch-manutencao-des.apps.nprd.caixa
_ENV.SIACC_BATCH_REMESSA_URL
https://siacc-pixautomatico-batch-remessa-des.apps.nprd.caixa
_ENV.SIACC_BATCH_REPASSE_URL
https://siacc-pixautomatico-batch-repasse-des.apps.nprd.caixa
_ENV.SIACC_CACHE_EXPIRE_AFTER_ACCESS
2m
_ENV.SIACC_CACHE_EXPIRE_AFTER_WRITE
15m
_ENV.SIACC_CACHE_INITIAL_SIZE
50
_ENV.SIACC_CACHE_MAXIMUM_SIZE
500
_ENV.SIACC_FRONTEND_CENTRALIZADOR_URL
https://siacc-servicos-frontend-centralizador-des.apps.nprd.caixa
_ENV.SIACC_FRONTEND_PIXAUTOMATICO_URL
https://siacc-pixautomatico-frontend-des.apps.nprd.caixa
_ENV.SIACC_FRONTEND_SERVICOS_URL
https://siacc-servicos-frontend-des.apps.nprd.caixa
_ENV.SIACC_GENERAL_LOG_LEVEL
DEBUG
_ENV.SIACC_LISTA_CODIGOS_VINCULOS_SOCIOS
6,8,23,32,36,48,49,87
_ENV.SIACC_LOGIN_CLIENT_URL
https://login.des.caixa/auth/realms/intranet
_ENV.SIACC_LOG_LEVEL
DEBUG
_ENV.SIACC_SISPI_WEBHOOK
https://sispi-qrcode-api-webhook-des.apps.pixnprd4.caixa
_ENV.SIACC_SSO_INTERNET_PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxz8PNmiUW5J1669pWY0APB4flqqDnghAv/QV5DIHyXE39fj9u1DPXbgfDUhUfK0i/B0CHJukbI44Rgo/vuhCMImTnLjS49XuTH6GI4lU/CtdzE/qACMO/GUky73m0Uszo2Bh1wNV+fvw/mMQVAGKj6/qXjSB9npRZKydoXnwGPIepcrqF6KkMJIFtZ+0w35J9SYwgLNezUbAJgs9dq3yMj4ussSfxMFcUC9UKziJJSg0UQfl0fOQGMsrsnUbS2GgXeDqdskbZq9/wfL0ikU2pWf0hKjX+PXtqZI0SVWurVyydc0efbTE7qIlrwF8lWZ8NZ8zcV2oVk7TjoIktZ4zBwIDAQAB
_ENV.SIACC_SSO_INTERNET_URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.SIACC_SSO_INTRANET_PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.SIACC_SSO_INTRANET_URL
https://login.des.caixa/auth/realms/intranet
_ENV.SICLI_CLIENT_TIMEOUT
10000
SIACC-PIXAUTOMATICO-DB-SUPORTE-DES (3)
Grupo de variáveis de SIACC-PIXAUTOMATICO-DB-SUPORTE-DES
Scopes: EC DES
_ENV.QUARKUS_DATASOURCE_JDBC_URL
"jdbc:oracle:thin:@(DESCRIPTION=(LOAD_BALANCE=off)(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan8.extra.caixa.gov.br)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=orad05bc)(SERVER=DEDICATED)))"
_ENV.QUARKUS_DATASOURCE_PASSWORD
'${saccds01_oracle}'
_ENV.QUARKUS_DATASOURCE_USERNAME
SACCDS01
SIACC-PIXAUTOMATICO-BT-VAULT-DES (1)
Scopes: EC DES
SIACC-BT-VAULT-SECRET-DES (2)
Scopes: EC DES
BT_CLIENT_ID
5fe7a99b-4ebe-4942-841f-5a9f8824224d
BT_CLIENT_SECRET
********
SIACC-PIXAUTOMATICO-API-WEBHOOK-TQS (8)
Grupo de variáveis de SIACC-PIXAUTOMATICO-API-WEBHOOK-TQS
Scopes: EC TQS
_ENV.QUARKUS_DATASOURCE_JDBC_URL
"jdbc:oracle:thin:@(DESCRIPTION=(LOAD_BALANCE=off)(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan11.extra.caixa.gov.br)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=orat07bc)(SERVER=DEDICATED)))"
_ENV.SIACC_PROXY_HOST
proxydes.caixa
_ENV.SIACC_PROXY_PORTA
80
_ENV.SIACC_PROXY_SENHA
'${s739019_proxy}'
_ENV.SIACC_PROXY_USUARIO
s739019
_ENV.SIACC_WEBHOOK_KEYSTORE
/deployments/hubservicos.tqs.caixa.gov.br_wo81920479.pfx
_ENV.SIACC_WEBHOOK_KEYSTORE_PASSWORD
'${webhook_keystore}'
_ENV.SWAGGER_BACEN_URL
"/bacen/swagger"
SIACC-PIXAUTOMATICO-SUPORTE-TQS (45)
Grupo de variáveis de SIACC-PIXAUTOMATICO-SUPORTE-TQS
Scopes: EC TQS
_ENV.APIM_CONFIG_APIKEY
'${siacc_apikey}'
_ENV.APP_ENV
TQS
_ENV.APP_SWAGGER
true
_ENV.APP_SWAGGER_ADMIN
true
_ENV.CLIENT_TIMEOUT
5000
_ENV.JAVA_OPTIONS_APPEND
"-javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.7.3.jar -Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks"
_ENV.QUARKUS_OIDC_CLIENT_AUTH_SERVER_URL
https://login.des.caixa/auth/realms/intranet
_ENV.QUARKUS_OIDC_CLIENT_CLIENT_ID
cli-ser-acc-pxa
_ENV.QUARKUS_OIDC_CLIENT_CREDENTIALS_SECRET
'${cliseraccpxa_sso}'
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_SERVICO__PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_SERVICO__TOKEN_REQUIRED_CLAIMS_AZP
cli-ser-acc-pxa
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_WEB__PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.QUARKUS_OIDC__SERVICO_INTRANET_WEB__TOKEN_REQUIRED_CLAIMS_AZP
cli-web-acc
_ENV.QUARKUS_REST_CLIENT_AUDITORIA_URL
https://siacc-pixautomatico-auditoria-tqs.apps.nprd.caixa
_ENV.SIACC_API_AUDITORIA_URL
https://siacc-pixautomatico-auditoria-tqs.apps.nprd.caixa
_ENV.SIACC_API_BATIMENTO_URL
https://siacc-pixautomatico-api-batimento-tqs.apps.nprd.caixa
_ENV.SIACC_API_CAIXA_URL
https://api.des.caixa:8443
_ENV.SIACC_API_CENTRALIZADOR_URL
https://siacc-servicos-api-centralizador-tqs.apps.nprd.caixa
_ENV.SIACC_API_CONTROLE_REQUISICOES_URL
https://siacc-pixautomatico-api-controle-requisicoes-tqs.apps.nprd.caixa
_ENV.SIACC_API_CONVENIO_URL
https://siacc-pixautomatico-api-convenio-tqs.apps.nprd.caixa
_ENV.SIACC_API_GERENCIADOR_ARQUIVOS_URL
https://siacc-servicos-api-gerenciador-arquivos-tqs.apps.nprd.caixa
_ENV.SIACC_API_PAGAMENTO_URL
https://siacc-pixautomatico-api-pagamento-tqs.apps.nprd.caixa
_ENV.SIACC_API_PARAMETROS_URL
https://siacc-pixautomatico-api-parametro-tqs.apps.nprd.caixa
_ENV.SIACC_API_SIMULADOR_URL
https://siacc-pixautomatico-api-simulador-tqs.apps.nprd.caixa
_ENV.SIACC_API_WEBHOOK_URL
https://siacc-pixautomatico-api-webhook-tqs.apps.nprd.caixa
_ENV.SIACC_BATCH_AUDITORIA_URL
https://siacc-pixautomatico-batch-auditoria-tqs.apps.nprd.caixa
_ENV.SIACC_BATCH_MANUTENCAO_URL
https://siacc-pixautomatico-batch-manutencao-tqs.apps.nprd.caixa
_ENV.SIACC_BATCH_REPASSE_URL
https://siacc-pixautomatico-batch-repasse-tqs.apps.nprd.caixa
_ENV.SIACC_CACHE_EXPIRE_AFTER_ACCESS
2m
_ENV.SIACC_CACHE_EXPIRE_AFTER_WRITE
15m
_ENV.SIACC_CACHE_INITIAL_SIZE
50
_ENV.SIACC_CACHE_MAXIMUM_SIZE
500
_ENV.SIACC_FRONTEND_CENTRALIZADOR_URL
https://siacc-servicos-frontend-centralizador-tqs.apps.nprd.caixa
_ENV.SIACC_FRONTEND_PIXAUTOMATICO_URL
https://siacc-pixautomatico-frontend-tqs.apps.nprd.caixa
_ENV.SIACC_FRONTEND_SERVICOS_URL
https://siacc-servicos-frontend-tqs.apps.nprd.caixa
_ENV.SIACC_GENERAL_LOG_LEVEL
DEBUG
_ENV.SIACC_LISTA_CODIGOS_VINCULOS_SOCIOS
6,8,23,32,36,48,49,87
_ENV.SIACC_LOGIN_CLIENT_URL
https://login.des.caixa/auth/realms/intranet
_ENV.SIACC_LOG_LEVEL
DEBUG
_ENV.SIACC_SSO_INTERNET_PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxz8PNmiUW5J1669pWY0APB4flqqDnghAv/QV5DIHyXE39fj9u1DPXbgfDUhUfK0i/B0CHJukbI44Rgo/vuhCMImTnLjS49XuTH6GI4lU/CtdzE/qACMO/GUky73m0Uszo2Bh1wNV+fvw/mMQVAGKj6/qXjSB9npRZKydoXnwGPIepcrqF6KkMJIFtZ+0w35J9SYwgLNezUbAJgs9dq3yMj4ussSfxMFcUC9UKziJJSg0UQfl0fOQGMsrsnUbS2GgXeDqdskbZq9/wfL0ikU2pWf0hKjX+PXtqZI0SVWurVyydc0efbTE7qIlrwF8lWZ8NZ8zcV2oVk7TjoIktZ4zBwIDAQAB
_ENV.SIACC_SSO_INTERNET_URL
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.SIACC_SSO_INTRANET_PUBLIC_KEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_ENV.SIACC_SSO_INTRANET_URL
https://login.des.caixa/auth/realms/intranet
_ENV.SICLI_CLIENT_TIMEOUT
10000
_ENV.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
/usr/src/app/secrets_files/siacc_tqs/
SIACC-PIXAUTOMATICO-DB-SUPORTE-TQS (3)
Grupo de variáveis de SIACC-PIXAUTOMATICO-DB-SUPORTE-TQS
Scopes: EC TQS
_ENV.QUARKUS_DATASOURCE_JDBC_URL
"jdbc:oracle:thin:@(DESCRIPTION=(LOAD_BALANCE=off)(ADDRESS=(PROTOCOL=TCP)(HOST=cnpexdadvm01-scan11.extra.caixa.gov.br)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=orat07bc)(SERVER=DEDICATED)))"
_ENV.QUARKUS_DATASOURCE_PASSWORD
'${saccts01_oracle}'
_ENV.QUARKUS_DATASOURCE_USERNAME
SACCTS01
SIACC-PIXAUTOMATICO-BT-VAULT-TQS (1)
Scopes: EC TQS
BT_SECRETS_LIST
SIACC_TQS/CLISERACC_SSO,SIACC_TQS/CLISERACCPXA_SSO,SIACC_TQS/SACCDB02_MQ_BAIXA,SIACC_TQS/SACCTS01_ORACLE,SIACC_TQS/SACCSD06_MQ_ALTA,SIACC_TQS/SIACC_APIKEY,SIACC_TQS/S739019_PROXY,SIACC_TQS/WEBHOOK_KEYSTORE,SIACC_TQS/SACCDB04_HSM
SIACC-BT-VAULT-SECRET-TQS (2)
Scopes: EC TQS
BT_CLIENT_ID
dec2394b-0702-4d6f-983b-3d09a18ede73
BT_CLIENT_SECRET
********
SIACC-PIXAUTOMATICO-API-WEBHOOK-HMP (1)
Grupo de variáveis de SIACC-PIXAUTOMATICO-API-WEBHOOK-HMP
Scopes: EC HMP
INIT
Criado via api
SIACC-PIXAUTOMATICO-SUPORTE-HMP (1)
Grupo de variáveis de SIACC-PIXAUTOMATICO-SUPORTE-HMP
Scopes: EC HMP
INIT
Criado via api
SIACC-PIXAUTOMATICO-DB-SUPORTE-HMP (1)
Grupo de variáveis de SIACC-PIXAUTOMATICO-DB-SUPORTE-HMP
Scopes: EC HMP
INIT
Criado via api
OKD-4-APL (12)

Scopes: EC PRD
CI_NAME
7366CLU-OKD-APL
CLIENT_ID
cli-web-ceh-sdceh
KIND_DEPLOY
deploymentconfig
OKD_4_API_APL
https://api.apl4.caixa:6443
OKD_4_TOKEN_APL
********
OKD_4_URL_SUFFIX_APL
apps.apl4.caixa
OKD_4_USER_SERVICE_APL
svc-ads-apl4
OKD_URL_SUFFIX_APL
apps.apl4.caixa
OKD_USER_SERVICE
svc-ads-apl4
TIMEOUT_DEPLOY
900
TOKEN_CRQ
********
URL_CRQ
https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao
SIACC-PIXAUTOMATICO-API-WEBHOOK-PRD (11)
Grupo de variáveis de SIACC-PIXAUTOMATICO-API-WEBHOOK-PRD
Scopes: EC PRD
SIACC-PIXAUTOMATICO-SUPORTE-PRD (56)
Grupo de variáveis de SIACC-PIXAUTOMATICO-SUPORTE-PRD
Scopes: EC PRD
SIACC-PIXAUTOMATICO-DB-SUPORTE-PRD (3)
Grupo de variáveis de SIACC-PIXAUTOMATICO-DB-SUPORTE-PRD
Scopes: EC PRD
SIACC-BT-VAULT-SECRET-PRD (2)
Grupo de variáveis SIACC-BT-VAULT-SECRET-PRD
Scopes: EC PRD
SIACC-PIXAUTOMATICO-BT-VAULT-PRD (1)
Grupo de Variáveis do SIACC-PIXAUTOMATICO-BT-VAULT-PRD
Scopes: EC PRD
|Manage variable groups
Row 2

Row 2

Row 2

Row 3

Task added

Task removed

Showing filters 1 through 2

10 pipelines found

Select a release pipeline to view its releases

3 pipelines found

691 pipelines found

Select a release pipeline to view its releases

Select a release pipeline to view its releases

3 pipelines found

Row 3

3 pipelines found

Expanded

Collapsed

Row 2

Showing filters 1 through 2

