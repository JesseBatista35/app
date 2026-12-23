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
SIGEL-arquivos-bacen-des

Variable group
Properties
Variable group name
SIGEL-arquivos-bacen-des
Description



Variables
_ENV.AMBIENTE
des
_ENV.HTTPS_PROXY
http://proxydes.caixa:80
_ENV.JAVA_OPTIONS_APPEND
"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -XX:UseAVX=2 -XX:-UseBASE64Intrinsics"
_ENV.NO_PROXY
".caixa,.caixa.gov.br,10.0.0.0/8"
_ENV.PROXY_URI
http://proxydes.caixa:80
_ENV.QUARKUS_DATASOURCE_DB_KIND
db2
_ENV.QUARKUS_DATASOURCE_JDBC_ACQUISITION_TIMEOUT
5
_ENV.QUARKUS_DATASOURCE_JDBC_BACKGROUND_VALIDATION_INTERVAL
1M
_ENV.QUARKUS_DATASOURCE_JDBC_DRIVER
com.ibm.db2.jcc.DB2Driver
_ENV.QUARKUS_DATASOURCE_JDBC_INITIAL_SIZE
15
_ENV.QUARKUS_DATASOURCE_JDBC_MAX_SIZE
60
_ENV.QUARKUS_DATASOURCE_JDBC_MIN_SIZE
5
_ENV.QUARKUS_DATASOURCE_JDBC_NEW_CONNECTION_SQL
"SELECT 1 FROM SYSIBM.SYSDUMMY1 WITH UR"
_ENV.QUARKUS_DATASOURCE_JDBC_URL
"jdbc:db2://10.192.224.76:5021/CSD1"
_ENV.QUARKUS_DATASOURCE_METRICS_ENABLED
true
_ENV.QUARKUS_DATASOURCE_PASSWORD
'${SGELBD01_DB2}'
_ENV.QUARKUS_DATASOURCE_USERNAME
SGELBD01
_ENV.QUARKUS_HIBERNATE_ORM_DATABASE_GENERATION
NONE
_ENV.QUARKUS_HIBERNATE_ORM_DIALECT
org.hibernate.dialect.DB2Dialect
_ENV.QUARKUS_HTTP_CORS
true
_ENV.QUARKUS_HTTP_PORT
8080
_ENV.QUARKUS_HTTP_TEST_PORT
8083
_ENV.QUARKUS_LOG_LEVEL
DEBUG
_ENV.QUARKUS_OIDC_APPLICATION_TYPE
service
_ENV.QUARKUS_OIDC_CLIENT_ID
cli-ser-gel_novo
_ENV.QUARKUS_OIDC_ROLES_ROLE_CLAIM_PATH
"realm_access/roles"
_ENV.QUARKUS_REST_CLIENT_CSWCRIPTO_CONNECT_TIMEOUT
10000
_ENV.QUARKUS_REST_CLIENT_CSWCRIPTO_CONNECTION_POOL_SIZE
40
_ENV.QUARKUS_REST_CLIENT_SERVICO_BACEN_URL
https://sta-h.bcb.gov.br
_ENV.QUARKUS_SWAGGER_UI_ALWAYS_INCLUDE
true
_ENV.SENHA_BACEN
'${SIGEL_BACEN_SECRET}'
_ENV.USUARIO_BACEN
211047910.S-CESOA
_SECRET.QUARKUS_OIDC_CREDENTIALS_SECRET
#{OIDC_CREDENTIALS_SECRET}#
_SECRET.SMALLRYE.CONFIG.SOURCE.FILE.LOCATIONS
#{VAULT_LOCATION}#
OIDC_CREDENTIALS_SECRET
********
proxy.uri
http://proxydes.caixa:80
VAULT_LOCATION
********




adicnei aqui na env java estamos rodando 

ficou assim

"-Djavax.net.ssl.trustStore=/deployments/caixa-truststore-acteste-nprd.jks -XX:UseAVX=2 -XX:-UseBASE64Intrinsics"
