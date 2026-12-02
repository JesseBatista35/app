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
SIPCS-AUDITORIA-PRODUZ-DES

Variable group
Properties
Variable group name
SIPCS-AUDITORIA-PRODUZ-DES
Description
Grupo de variáveis de SIPCS-AUDITORIA-PRODUZ-DES


Variables
_ENV.APPLICATIONINSIGHTS_CONNECTION_STRING
"InstrumentationKey=589c8f57-f18b-412c-ba31-79db9a5182d2;IngestionEndpoint=https://brazilsouth-1.in.applicationinsights.azure.com/;LiveEndpoint=https://brazilsouth.livediagnostics.monitor.azure.com/;ApplicationId=e49df5bc-89ba-414d-b99f-fdae3487af63"
_ENV.APPLICATIONINSIGHTS_INSTRUMENTATION_LOGGING_LEVEL
INFO
_ENV.APPLICATIONINSIGHTS_PROXY
http://proxydes.caixa:80
_ENV.APPLICATIONINSIGHTS_ROLE_NAME
SIPCS-AUDITORIA-PRODUZ-DES
_ENV.APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
100
_ENV.APPLICATIONINSIGHTS_SELF_DIAGNOSTICS_LEVEL
INFO
_ENV.CAIXA_SIPCS_LOG_FILTER_CATEGORY_LEVEL
INFO
_ENV.CAIXA_SIPCS_LOG_FILTER_ENTITY_HIDDEN
false
_ENV.JAVA_OPTIONS_APPEND
"-javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.1.jar -Dcom.ibm.mq.cfg.TCP.Connect_Timeout=2"
_ENV.QUARKUS_LOG_LEVEL
DEBUG
_ENV.SIPCS_KEYSTORE_MQ
/deployments/mtls.cli.sipcs.esteira.mq.des.caixa_acinternaicptestes.p12
_ENV.SIPCS_KEYSTORE_MQ_PASSWORD
'${SIPCS_KEYSTORE_ESTEIRA_MQ}'
_ENV.SIPCS_MAX_THREADS_POOL_CONCORRENCIA
20
_ENV.SIPCS_MQ_AUDI_CHANNEL
BRD1.SVRCONN.DES
_ENV.SIPCS_MQ_AUDI_HOST
10.116.105.4
_ENV.SIPCS_MQ_AUDI_POOL_MAX_CONEXAO
1
_ENV.SIPCS_MQ_AUDI_POOL_MAX_SESSAO_CONEXAO
50
_ENV.SIPCS_MQ_AUDI_PORT
1427
_ENV.SIPCS_MQ_AUDI_QMGR
BRD1
_ENV.SIPCS_MQ_AUDI_USER
SPCSDB01
_ENV.SIPCS_MQ_AUDITORIA_NOME_FILA
SIPCS.REQ.AUDITORIA_SERVICOS_API
_ENV.SIPCS_MQ_AUDITORIA_NOME_FILA_DESTINATION
SIPCS.REQ.AUDITORIA_SERVICOS_API
_ENV.SSO_INTERNET_LOGIN_ISSUER
https://logindes.caixa.gov.br/auth/realms/internet
_ENV.SSO_INTERNET_LOGIN_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxz8PNmiUW5J1669pWY0APB4flqqDnghAv/QV5DIHyXE39fj9u1DPXbgfDUhUfK0i/B0CHJukbI44Rgo/vuhCMImTnLjS49XuTH6GI4lU/CtdzE/qACMO/GUky73m0Uszo2Bh1wNV+fvw/mMQVAGKj6/qXjSB9npRZKydoXnwGPIepcrqF6KkMJIFtZ+0w35J9SYwgLNezUbAJgs9dq3yMj4ussSfxMFcUC9UKziJJSg0UQfl0fOQGMsrsnUbS2GgXeDqdskbZq9/wfL0ikU2pWf0hKjX+PXtqZI0SVWurVyydc0efbTE7qIlrwF8lWZ8NZ8zcV2oVk7TjoIktZ4zBwIDAQAB
_ENV.SSO_INTERNET_LOGIN2_ISSUER
https://login2des.caixa.gov.br/auth/realms/internet
_ENV.SSO_INTERNET_LOGIN2_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxz8PNmiUW5J1669pWY0APB4flqqDnghAv/QV5DIHyXE39fj9u1DPXbgfDUhUfK0i/B0CHJukbI44Rgo/vuhCMImTnLjS49XuTH6GI4lU/CtdzE/qACMO/GUky73m0Uszo2Bh1wNV+fvw/mMQVAGKj6/qXjSB9npRZKydoXnwGPIepcrqF6KkMJIFtZ+0w35J9SYwgLNezUbAJgs9dq3yMj4ussSfxMFcUC9UKziJJSg0UQfl0fOQGMsrsnUbS2GgXeDqdskbZq9/wfL0ikU2pWf0hKjX+PXtqZI0SVWurVyydc0efbTE7qIlrwF8lWZ8NZ8zcV2oVk7TjoIktZ4zBwIDAQAB
_ENV.SSO_INTERNET_LOGINX_ISSUER
https://loginxdes.caixa.gov.br/auth/realms/r_inter_siper
_ENV.SSO_INTERNET_LOGINX_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA1MQe98fwVaE+TfZTsaqz1SLMaLVE6xaW9zy1E3cB5FoiwRBOuvtvWHGdXGdVH/KwIzjCD8B026kJwblg8ABGkKWDf3v9vrPUQ5HMyZNHuCsFMBn+bVquWTydRDZtcEIFEwhn5X87eaULcfCgxqWLTWEeXLDK5whuyRznyLXEBnEazbAiNRRLEQsBbJxzw49sXUZO9VBHBGegO4lFrWpfNYmENG/99nfO4/KHNrr5DnmM5cPgylL0AIuqSU3mQUpVw3zL9z6F4Lblq4dmpcKtNlA7jPVOLH7L8gYqqhPulFxzvMjmU+e9sxvIfA4ZNagLRT/ppHqGB/wTzkD65SdjcQIDAQAB
_ENV.SSO_INTRANET_ISSUER
https://login.des.caixa/auth/realms/intranet
_ENV.SSO_INTRANET_PUBLICKEY
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcYY/UbvrEldbQRd4TgLeP9bS8YnaL67MZUsfozWRyocBF3S0L7UEbkPaPoCoBnhoRv8VJHp0grqe3mqEmkMuDlt20Vx6q04ADDyS0c8xaU+Ot+g1Pgwjze944ATUjZogEMko6jvqqUGTt/Nt64yCCIaMaTB119vOBExQim7vPHNe/o7hLxh6VBYINxFA/esxjz8j28/uJWIiK0Gvt07Yx7ycn2DJlQHjnH2GzCSUL87AAYmjyYxW2JZaPLLvRlpcHIWrlr9GNtLiq0++xfJ0jFYxQWs1jxhlfXdqr8NE5vfA/RRRjRFnWzFOhIsOnIHPO9eEwwYzCZSoW2zXkFDYwIDAQAB
_SECRET.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
#{VAULT_LOCATION}#
VAULT_LOCATION
/usr/src/app/secrets_files/SIPCS_DES/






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
SIPCS-AUDITORIA-PRODUZ-BT-VAULT-DES

Variable group
Properties
Variable group name
SIPCS-AUDITORIA-PRODUZ-BT-VAULT-DES
Description
WO0000082518865 -  Criação de library


Variables
BT_SECRETS_LIST
SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ



eles nao precisa do db2 eles estavam testando
