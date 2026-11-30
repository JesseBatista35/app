<img width="1565" height="757" alt="image" src="https://github.com/user-attachments/assets/3f47174a-6689-4096-9d8f-ac2f3628938d" />


<?xml version='1.0' encoding='UTF-8'?>

<server xmlns="urn:jboss:domain:1.7">
    <extensions>
        <extension module="org.jboss.as.clustering.infinispan"/>
        <extension module="org.jboss.as.clustering.jgroups"/>
        <extension module="org.jboss.as.cmp"/>
        <extension module="org.jboss.as.connector"/>
        <extension module="org.jboss.as.deployment-scanner"/>
        <extension module="org.jboss.as.ee"/>
        <extension module="org.jboss.as.ejb3"/>
        <extension module="org.jboss.as.jacorb"/>
        <extension module="org.jboss.as.jaxr"/>
        <extension module="org.jboss.as.jaxrs"/>
        <extension module="org.jboss.as.jdr"/>
        <extension module="org.jboss.as.jmx"/>
        <extension module="org.jboss.as.jpa"/>
        <extension module="org.jboss.as.jsf"/>
        <extension module="org.jboss.as.jsr77"/>
        <extension module="org.jboss.as.logging"/>
        <extension module="org.jboss.as.mail"/>
        <extension module="org.jboss.as.messaging"/>
        <extension module="org.jboss.as.modcluster"/>
        <extension module="org.jboss.as.naming"/>
        <extension module="org.jboss.as.pojo"/>
        <extension module="org.jboss.as.remoting"/>
        <extension module="org.jboss.as.sar"/>
        <extension module="org.jboss.as.security"/>
        <extension module="org.jboss.as.threads"/>
        <extension module="org.jboss.as.transactions"/>
        <extension module="org.jboss.as.web"/>
        <extension module="org.jboss.as.webservices"/>
        <extension module="org.jboss.as.weld"/>
	    <extension module="org.keycloak.keycloak-adapter-subsystem"/>
    </extensions>
    <system-properties>
        <property name="jackson.deserialization.whitelist.packages" value="br.gov.caixa"/>
        <property name="org.jboss.security.ignoreHttpsHost" value="true"/>
        <property name="javax.net.ssl.keyStore" value="__JVM_KEYTSTORE_PATH__"/>
        <property name="javax.net.ssl.keyStorePassword" value="__JVM_KEYTSTORE_PASSWORD__"/>
        <property name="API_MANAGER_API_KEY" value="__SIFEC_API_MANAGER_API_KEY__"/>
        <property name="API_MANAGER_URL_BASE" value="__SIFEC_API_MANAGER_URL_BASE__"/>
        <property name="BARRAMENTO_URL_BASE" value="__SIFEC_BARRAMENTO_URL_BASE__"/>
        <property name="bndes.url.base" value="__SIFEC_BNDES_URL_BASE__"/>
        <property name="BNDES_CERTIFICADO_CAIXA_PATH" value="__SIFEC_BNDES_CERTIFICADO_CAIXA_PATH__"/>
        <property name="BNDES_CERTIFICADO_CAIXA_SENHA" value="__SIFEC_BNDES_CERTIFICADO_CAIXA_SENHA__"/>
        <property name="BNDES_ONLINE_CLIENT_ID" value="__SIFEC_BNDES_ONLINE_CLIENT_ID__"/>
        <property name="BNDES_ONLINE_CLIENT_SCOPE" value="__SIFEC_BNDES_ONLINE_CLIENT_SCOPE__"/>
        <property name="BNDES_ONLINE_CLIENT_SECRET" value="__SIFEC_BNDES_ONLINE_CLIENT_SECRET__"/>
        <property name="BNDES_ONLINE_URL_BASE" value="__SIFEC_BNDES_ONLINE_URL_BASE__"/>
        <property name="BNDES_ONLINE_URL_ENDPOINT" value="__SIFEC_BNDES_ONLINE_URL_ENDPOINT__"/>
        <property name="CIP_SRCC_CERTIFICADO_ASSINATURA_PAYLOAD_PATH" value="__SIFEC_CIP_SRCC_CERTIFICADO_ASSINATURA_PAYLOAD_PATH__"/>
        <property name="CIP_SRCC_CERTIFICADO_ASSINATURA_PAYLOAD_SENHA" value="__SIFEC_CIP_SRCC_CERTIFICADO_ASSINATURA_PAYLOAD_SENHA__"/>
        <property name="CIP_SRCC_CERTIFICADO_CAIXA_PATH" value="__SIFEC_CIP_SRCC_CERTIFICADO_CAIXA_PATH__"/>
        <property name="CIP_SRCC_CERTIFICADO_CAIXA_SENHA" value="__SIFEC_CIP_SRCC_CERTIFICADO_CAIXA_SENHA__"/>
        <property name="CIP_SRCC_CERTIFICADO_CONEXAO_CLIENTE_PATH" value="__SIFEC_CIP_SRCC_CERTIFICADO_CONEXAO_CLIENTE_PATH__"/>
        <property name="CIP_SRCC_CERTIFICADO_CONEXAO_CLIENTE_SENHA" value="__SIFEC_CIP_SRCC_CERTIFICADO_CONEXAO_CLIENTE_SENHA__"/>
        <property name="CIP_SRCC_URL_BASE" value="__SIFEC_CIP_SRCC_URL_BASE__"/>
        <property name="DASHBOARD_SINCE" value="__SIFEC_DASHBOARD_SINCE__"/>
        <property name="DASHBOARD_SIREP" value="__SIFEC_DASHBOARD_SIREP__"/>
        <property name="DATAPREV_AUXILIO_BRASIL_MOCK" value="__SIFEC_DATAPREV_AUXILIO_BRASIL_MOCK__"/>
        <property name="DATAPREV_CERTIFICADO_CAIXA_PATH" value="__SIFEC_DATAPREV_CERTIFICADO_CAIXA_PATH__"/>
        <property name="DATAPREV_CERTIFICADO_CAIXA_SENHA" value="__SIFEC_DATAPREV_CERTIFICADO_CAIXA_SENHA__"/>
        <property name="DATAPREV_ECONSIGNADO_CONSUMER_KEY" value="__SIFEC_DATAPREV_ECONSIGNADO_CONSUMER_KEY__"/>
        <property name="DATAPREV_ECONSIGNADO_CONSUMER_SECRET" value="__SIFEC_DATAPREV_ECONSIGNADO_CONSUMER_SECRET__"/>
        <property name="DATAPREV_ECONSIGNADO_KS_64" value="__SIFEC_DATAPREV_ECONSIGNADO_KS_64__"/>
        <property name="DATAPREV_ECONSIGNADO_PASSWORD" value="__SIFEC_DATAPREV_ECONSIGNADO_PASSWORD__"/>
        <property name="DATAPREV_ECONSIGNADO_TEMPO_REVOGACAO_TOKEN" value="__SIFEC_DATAPREV_ECONSIGNADO_TEMPO_REVOGACAO_TOKEN__"/>
        <property name="DATAPREV_ECONSIGNADO_TIMEOUT_CHAMADA_REST" value="__SIFEC_DATAPREV_ECONSIGNADO_TIMEOUT_CHAMADA_REST__"/>
        <property name="DATAPREV_ECONSIGNADO_TOKEN" value="__SIFEC_DATAPREV_ECONSIGNADO_TOKEN__"/>
        <property name="DATAPREV_ECONSIGNADO_URL_BASE" value="__SIFEC_DATAPREV_ECONSIGNADO_URL_BASE__"/>
        <property name="DATAPREV_ECONSIGNADO_USER" value="__SIFEC_DATAPREV_ECONSIGNADO_USER__"/>
        <property name="DATAPREV_ECONSIGNADO_VERSAO_API" value="__SIFEC_DATAPREV_ECONSIGNADO_VERSAO_API__"/>
        <property name="DB1_HOST" value="__SIFEC_DB1_HOST__"/>
        <property name="DB1_PASSWORD" value="__SIFEC_DB1_PASSWORD__"/>
        <property name="DB1_PROTOCOLO" value="__SIFEC_DB1_PROTOCOLO__"/>
        <property name="DB1_URL_BASE" value="__SIFEC_DB1_URL_BASE__"/>
        <property name="DB1_USUARIO" value="__SIFEC_DB1_USUARIO__"/>
        <property name="FASITEC_HOST" value="__SIFEC_FASITEC_HOST__"/>
        <property name="FASITEC_PASSWORD" value="__SIFEC_FASITEC_PASSWORD__"/>
        <property name="FASITEC_PROTOCOLO" value="__SIFEC_FASITEC_PROTOCOLO__"/>
        <property name="FASITEC_USUARIO" value="__SIFEC_FASITEC_USUARIO__"/>
        <property name="FGI_BNDES_CLIENT_ID" value="__SIFEC_FGI_BNDES_CLIENT_ID__"/>
        <property name="FGI_BNDES_CLIENT_SCOPE" value="__SIFEC_FGI_BNDES_CLIENT_SCOPE__"/>
        <property name="FGI_BNDES_CLIENT_SECRET" value="__SIFEC_FGI_BNDES_CLIENT_SECRET__"/>
        <property name="FGI_BNDES_URL_BASE" value="__SIFEC_FGI_BNDES_URL_BASE__"/>
        <property name="FGO_PRONAMPE_API_KEY" value="__SIFEC_FGO_PRONAMPE_API_KEY__"/>
        <property name="FGO_PRONAMPE_API_KEY_NAME" value="__SIFEC_FGO_PRONAMPE_API_KEY_NAME__"/>
        <property name="FGO_PRONAMPE_CLIENT_ID" value="__SIFEC_FGO_PRONAMPE_CLIENT_ID__"/>
        <property name="FGO_PRONAMPE_CLIENT_SECRET" value="__SIFEC_FGO_PRONAMPE_CLIENT_SECRET__"/>
        <property name="FGO_PRONAMPE_URL_BASE_API" value="__SIFEC_FGO_PRONAMPE_URL_BASE_API__"/>
        <property name="FGO_PRONAMPE_URL_BASE_OAUTH" value="__SIFEC_FGO_PRONAMPE_URL_BASE_OAUTH__"/>
        <property name="INITIAL_CONTEXT_FACTORY" value="__SIFEC_INITIAL_CONTEXT_FACTORY__"/>
        <property name="lcr.mq.channel" value="__SIFEC_LCR_MQ_CHANNEL__"/>
        <property name="lcr.mq.hostName" value="__SIFEC_LCR_MQ_HOSTNAME__"/>
        <property name="lcr.mq.port" value="__SIFEC_LCR_MQ_PORT__"/>
        <property name="lcr.mq.queueManager" value="__SIFEC_LCR_MQ_QUEUEMANAGER__"/>
        <property name="lcr.mq.username" value="__SIFEC_LCR_MQ_USERNAME__"/>
        <property name="LOGIN_URL_BASE" value="__SIFEC_LOGIN_URL_BASE__"/>
        <property name="PATH_BASE_API_SIICO" value="__SIFEC_PATH_BASE_API_SIICO__"/>
        <property name="PWD_SAP_RURAL" value="__SIFEC_PWD_SAP_RURAL__"/>
        <property name="SERPRO_API_URL_BASE" value="__SIFEC_SERPRO_API_URL_BASE__"/>
        <property name="SERPRO_CND_API_URI" value="__SIFEC_SERPRO_CND_API_URI__"/>
        <property name="SERPRO_CND_API_URL_TRIAL" value="__SIFEC_SERPRO_CND_API_URL_TRIAL__"/>
        <property name="SERPRO_CND_TOKEN_TRIAL" value="__SIFEC_SERPRO_CND_TOKEN_TRIAL__"/>
        <property name="SERPRO_CND_USO_TRIAL" value="__SIFEC_SERPRO_CND_USO_TRIAL__"/>
        <property name="SIACG_URL" value="__SIFEC_SIACG_URL__"/>
        <property name="SIAPX_PASSWORD" value="__SIFEC_SIAPX_PASSWORD__"/>
        <property name="SIAPX_USUARIO" value="__SIFEC_SIAPX_USUARIO__"/>
        <property name="SIAPX_WS_DB1_HOST" value="__SIFEC_SIAPX_WS_DB1_HOST__"/>
        <property name="SIAPX_WS_DB1_PASSWORD" value="__SIFEC_SIAPX_WS_DB1_PASSWORD__"/>
        <property name="SIAPX_WS_DB1_PORTA" value="__SIFEC_SIAPX_WS_DB1_PORTA__"/>
        <property name="SIAPX_WS_DB1_PROTOCOLO" value="__SIFEC_SIAPX_WS_DB1_PROTOCOLO__"/>
        <property name="SIAPX_WS_DB1_URL_BASE" value="__SIFEC_SIAPX_WS_DB1_URL_BASE__"/>
        <property name="SIAPX_WS_DB1_USUARIO" value="__SIFEC_SIAPX_WS_DB1_USUARIO__"/>
        <property name="SIAPX_WS_MPOG_COD_CONSIGNATARIA" value="__SIFEC_SIAPX_WS_MPOG_COD_CONSIGNATARIA__"/>
        <property name="SIAPX_WS_MPOG_COD_CONVENIO" value="__SIFEC_SIAPX_WS_MPOG_COD_CONVENIO__"/>
        <property name="SIAPX_WS_MPOG_HOST" value="__SIFEC_SIAPX_WS_MPOG_HOST__"/>
        <property name="SIAPX_WS_MPOG_KEY_STORE_PASS" value="__SIFEC_SIAPX_WS_MPOG_KEY_STORE_PASS__"/>
        <property name="SIAPX_WS_MPOG_PASSWORD" value="__SIFEC_SIAPX_WS_MPOG_PASSWORD__"/>
        <property name="SIAPX_WS_MPOG_PORTA" value="__SIFEC_SIAPX_WS_MPOG_PORTA__"/>
        <property name="SIAPX_WS_MPOG_PROTOCOLO" value="__SIFEC_SIAPX_WS_MPOG_PROTOCOLO__"/>
        <property name="SIAPX_WS_MPOG_TRUST_STORE" value="__SIFEC_SIAPX_WS_MPOG_TRUST_STORE__"/>
        <property name="SIAPX_WS_MPOG_TRUST_STORE_PASS" value="__SIFEC_SIAPX_WS_MPOG_TRUST_STORE_PASS__"/>
        <property name="SIAPX_WS_MPOG_URL_BASE" value="__SIFEC_SIAPX_WS_MPOG_URL_BASE__"/>
        <property name="SIAPX_WS_MPOG_USUARIO" value="__SIFEC_SIAPX_WS_MPOG_USUARIO__"/>
        <property name="SIAPX_WS_ZETRA_CLIENTE" value="__SIFEC_SIAPX_WS_ZETRA_CLIENTE__"/>
        <property name="SIAPX_WS_ZETRA_HOST" value="__SIFEC_SIAPX_WS_ZETRA_HOST__"/>
        <property name="SIAPX_WS_ZETRA_PASSWORD" value="__SIFEC_SIAPX_WS_ZETRA_PASSWORD__"/>
        <property name="SIAPX_WS_ZETRA_PROTOCOLO" value="__SIFEC_SIAPX_WS_ZETRA_PROTOCOLO__"/>
        <property name="SIAPX_WS_ZETRA_URL_BASE" value="__SIFEC_SIAPX_WS_ZETRA_URL_BASE__"/>
        <property name="SIAPX_WS_ZETRA_USUARIO" value="__SIFEC_SIAPX_WS_ZETRA_USUARIO__"/>
        <property name="SIARC_PASSWORD" value="__SIFEC_SIARC_PASSWORD__"/>
        <property name="SIARC_USUARIO" value="__SIFEC_SIARC_USUARIO__"/>
        <property name="SICCR_BASE_EXTERNO" value="__SIFEC_SICCR_BASE_EXTERNO__"/>
        <property name="SICCR_BASE_INTERNO" value="__SIFEC_SICCR_BASE_INTERNO__"/>
        <property name="SICCR_DATA_LIMITE_RECIPROCIDADE" value="__SIFEC_SICCR_DATA_LIMITE_RECIPROCIDADE__"/>
        <property name="SICCR_HUB_WS_DB1_HOST" value="__SIFEC_SICCR_HUB_WS_DB1_HOST__"/>
        <property name="SICCR_HUB_WS_DB1_PASSWORD" value="__SIFEC_SICCR_HUB_WS_DB1_PASSWORD__"/>
        <property name="SICCR_HUB_WS_DB1_PORTA" value="__SIFEC_SICCR_HUB_WS_DB1_PORTA__"/>
        <property name="SICCR_HUB_WS_DB1_PROTOCOLO" value="__SIFEC_SICCR_HUB_WS_DB1_PROTOCOLO__"/>
        <property name="SICCR_HUB_WS_DB1_URL_BASE" value="__SIFEC_SICCR_HUB_WS_DB1_URL_BASE__"/>
        <property name="SICCR_HUB_WS_DB1_USUARIO" value="__SIFEC_SICCR_HUB_WS_DB1_USUARIO__"/>
        <property name="SICCR_HUB_WS_SERPRO_CD_CONSIGNATARIA" value="__SIFEC_SICCR_HUB_WS_SERPRO_CD_CONSIGNATARIA__"/>
        <property name="SICCR_HUB_WS_SERPRO_CD_PASSWORD_CONSIGNATARIA" value="__SIFEC_SICCR_HUB_WS_SERPRO_CD_PASSWORD_CONSIGNATARIA__"/>
        <property name="SICCR_HUB_WS_SERPRO_HOST" value="__SIFEC_SICCR_HUB_WS_SERPRO_HOST__"/>
        <property name="SICCR_HUB_WS_SERPRO_PROTOCOLO" value="__SIFEC_SICCR_HUB_WS_SERPRO_PROTOCOLO__"/>
        <property name="SICCR_HUB_WS_SERPRO_URL_BASE" value="__SIFEC_SICCR_HUB_WS_SERPRO_URL_BASE__"/>
        <property name="SICCR_IP_SERVER_SIFEC" value="__SIFEC_SICCR_IP_SERVER_SIFEC__"/>
        <property name="SICCR_SIICO_URL_HMP" value="__SIFEC_SICCR_SIICO_URL_HMP__"/>
        <property name="SICCR_URL_LDAP_EXTERNO" value="__SIFEC_SICCR_URL_LDAP_EXTERNO__"/>
        <property name="SICCR_URL_LDAP_INTERNO" value="__SIFEC_SICCR_URL_LDAP_INTERNO__"/>
        <property name="SICDT_URLBASE" value="__SIFEC_SICDT_URLBASE__"/>
        <property name="SIECM_GED_MOCK" value="__SIFEC_SIECM_GED_MOCK__"/>
        <property name="SIEMP_PASSWORD" value="__SIFEC_SIEMP_PASSWORD__"/>
        <property name="SIEMP_USUARIO" value="__SIFEC_SIEMP_USUARIO__"/>
        <property name="SIFEC_NOME_SISTEMA" value="__SIFEC_NOME_SISTEMA__"/>
        <property name="SIFEC_QRCODE_API_URL" value="__SIFEC_QRCODE_API_URL__"/>
        <property name="SIFEC_QRCODE_APX_URL" value="__SIFEC_QRCODE_APX_URL__"/>
        <property name="SIFEC_QRCODE_REQUEST_PERM" value="__SIFEC_QRCODE_REQUEST_PERM__"/>
        <property name="SIFEC_QRCODE_URL_API" value="__SIFEC_QRCODE_URL_API__"/>
        <property name="SIFEC_QRCODE_URL_APX" value="__SIFEC_QRCODE_URL_APX__"/>
        <property name="SIFEC_SEED" value="__SIFEC_SEED__"/>
        <property name="SIFEC_SISGD_CONTENT_TYPE_PROPOSICOES" value="__SIFEC_SISGD_CONTENT_TYPE_PROPOSICOES__"/>
        <property name="SIFEC_SISGD_NU_SEGTO" value="__SIFEC_SISGD_NU_SEGTO__"/>
        <property name="SIFEC_SISGD_PASSWORD" value="__SIFEC_SISGD_PASSWORD__"/>
        <property name="SIFEC_SISGD_SERVER_NAME" value="__SIFEC_SISGD_SERVER_NAME__"/>
        <property name="SIFEC_SISGD_USER" value="__SIFEC_SISGD_USER__"/>
        <property name="SIFEC_TIMEOUT_BARRAMENTO" value="__SIFEC_TIMEOUT_BARRAMENTO__"/>
        <property name="SIFEC_USUARIO" value="__SIFEC_USUARIO__"/>
        <property name="SIFEC_USUARIO_BARRAMENTO" value="__SIFEC_USUARIO_BARRAMENTO__"/>
        <property name="SIGCB_DATA_VENCIMENTO" value="__SIFEC_SIGCB_DATA_VENCIMENTO__"/>
        <property name="SIGEC_PASSWORD" value="__SIFEC_SIGEC_PASSWORD__"/>
        <property name="SIGEC_PORTABILIDADE_URLBASE" value="__SIFEC_SIGEC_PORTABILIDADE_URLBASE__"/>
        <property name="SIGEC_PORTABILIDADE_URLBASE_2" value="__SIFEC_SIGEC_PORTABILIDADE_URLBASE_2__"/>
        <property name="SIGEC_USUARIO" value="__SIFEC_SIGEC_USUARIO__"/>
        <property name="SILCR_URL_BROKER_LCR" value="__SIFEC_SILCR_URL_BROKER_LCR__"/>
        <property name="SILCR_URL_BROKER_SIBAR" value="__SIFEC_SILCR_URL_BROKER_SIBAR__"/>
        <property name="SIMTR_CONFORMIDADE_ID_PRODUTO" value="__SIFEC_SIMTR_CONFORMIDADE_ID_PRODUTO__"/>
        <property name="SIMTR_CONFORMIDADE_PROCESSO_ORIGEM" value="__SIFEC_SIMTR_CONFORMIDADE_PROCESSO_ORIGEM__"/>
        <property name="SIMTR_CONFORMIDADE_TIPO_RELACIONAMENTO_PESSOA" value="__SIFEC_SIMTR_CONFORMIDADE_TIPO_RELACIONAMENTO_PESSOA__"/>
        <property name="SIMTR_CONFORMIDADE_URLBASE" value="__SIFEC_SIMTR_CONFORMIDADE_URLBASE__"/>
        <property name="SIMTR_ID_PROCESSO_DOSSIE_PRODUTO" value="__SIFEC_SIMTR_ID_PROCESSO_DOSSIE_PRODUTO__"/>
        <property name="SIMTR_ID_PROCESSO_DOSSIE_PRODUTO_REC_DADOS" value="__SIFEC_SIMTR_ID_PROCESSO_DOSSIE_PRODUTO_REC_DADOS__"/>
        <property name="simulaSIRIC" value="__SIFEC_SIMULASIRIC__"/>
        <property name="SIPEN_PASSWORD" value="__SIFEC_SIPEN_PASSWORD__"/>
        <property name="SIPEN_USUARIO" value="__SIFEC_SIPEN_USUARIO__"/>
        <property name="SIROT_PORTA" value="__SIFEC_SIROT_PORTA__"/>
        <property name="SIROT_REDE_TRANSMISSORA" value="__SIFEC_SIROT_REDE_TRANSMISSORA__"/>
        <property name="SIROT_SERVIDOR" value="__SIFEC_SIROT_SERVIDOR__"/>
        <property name="SIRUR_AMBIENTE" value="__SIFEC_SIRUR_AMBIENTE__"/>
        <property name="SIRUR_API_MANAGER_API_KEY" value="__SIFEC_SIRUR_API_MANAGER_API_KEY__"/>
        <property name="SIWRC_URL" value="__SIFEC_SIWRC_URL__"/>
        <property name="sso.internet.baseUrl" value="__SIFEC_SSO_INTERNET_BASEURL__"/>
        <property name="sso.intranet.baseUrl" value="__SIFEC_SSO_INTRANET_BASEURL__"/>
        <property name="SSO_INTERNET_AUTH_URL" value="__SIFEC_SSO_INTERNET_AUTH_URL__"/>
        <property name="SSO_INTERNET_BEARER_ONLY" value="__SIFEC_SSO_INTERNET_BEARER_ONLY__"/>
        <property name="SSO_INTERNET_PUBLIC_CLIENT" value="__SIFEC_SSO_INTERNET_PUBLIC_CLIENT__"/>
        <property name="SSO_INTERNET_REALM_NAME" value="__SIFEC_SSO_INTERNET_REALM_NAME__"/>
        <property name="SSO_INTERNET_RESOURCE_NAME" value="__SIFEC_SSO_INTERNET_RESOURCE_NAME__"/>
        <property name="SSO_INTERNET_SECRET" value="__SIFEC_SSO_INTERNET_SECRET__"/>
        <property name="SSO_INTERNET_TYPE_OF_SSL_REQUIRED" value="__SIFEC_SSO_INTERNET_TYPE_OF_SSL_REQUIRED__"/>
        <property name="SSO_INTRANET_AUTH_URL" value="__SIFEC_SSO_INTRANET_AUTH_URL__"/>
        <property name="SSO_INTRANET_BEARER_ONLY" value="__SIFEC_SSO_INTRANET_BEARER_ONLY__"/>
        <property name="SSO_INTRANET_PUBLIC_CLIENT" value="__SIFEC_SSO_INTRANET_PUBLIC_CLIENT__"/>
        <property name="SSO_INTRANET_REALM_NAME" value="__SIFEC_SSO_INTRANET_REALM_NAME__"/>
        <property name="SSO_INTRANET_RESOURCE_NAME" value="__SIFEC_SSO_INTRANET_RESOURCE_NAME__"/>
        <property name="SSO_INTRANET_SECRET" value="__SIFEC_SSO_INTRANET_SECRET__"/>
        <property name="SSO_INTRANET_SERVICE_RESOURCE_NAME" value="__SIFEC_SSO_INTRANET_SERVICE_RESOURCE_NAME__"/>
        <property name="SSO_INTRANET_SERVICE_SECRET" value="__SIFEC_SSO_INTRANET_SERVICE_SECRET__"/>
        <property name="SSO_INTRANET_TYPE_OF_SSL_REQUIRED" value="__SIFEC_SSO_INTRANET_TYPE_OF_SSL_REQUIRED__"/>
        <property name="SSO_SERVICO_CLIENT_ID" value="__SIFEC_SSO_SERVICO_CLIENT_ID__"/>
        <property name="SSO_SERVICO_CLIENT_SECRET" value="__SIFEC_SSO_SERVICO_CLIENT_SECRET__"/>
        <property name="SSO_SERVICO_PATH_SETROLE" value="__SIFEC_SSO_SERVICO_PATH_SETROLE__"/>
        <property name="SSO_SERVICO_URL_BASE_INTRANET" value="__SIFEC_SSO_SERVICO_URL_BASE_INTRANET__"/>
        <property name="teste" value="__SIFEC_TESTE__"/>
        <property name="TESTE_MOCK_CONSULTA_AVALIACAO_RISCO" value="__SIFEC_TESTE_MOCK_CONSULTA_AVALIACAO_RISCO__"/>
        <property name="URL_BARRAMENTO" value="__SIFEC_URL_BARRAMENTO__"/>
        <property name="URL_BASE_SINCE" value="__SIFEC_URL_BASE_SINCE__"/>
        <property name="URL_BASE_SIREP" value="__SIFEC_URL_BASE_SIREP__"/>
        <property name="URL_BDCAIXA_WEB" value="__SIFEC_URL_BDCAIXA_WEB__"/>
        <property name="URL_CONSULTAR_BOLETO" value="__SIFEC_URL_CONSULTAR_BOLETO__"/>
        <property name="URL_LDAP_EXTERNO" value="__SIFEC_URL_LDAP_EXTERNO__"/>
        <property name="URL_MANUTENCAO_BOLETO" value="__SIFEC_URL_MANUTENCAO_BOLETO__"/>
        <property name="URL_SAP_RURAL" value="__SIFEC_URL_SAP_RURAL__"/>
        <property name="URL_SICLI" value="__SIFEC_URL_SICLI__"/>
        <property name="URL_SIFEC" value="__SIFEC_URL_SIFEC__"/>
        <property name="URL_SIPAN" value="__SIFEC_URL_SIPAN__"/>
        <property name="URL_SISCOAF" value="__SIFEC_URL_SISCOAF__"/>
        <property name="URL_SUAGR" value="__SIFEC_URL_SUAGR__"/>
        <property name="USER_SAP_RURAL" value="__SIFEC_USER_SAP_RURAL__"/>
        <property name="VEICULO_EMAIL_FROM" value="__SIFEC_VEICULO_EMAIL_FROM__"/>
        <property name="ZETRA_CLIENTE" value="__SIFEC_ZETRA_CLIENTE__"/>
        <property name="ZETRA_HOST" value="__SIFEC_ZETRA_HOST__"/>
        <property name="ZETRA_PASSWORD" value="__SIFEC_ZETRA_PASSWORD__"/>
        <property name="ZETRA_PROTOCOLO" value="__SIFEC_ZETRA_PROTOCOLO__"/>
        <property name="ZETRA_URL_BASE" value="__SIFEC_ZETRA_URL_BASE__"/>
        <property name="ZETRA_USUARIO" value="__SIFEC_ZETRA_USUARIO__"/>
    </system-properties>
     <vault>
        <vault-option name="KEYSTORE_URL" value="__VAULT_KEYSTORE_URL__"/>
        <vault-option name="KEYSTORE_PASSWORD" value="__VAULT_KEYSTORE_PASSWORD__"/>
        <vault-option name="KEYSTORE_ALIAS" value="__VAULT_KEYSTORE_ALIAS__"/>
        <vault-option name="SALT" value="__VAULT_SALT__"/>
        <vault-option name="ITERATION_COUNT" value="__VAULT_IC__"/>
        <vault-option name="ENC_FILE_DIR" value="__VAULT_ENC_FILE_DIR__"/>
      </vault> 
    <management>
        <security-realms>
            <security-realm name="ManagementRealm">
                <authentication>
                    <local default-user="$local" skip-group-loading="true"/>
                    <properties path="mgmt-users.properties" relative-to="jboss.server.config.dir"/>
                </authentication>
                <authorization map-groups-to-roles="false">
                    <properties path="mgmt-groups.properties" relative-to="jboss.server.config.dir"/>
                </authorization>
            </security-realm>
            <security-realm name="ApplicationRealm">
                <authentication>
                    <local default-user="$local" allowed-users="*" skip-group-loading="true"/>
                    <properties path="application-users.properties" relative-to="jboss.server.config.dir"/>
                </authentication>
                <authorization>
                    <properties path="application-roles.properties" relative-to="jboss.server.config.dir"/>
                </authorization>
            </security-realm>
        </security-realms>
        <audit-log>
            <formatters>
                <json-formatter name="json-formatter"/>
            </formatters>
            <handlers>
                <file-handler name="file" formatter="json-formatter" path="audit-log.log" relative-to="jboss.server.data.dir"/>
            </handlers>
            <logger log-boot="true" log-read-only="false" enabled="false">
                <handlers>
                    <handler name="file"/>
                </handlers>
            </logger>
        </audit-log>
        <management-interfaces>
            <native-interface security-realm="ManagementRealm">
                <socket-binding native="management-native"/>
            </native-interface>
            <http-interface security-realm="ManagementRealm">
                <socket-binding http="management-http"/>
            </http-interface>
        </management-interfaces>
        <access-control provider="simple">
            <role-mapping>
                <role name="SuperUser">
                    <include>
                        <user name="$local"/>
                    </include>
                </role>
            </role-mapping>
        </access-control>
    </management>
    <profile>
        <subsystem xmlns="urn:jboss:domain:logging:1.5">
            <size-rotating-file-handler name="FILE">
                <file relative-to="jboss.server.log.dir" path="server.log"/>
                <rotate-size value="10m"/>
                <max-backup-index value="3"/>
                <suffix value=".yyyy-MM-dd"/>
                <append value="true"/>
            </size-rotating-file-handler>
            <logger category="com.arjuna">
                <level name="WARN"/>
            </logger>
            <logger category="org.apache.tomcat.util.modeler">
                <level name="WARN"/>
            </logger>
            <logger category="org.jboss.as.config">
                <level name="INFO"/>
            </logger>
            <logger category="sun.rmi">
                <level name="WARN"/>
            </logger>
            <logger category="jacorb">
                <level name="WARN"/>
            </logger>
            <logger category="jacorb.config">
                <level name="ERROR"/>
            </logger>
            <root-logger>
                <level name="INFO"/>
                <handlers>
                    <handler name="FILE"/>
                </handlers>
            </root-logger>
            <formatter name="PATTERN">
                <!-- O padrão de log para o handler FILE deve ser: "%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n" para que os logs sejam encaminhados para o Graylog. -->
                <pattern-formatter pattern="%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%E%n"/>
            </formatter>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:cmp:1.1"/>
        <subsystem xmlns="urn:jboss:domain:datasources:1.2">
            <datasources>
                <datasource jndi-name="java:/jdbc/OracleSicdtDS" pool-name="jdbc/OracleSicdtDS" enabled="true" use-java-context="true">
                        <connection-url>__DATASOURCE_ORACLE_SICDT_CONNECTION_URL__</connection-url>
                        <driver-class>oracle.jdbc.OracleDriver</driver-class>
                        <driver>ojdbc6.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_ORACLE_SICDT_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_ORACLE_SICDT_MAX_POOL_SIZE__</max-pool-size>
                            <prefill>true</prefill>
                            <flush-strategy>IdleConnections</flush-strategy>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_ORACLE_SICDT_USER_NAME__</user-name>
                            <password>__DATASOURCE_ORACLE_SICDT_PASSWORD__</password>
                        </security>
                        <validation>
                            <valid-connection-checker class-name="org.jboss.resource.adapter.jdbc.vendor.OracleValidConnectionChecker"/>
                            <check-valid-connection-sql>select 1 from dual</check-valid-connection-sql>
                            <validate-on-match>true</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <timeout>
                            <idle-timeout-minutes>5</idle-timeout-minutes>
                        </timeout>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="true" jndi-name="java:/jdbc/OracleSiccrDS" pool-name="jdbc/OracleSiccrDS" enabled="true" use-ccm="true">
                        <connection-url>__DATASOURCE_ORACLE_SICCR_CONNECTION_URL__</connection-url>
                        <driver-class>oracle.jdbc.OracleDriver</driver-class>
                        <connection-property name="oracle.jdbc.ReadTimeout">
                            5000
                        </connection-property>
                        <driver>ojdbc6.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_ORACLE_SICCR_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_ORACLE_SICCR_MAX_POOL_SIZE__</max-pool-size>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_ORACLE_SICCR_USER_NAME__</user-name>
                            <password>__DATASOURCE_ORACLE_SICCR_PASSWORD__</password>
                        </security>
                        <validation>
                            <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleValidConnectionChecker"/>
                            <check-valid-connection-sql>select 1 from dual</check-valid-connection-sql>
                            <validate-on-match>true</validate-on-match>
                            <stale-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleStaleConnectionChecker"/>
                            <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleExceptionSorter"/>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/DB2SiempDS" pool-name="jdbc/DB2SiempDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_DB2_SIEMP_CONNECTION_URL__</connection-url>
                        <driver>db2</driver>
                        <security>
                            <user-name>__DATASOURCE_DB2_SIEMP_USER_NAME__</user-name>
                            <password>__DATASOURCE_DB2_SIEMP_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/DB2SifecDS" pool-name="jdbc/DB2SifecDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_DB2_SIFEC_CONNECTION_URL__</connection-url>
                        <connection-property name="progressiveStreaming">
                            2
                        </connection-property>
                        <driver>db2</driver>
                        <security>
                            <user-name>__DATASOURCE_DB2_SIFEC_USER_NAME__</user-name>
                            <password>__DATASOURCE_DB2_SIFEC_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/DB2SifesDS" pool-name="jdbc/DB2SifesDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_DB2_SIFES_CONNECTION_URL__</connection-url>
                        <driver>db2</driver>
                        <security>
                            <user-name>__DATASOURCE_DB2_SIFES_USER_NAME__</user-name>
                            <password>__DATASOURCE_DB2_SIFES_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/OracleSifesDS" pool-name="jdbc/OracleSifesDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_ORACLE_SIFES_CONNECTION_URL__</connection-url>
                        <driver-class>oracle.jdbc.OracleDriver</driver-class>
                        <driver>ojdbc6.jar</driver>
                        <security>
                            <user-name>__DATASOURCE_ORACLE_SIFES_USER_NAME__</user-name>
                            <password>__DATASOURCE_ORACLE_SIFES_PASSWORD__</password>
                        </security>
						<pool>
                            <min-pool-size>__DATASOURCE_ORACLE_SIFES_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_ORACLE_SIFES_MAX_POOL_SIZE__</max-pool-size>
                        </pool>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/SybaseSiempDS" pool-name="jdbc/SybaseSiempDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_SYBASE_SIEMP_CONNECTION_URL__</connection-url>
                        <driver-class>com.sybase.jdbc4.jdbc.SybDriver</driver-class>
                        <driver>jconn4.jar</driver>
                        <security>
                            <user-name>__DATASOURCE_SYBASE_SIEMP_USER_NAME__</user-name>
                            <password>__DATASOURCE_SYBASE_SIEMP_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/SybaseSiricDS" pool-name="jdbc/SybaseSiricDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_SYBASE_SIRIC_CONNECTION_URL__</connection-url>
                        <driver-class>com.sybase.jdbc4.jdbc.SybDriver</driver-class>
                        <driver>jconn4.jar</driver>
                        <security>
                            <user-name>__DATASOURCE_SYBASE_SIRIC_USER_NAME__</user-name>
                            <password>__DATASOURCE_SYBASE_SIRIC_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/SybaseSibanDS" pool-name="jdbc/SybaseSibanDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_SYBASE_SIBAN_CONNECTION_URL__</connection-url>
                        <driver-class>com.sybase.jdbc4.jdbc.SybDriver</driver-class>
                        <driver>jconn4.jar</driver>
                        <security>
                            <user-name>__DATASOURCE_SYBASE_SIBAN_USER_NAME__</user-name>
                            <password>__DATASOURCE_SYBASE_SIBAN_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>true</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/DB2SiccrDS" pool-name="jdbc/DB2SiccrDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_DB2_SICCR_CONNECTION_URL__</connection-url>
                        <driver-class>com.ibm.db2.jcc.DB2Driver</driver-class>
                        <driver>db2</driver>
                        <security>
                            <user-name>__DATASOURCE_DB2_SICCR_USER_NAME__</user-name>
                            <password>__DATASOURCE_DB2_SICCR_PASSWORD__</password>
                        </security>
                        <validation>
                            <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.db2.DB2ValidConnectionChecker"/>
                            <check-valid-connection-sql>select count(1) from SYSIBM.SYSDUMMY1</check-valid-connection-sql>
                            <validate-on-match>false</validate-on-match>
                            <background-validation>false</background-validation>
                            <stale-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.db2.DB2StaleConnectionChecker"/>
                            <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.db2.DB2ExceptionSorter"/>
                        </validation>
                        <timeout>
                            <set-tx-query-timeout>false</set-tx-query-timeout>
                            <blocking-timeout-millis>0</blocking-timeout-millis>
                            <idle-timeout-minutes>0</idle-timeout-minutes>
                            <query-timeout>0</query-timeout>
                            <use-try-lock>0</use-try-lock>
                            <allocation-retry>0</allocation-retry>
                            <allocation-retry-wait-millis>0</allocation-retry-wait-millis>
                        </timeout>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/SybaseSifbnDS" pool-name="SybaseSifbnDS" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_SYBASE_SIFBN_CONNECTION_URL__</connection-url>
                        <driver-class>com.sybase.jdbc4.jdbc.SybDriver</driver-class>
                        <driver>jconn4.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_SYBASE_SIFBN_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_SYBASE_SIFBN_MAX_POOL_SIZE__</max-pool-size>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_SYBASE_SIFBN_USER_NAME__</user-name>
                            <password>__DATASOURCE_SYBASE_SIFBN_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>true</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <timeout>
                            <set-tx-query-timeout>false</set-tx-query-timeout>
                            <blocking-timeout-millis>0</blocking-timeout-millis>
                            <idle-timeout-minutes>0</idle-timeout-minutes>
                            <query-timeout>0</query-timeout>
                            <use-try-lock>0</use-try-lock>
                            <allocation-retry>0</allocation-retry>
                            <allocation-retry-wait-millis>0</allocation-retry-wait-millis>
                        </timeout>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="false" jndi-name="java:/jdbc/SybaseSifbnDS02" pool-name="SybaseSifbnDS02" enabled="true" use-ccm="false">
                        <connection-url>__DATASOURCE_SYBASE_SIFBN02_CONNECTION_URL__</connection-url>
                        <driver-class>com.sybase.jdbc4.jdbc.SybDriver</driver-class>
                        <driver>jconn4.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_SYBASE_SIFBN02_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_SYBASE_SIFBN02_MAX_POOL_SIZE__</max-pool-size>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_SYBASE_SIFBN02_USER_NAME__</user-name>
                            <password>__DATASOURCE_SYBASE_SIFBN02_PASSWORD__</password>
                        </security>
                        <validation>
                            <validate-on-match>true</validate-on-match>
                            <background-validation>false</background-validation>
                        </validation>
                        <timeout>
                            <set-tx-query-timeout>false</set-tx-query-timeout>
                            <blocking-timeout-millis>0</blocking-timeout-millis>
                            <idle-timeout-minutes>0</idle-timeout-minutes>
                            <query-timeout>0</query-timeout>
                            <use-try-lock>0</use-try-lock>
                            <allocation-retry>0</allocation-retry>
                            <allocation-retry-wait-millis>0</allocation-retry-wait-millis>
                        </timeout>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="true" jndi-name="java:/jdbc/OracleSirurDS" pool-name="jdbc/OracleSirurDS" enabled="true" use-ccm="true">
                        <connection-url>__DATASOURCE_ORACLE_SIRUR_CONNECTION_URL__</connection-url>
                        <driver-class>oracle.jdbc.OracleDriver</driver-class>
                        <connection-property name="oracle.jdbc.ReadTimeout">
                            5000
                        </connection-property>
                        <driver>ojdbc6.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_ORACLE_SIRUR_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_ORACLE_SIRUR_MAX_POOL_SIZE__</max-pool-size>
                            <prefill>true</prefill>
                            <flush-strategy>IdleConnections</flush-strategy>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_ORACLE_SIRUR_USER_NAME__</user-name>
                            <password>__DATASOURCE_ORACLE_SIRUR_PASSWORD__</password>
                        </security>
                        <validation>
                            <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleValidConnectionChecker"/>
                            <check-valid-connection-sql>select 1 from dual</check-valid-connection-sql>
                            <validate-on-match>true</validate-on-match>
                            <stale-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleStaleConnectionChecker"/>
                            <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.oracle.OracleExceptionSorter"/>
                        </validation>
                        <timeout>
                            <set-tx-query-timeout>true</set-tx-query-timeout>
                            <blocking-timeout-millis>10000</blocking-timeout-millis>
                            <query-timeout>10000</query-timeout>
                            <use-try-lock>1</use-try-lock>
                            <allocation-retry>1</allocation-retry>
                            <allocation-retry-wait-millis>10000</allocation-retry-wait-millis>
                        </timeout>
                        <statement>
                            <share-prepared-statements>false</share-prepared-statements>
                        </statement>
                    </datasource>
                    <datasource jta="true" jndi-name="java:/jdbc/IdmsSiapxDS" pool-name="jdbc/IdmsSiapxDS" enabled="true" use-ccm="true">
                        <connection-url>__DATASOURCE_IDMS_SIAPX_CONNECTION_URL__</connection-url>
                        <driver-class>ca.idms.jdbc.IdmsJdbcDriver</driver-class>
                        <driver>idmsjdbc.jar</driver>
                        <pool>
                            <min-pool-size>__DATASOURCE_IDMS_SIAPX_MIN_POOL_SIZE__</min-pool-size>
                            <max-pool-size>__DATASOURCE_IDMS_SIAPX_MAX_POOL_SIZE__</max-pool-size>
                            <flush-strategy>IdleConnections</flush-strategy>
                        </pool>
                        <security>
                            <user-name>__DATASOURCE_IDMS_SIAPX_USER_NAME__</user-name>
                            <password>__DATASOURCE_IDMS_SIAPX_PASSWORD__</password>
                        </security>
                        <validation>
                            <check-valid-connection-sql>SELECT CURRENT DATE FROM SYSCA.SINGLETON_NULL</check-valid-connection-sql>
                            <validate-on-match>true</validate-on-match>
                        </validation>
                        <timeout>
                            <idle-timeout-minutes>5</idle-timeout-minutes>
                            <allocation-retry>25</allocation-retry>
                            <allocation-retry-wait-millis>10000</allocation-retry-wait-millis>
                        </timeout>
                    </datasource>
                <drivers>
                    <driver name="h2" module="com.h2database.h2">
                        <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
                    </driver>                    
                    <driver name="db2" module="com.ibm.db2">
                        <driver-class>com.ibm.db2.jcc.DB2Driver</driver-class>
                    </driver>
                </drivers>
            </datasources>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:deployment-scanner:1.1">
            <deployment-scanner path="deployments" relative-to="jboss.server.base.dir" scan-interval="0"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:ee:1.2">
            <spec-descriptor-property-replacement>false</spec-descriptor-property-replacement>
            <jboss-descriptor-property-replacement>true</jboss-descriptor-property-replacement>
            <annotation-property-replacement>false</annotation-property-replacement>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:ejb3:1.5">
            <session-bean>
                <stateless>
                    <bean-instance-pool-ref pool-name="slsb-strict-max-pool"/>
                </stateless>
                <stateful default-access-timeout="5000" cache-ref="simple" clustered-cache-ref="clustered"/>
                <singleton default-access-timeout="5000"/>
            </session-bean>
            <mdb>
                <resource-adapter-ref resource-adapter-name="${ejb.resource-adapter-name:hornetq-ra}"/>
                <bean-instance-pool-ref pool-name="mdb-strict-max-pool"/>
            </mdb>
            <pools>
                <bean-instance-pools>
                    <strict-max-pool name="slsb-strict-max-pool" max-pool-size="20" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
                    <strict-max-pool name="mdb-strict-max-pool" max-pool-size="20" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>
                </bean-instance-pools>
            </pools>
            <caches>
                <cache name="simple" aliases="NoPassivationCache"/>
                <cache name="passivating" passivation-store-ref="file" aliases="SimpleStatefulCache"/>
                <cache name="clustered" passivation-store-ref="infinispan" aliases="StatefulTreeCache"/>
            </caches>
            <passivation-stores>
                <file-passivation-store name="file"/>
                <cluster-passivation-store name="infinispan" cache-container="ejb"/>
            </passivation-stores>
            <async thread-pool-name="default"/>
            <timer-service thread-pool-name="default" default-data-store="default-file-store">
                <data-stores>
                    <file-data-store name="default-file-store" path="timer-service-data" relative-to="jboss.server.data.dir"/>
                </data-stores>
            </timer-service>
            <remote connector-ref="remoting-connector" thread-pool-name="default"/>
            <thread-pools>
                <thread-pool name="default">
                    <!-- <max-threads count="10"/> -->
                    <max-threads count="128"/>
                    <keepalive-time time="100" unit="milliseconds"/>
                </thread-pool>
            </thread-pools>
            <iiop enable-by-default="false" use-qualified-name="false"/>
            <default-security-domain value="other"/>
            <default-missing-method-permissions-deny-access value="true"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:infinispan:1.5">
            <cache-container name="singleton" aliases="cluster ha-partition" default-cache="default">
                <transport lock-timeout="60000"/>
                <replicated-cache name="default" mode="SYNC" batching="true">
                    <locking isolation="REPEATABLE_READ"/>
                </replicated-cache>
            </cache-container>
            <cache-container name="web" aliases="standard-session-cache" default-cache="repl" module="org.jboss.as.clustering.web.infinispan">
                <transport lock-timeout="60000"/>
                <replicated-cache name="repl" mode="ASYNC" batching="true">
                    <file-store/>
                </replicated-cache>
                <replicated-cache name="sso" mode="SYNC" batching="true"/>
                <distributed-cache name="dist" mode="ASYNC" batching="true" l1-lifespan="0">
                    <file-store/>
                </distributed-cache>
            </cache-container>
            <cache-container name="ejb" aliases="sfsb sfsb-cache" default-cache="repl" module="org.jboss.as.clustering.ejb3.infinispan">
                <transport lock-timeout="60000"/>
                <replicated-cache name="repl" mode="ASYNC" batching="true">
                    <eviction strategy="LRU" max-entries="10000"/>
                    <file-store/>
                </replicated-cache>
                <!--
                  ~  Clustered cache used internally by EJB subsytem for managing the client-mapping(s) of
                  ~                 the socketbinding referenced by the EJB remoting connector 
                  -->
                <replicated-cache name="remote-connector-client-mappings" mode="SYNC" batching="true"/>
                <distributed-cache name="dist" mode="ASYNC" batching="true" l1-lifespan="0">
                    <eviction strategy="LRU" max-entries="10000"/>
                    <file-store/>
                </distributed-cache>
            </cache-container>
            <cache-container name="hibernate" default-cache="local-query" module="org.jboss.as.jpa.hibernate:4">
                <transport lock-timeout="60000"/>
                <local-cache name="local-query">
                    
                    <eviction strategy="LRU" max-entries="10000"/>
                    <expiration max-idle="100000"/>
                </local-cache>
                <invalidation-cache name="entity" mode="SYNC">
                    <transaction mode="NON_XA"/>
                    <eviction strategy="LRU" max-entries="10000"/>
                    <expiration max-idle="100000"/>
                </invalidation-cache>
                <replicated-cache name="timestamps" mode="ASYNC"/>
            </cache-container>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jacorb:1.4">
            <orb socket-binding="jacorb" ssl-socket-binding="jacorb-ssl">
                <initializers transactions="spec" security="identity"/>
            </orb>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jaxrs:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jca:1.1">
            <archive-validation enabled="true" fail-on-error="true" fail-on-warn="false"/>
            <bean-validation enabled="true"/>
            <default-workmanager>
                <short-running-threads>
                    <core-threads count="50"/>
                    <queue-length count="50"/>
                    <max-threads count="50"/>
                    <keepalive-time time="10" unit="seconds"/>
                </short-running-threads>
                <long-running-threads>
                    <core-threads count="50"/>
                    <queue-length count="50"/>
                    <max-threads count="50"/>
                    <keepalive-time time="10" unit="seconds"/>
                </long-running-threads>
            </default-workmanager>
            <cached-connection-manager/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jdr:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jgroups:1.1" default-stack="udp">
            <stack name="udp">
                <transport type="UDP" socket-binding="jgroups-udp"/>
                <protocol type="PING"/>
                <protocol type="MERGE3"/>
                <protocol type="FD_SOCK" socket-binding="jgroups-udp-fd"/>
                <protocol type="FD"/>
                <protocol type="VERIFY_SUSPECT"/>
                <protocol type="pbcast.NAKACK"/>
                <protocol type="UNICAST2"/>
                <protocol type="pbcast.STABLE"/>
                <protocol type="pbcast.GMS"/>
                <protocol type="UFC"/>
                <protocol type="MFC"/>
                <protocol type="FRAG2"/>
                <protocol type="RSVP"/>
            </stack>
            <stack name="tcp">
                <transport type="TCP" socket-binding="jgroups-tcp"/>
                <protocol type="MPING" socket-binding="jgroups-mping"/>
                <protocol type="MERGE2"/>
                <protocol type="FD_SOCK" socket-binding="jgroups-tcp-fd"/>
                <protocol type="FD"/>
                <protocol type="VERIFY_SUSPECT"/>
                <protocol type="pbcast.NAKACK"/>
                <protocol type="UNICAST2"/>
                <protocol type="pbcast.STABLE"/>
                <protocol type="pbcast.GMS"/>
                <protocol type="UFC"/>
                <protocol type="MFC"/>
                <protocol type="FRAG2"/>
                <protocol type="RSVP"/>
            </stack>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jmx:1.3">
            <expose-resolved-model/>
            <expose-expression-model/>
            <remoting-connector/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jpa:1.1">
            <jpa default-datasource="" default-extended-persistence-inheritance="DEEP"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:jsf:1.0"/>
        <subsystem xmlns="urn:jboss:domain:jsr77:1.0"/>
        <subsystem xmlns="urn:jboss:domain:mail:1.2">
            <mail-session name="java:jboss/mail/FECMail" jndi-name="java:jboss/mail/FECMail">
                <smtp-server outbound-socket-binding-ref="mail-smtp"/>
            </mail-session>
            <mail-session name="java:jboss/mail/FECMailExterno" jndi-name="java:jboss/mail/FECMailExterno">
                <smtp-server outbound-socket-binding-ref="mail-smtp"/>
            </mail-session>
            <mail-session name="java:jboss/mail/caixamail" jndi-name="java:jboss/mail/caixamail">
                <smtp-server outbound-socket-binding-ref="mail-smtp"/>
            </mail-session>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:messaging:1.4">
            <hornetq-server>
                <cluster-password>${jboss.messaging.cluster.password:CHANGE ME!!}</cluster-password>
                <persistence-enabled>true</persistence-enabled>
                <journal-type>NIO</journal-type>
                <journal-min-files>2</journal-min-files>
                <connectors>
                    <netty-connector name="netty" socket-binding="messaging"/>
                    <netty-connector name="netty-throughput" socket-binding="messaging-throughput">
                        <param key="batch-delay" value="50"/>
                    </netty-connector>
                    <in-vm-connector name="in-vm" server-id="0"/>
                </connectors>
                <acceptors>
                    <netty-acceptor name="netty" socket-binding="messaging"/>
                    <netty-acceptor name="netty-throughput" socket-binding="messaging-throughput">
                        <param key="batch-delay" value="50"/>
                        <param key="direct-deliver" value="false"/>
                    </netty-acceptor>
                    <in-vm-acceptor name="in-vm" server-id="0"/>
                </acceptors>                
                <security-settings>
                    <security-setting match="#">
                        <permission type="send" roles="guest"/>
                        <permission type="consume" roles="guest"/>
                        <permission type="createNonDurableQueue" roles="guest"/>
                        <permission type="deleteNonDurableQueue" roles="guest"/>
                    </security-setting>
                </security-settings>
                <address-settings>
                    <!--default for catch all-->
                    <address-setting match="#">
                        <dead-letter-address>jms.queue.DLQ</dead-letter-address>
                        <expiry-address>jms.queue.ExpiryQueue</expiry-address>
                        <redelivery-delay>0</redelivery-delay>
                        <redistribution-delay>1000</redistribution-delay>
                        <max-size-bytes>10485760</max-size-bytes>
                        <address-full-policy>PAGE</address-full-policy>
                        <page-size-bytes>2097152</page-size-bytes>
                        <message-counter-history-day-limit>10</message-counter-history-day-limit>
                    </address-setting>
                </address-settings>
                <jms-connection-factories>
                    <connection-factory name="InVmConnectionFactory">
                        <connectors>
                            <connector-ref connector-name="in-vm"/>
                        </connectors>
                        <entries>
                            <entry name="java:/ConnectionFactory"/>
                        </entries>
                    </connection-factory>
                    <connection-factory name="RemoteConnectionFactory">
                        <connectors>
                            <connector-ref connector-name="netty"/>
                        </connectors>
                        <entries>
                            <entry name="java:jboss/exported/jms/RemoteConnectionFactory"/>
                        </entries>
                        <ha>true</ha>
                        <block-on-acknowledge>true</block-on-acknowledge>
                        <retry-interval>1000</retry-interval>
                        <retry-interval-multiplier>1.0</retry-interval-multiplier>
                        <reconnect-attempts>-1</reconnect-attempts>
                    </connection-factory>
                    <pooled-connection-factory name="hornetq-ra">
                        <transaction mode="xa"/>
                        <connectors>
                            <connector-ref connector-name="in-vm"/>
                        </connectors>
                        <entries>
                            <entry name="java:/JmsXA"/>
                        </entries>
                    </pooled-connection-factory>
                </jms-connection-factories>
                <jms-destinations>
                    <jms-queue name="ExpiryQueue">
                        <entry name="java:/jms/queue/ExpiryQueue"/>
                    </jms-queue>
                    <jms-queue name="DLQ">
                        <entry name="java:/jms/queue/DLQ"/>
                    </jms-queue>
                </jms-destinations>
            </hornetq-server>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:modcluster:1.2">
	        <mod-cluster-config advertise-socket="modcluster" connector="ajp">
                <dynamic-load-provider>
                    <load-metric type="cpu"/>
                </dynamic-load-provider>
            </mod-cluster-config>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:naming:1.4">
            <remote-naming/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:pojo:1.0"/>
        <subsystem xmlns="urn:jboss:domain:remoting:1.2">
            <connector name="remoting-connector" socket-binding="remoting" security-realm="ApplicationRealm"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:resource-adapters:1.1">
                <resource-adapters>
                    <resource-adapter id="wmq.jmsra.rar">
                        <archive>
                            wmq.jmsra.rar
                        </archive>
                        <transaction-support>NoTransaction</transaction-support>
                        <connection-definitions>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiapxConnectionFactory" enabled="true" pool-name="java:/jms/SiapxConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIAPX_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIAPX_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIAPX_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIAPX_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIAPX_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIAPX_QUEUEMANAGER__
                                </config-property>
                                <pool>
                                    <min-pool-size>__MQ_CD_SIAPX_MIN_POOL_SIZE__</min-pool-size>
                                    <max-pool-size>__MQ_CD_SIAPX_MAX_POOL_SIZE__</max-pool-size>
                                </pool>
                                <security>
                                    <application/>
                                </security>
                                <validation>
                                    <background-validation>true</background-validation>
                                </validation>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiapxConnectionFactoryFCE" enabled="true" pool-name="java:/jms/SiapxConnectionFactoryFCE">
                                <config-property name="port">
                                    __MQ_CD_SIAPXFCE_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIAPXFCE_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIAPXFCE_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIAPXFCE_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIAPXFCE_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIAPXFCE_QUEUEMANAGER__
                                </config-property>
                                <validation>
                                    <background-validation>false</background-validation>
                                </validation>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiormConnectionFactory" pool-name="SiormConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIORM_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIORM_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIORM_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIORM_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIORM_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIORM_QUEUEMANAGER__
                                </config-property>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SipesConnectionFactory" enabled="true" pool-name="java:/jms/SipesConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIFES_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIFES_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIFES_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIFES_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIFES_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIFES_QUEUEMANAGER__
                                </config-property>
                                <security>
                                    <application/>
                                </security>
                                <validation>
                                    <background-validation>false</background-validation>
                                </validation>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiricConnectionFactory" enabled="true" pool-name="java:/jms/SiricConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIRIC_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIRIC_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIRIC_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIRIC_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIRIC_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIRIC_QUEUEMANAGER__
                                </config-property>
                                <security>
                                    <application/>
                                </security>
                                <validation>
                                    <background-validation>false</background-validation>
                                </validation>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiempConnectionFactory" pool-name="SiempConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIEMP_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIEMP_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIEMP_USERNAME__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIEMP_PASSWORD__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIEMP_CHANNEL__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIEMP_QUEUEMANAGER__
                                </config-property>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiarcConnectionFactory" pool-name="SiarcConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIARC_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIARC_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIARC_USERNAME__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIARC_PASSWORD__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIARC_CHANNEL__
                                </config-property>
                                <config-property name="transportType">
                                    __MQ_CD_SIARC_TRANSPORT__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SIARC_QUEUEMANAGER__
                                </config-property>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiabeConnectionFactory" pool-name="SiabeConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SIABE_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SIABE_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SIABE_USERNAME__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SIABE_PASSWORD__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SIABE_CHANNEL__
                                </config-property>
                                <config-property name="queueManager">
                                    BRD3
                                </config-property>
                                <pool>
                                    <min-pool-size>0</min-pool-size>
                                    <max-pool-size>20</max-pool-size>
                                    <flush-strategy>FailingConnectionOnly</flush-strategy>
                                </pool>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SiccrConnectionFactory" pool-name="SiccrConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SICCR_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SICCR_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SICCR_USERNAME__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SICCR_CHANNEL__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SICCR_PASSWORD__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SICCR_QUEUEMANAGER__
                                </config-property>
                                <pool>
                                    <min-pool-size>__MQ_CD_SICCR_MIN_POOL_SIZE__</min-pool-size>
                                    <max-pool-size>__MQ_CD_SICCR_MAX_POOL_SIZE__</max-pool-size>
                                    <flush-strategy>FailingConnectionOnly</flush-strategy>
                                </pool>
                            </connection-definition>
                            <connection-definition class-name="com.ibm.mq.connector.outbound.ManagedConnectionFactoryImpl" jndi-name="java:/jms/SicliConnectionFactory" enabled="true" pool-name="java:/jms/SicliConnectionFactory">
                                <config-property name="port">
                                    __MQ_CD_SICLI_PORT__
                                </config-property>
                                <config-property name="hostName">
                                    __MQ_CD_SICLI_HOSTNAME__
                                </config-property>
                                <config-property name="username">
                                    __MQ_CD_SICLI_USERNAME__
                                </config-property>
                                <config-property name="password">
                                    __MQ_CD_SICLI_PASSWORD__
                                </config-property>
                                <config-property name="channel">
                                    __MQ_CD_SICLI_CHANNEL__
                                </config-property>
                                <config-property name="queueManager">
                                    __MQ_CD_SICLI_QUEUEMANAGER__
                                </config-property>
                                <security>
                                    <application/>
                                </security>
                                <validation>
                                    <background-validation>false</background-validation>
                                </validation>
                            </connection-definition>
                        </connection-definitions>
                        <admin-objects>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIFEC.REQ.PORTAL" enabled="true" use-java-context="false" pool-name="java:/jms/SIFEC.REQ.PORTAL">
                                <config-property name="CCSID">
                                    1208
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIFEC.REQ.PORTAL
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.CONSULTA_CLIENTE" pool-name="SIBAR.REQ.CONSULTA_CLIENTE">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.CONSULTA_CLIENTE
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.CONSULTA_CLIENTE" pool-name="SIBAR.RSP.CONSULTA_CLIENTE">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.CONSULTA_CLIENTE
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.CANCELAMENTO_AVALIACAO_RISCO" pool-name="SIBAR.REQ.CANCELAMENTO_AVALIACAO_RISCO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.CANCELAMENTO_AVALIACAO_RISCO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.PESQUISA_CADASTRAL" pool-name="SIBAR.RSP.PESQUISA_CADASTRAL">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.PESQUISA_CADASTRAL
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SICCR.RSP.AVALIACAO_RISCO_CREDITO" pool-name="SICCR.RSP.AVALIACAO_RISCO_CREDITO">
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SICCR.RSP.AVALIACAO_RISCO_CREDITO
                                </config-property>
                                <config-property name="CCSID">
                                    500
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.DESBLOQUEIO_ALCADA" enabled="true" use-java-context="false" pool-name="SIBAR.RSP.DESBLOQUEIO_ALCADA">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.DESBLOQUEIO_ALCADA
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/LQ.RSP.SIRUR.AVALIACAO_RISCO_CREDITO" pool-name="LQ.RSP.SIRUR.AVALIACAO_RISCO_CREDITO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    LQ.RSP.SIRUR.AVALIACAO_RISCO_CREDITO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.ORQUESTRACAO_MENSAGEM" pool-name="SIBAR.RSP.ORQUESTRACAO_MENSAGEM">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.ORQUESTRACAO_MENSAGEM
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIAPX.RSP.AVALIACAO_RISCO_CREDITO" enabled="true" use-java-context="false" pool-name="SIAPX.RSP.AVALIACAO_RISCO_CREDITO">
                                <config-property name="baseQueueName">
                                    SIAPX.RSP.AVALIACAO_RISCO_CREDITO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="CCSID">
                                    500
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.CONSULTA_AVALIACAO_RISCO" enabled="true" use-java-context="false" pool-name="java:/jms/SIBAR.REQ.CONSULTA_AVALIACAO_RISCO">
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.CONSULTA_AVALIACAO_RISCO
                                </config-property>
                                <config-property name="CCSID">
                                    500
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.CONSULTA_AVALIACAO_RISCO" enabled="true" use-java-context="false" pool-name="java:/jms/SIBAR.RSP.CONSULTA_AVALIACAO_RISCO">
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.CONSULTA_AVALIACAO_RISCO
                                </config-property>
                                <config-property name="CCSID">
                                    500
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIRUR.RSP.AVALIACAO_RISCO_CREDITO" pool-name="SIRUR.RSP.AVALIACAO_RISCO_CREDITO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIRUR.RSP.AVALIACAO_RISCO_CREDITO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.RELATORIO_AVALIACAO_RISCO" pool-name="SIBAR.REQ.RELATORIO_AVALIACAO_RISCO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.RELATORIO_AVALIACAO_RISCO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIEMP.RSP.AVALIACAO_RISCO_CREDITO" pool-name="SIEMP.RSP.AVALIACAO_RISCO_CREDITO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIEMP.RSP.AVALIACAO_RISCO_CREDITO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.CONSULTA_BENEFICIARIO_INSS" use-java-context="false" pool-name="java:/jms/SIBAR.RSP.CONSULTA_BENEFICIARIO_INSS">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.CONSULTA_BENEFICIARIO_INSS
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.MANUTENCAO_CLIENTE" pool-name="SIBAR.REQ.MANUTENCAO_CLIENTE">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.MANUTENCAO_CLIENTE
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.AVALIACAO_RISCO_PROTOCOLO" pool-name="SIBAR.RSP.AVALIACAO_RISCO_PROTOCOLO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.AVALIACAO_RISCO_PROTOCOLO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.PESQUISA_CADASTRAL" pool-name="SIBAR.REQ.PESQUISA_CADASTRAL">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.PESQUISA_CADASTRAL
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SICCR.RSP.CREDITO" use-java-context="false" pool-name="java:/jms/SICCR.RSP.CREDITO">
                                <config-property name="CCSID">
                                    1208
                                </config-property>
                                <config-property name="baseQueueName">
                                    SICCR.RSP.CREDITO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SICCR.REQ.CREDITO" use-java-context="false" pool-name="java:/jms/SICCR.REQ.CREDITO">
                                <config-property name="CCSID">
                                    1208
                                </config-property>
                                <config-property name="baseQueueName">
                                    SICCR.REQ.CREDITO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.DESBLOQUEIO_ALCADA" enabled="true" use-java-context="false" pool-name="SIBAR.REQ.DESBLOQUEIO_ALCADA">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.DESBLOQUEIO_ALCADA
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.MANUTENCAO_CLIENTE" pool-name="SIBAR.RSP.MANUTENCAO_CLIENTE">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.MANUTENCAO_CLIENTE
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.AVALIACAO_RISCO_CREDITO" pool-name="SIBAR.REQ.AVALIACAO_RISCO_CREDITO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.AVALIACAO_RISCO_CREDITO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.ORQUESTRACAO_MENSAGEM" pool-name="SIBAR.REQ.ORQUESTRACAO_MENSAGEM">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.ORQUESTRACAO_MENSAGEM
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIAPX.REQ.CONSIGNACAO" enabled="true" use-java-context="false" pool-name="java:/jms/SIAPX.REQ.CONSIGNACAO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    LQ.RSP.SIARC.BACEN_PESQUISA
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.RELATORIO_AVALIACAO_RISCO" pool-name="SIBAR.RSP.RELATORIO_AVALIACAO_RISCO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.RELATORIO_AVALIACAO_RISCO
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.REQ.CONSULTA_BENEFICIARIO_INSS" use-java-context="false" pool-name="java:/jms/SIBAR.REQ.CONSULTA_BENEFICIARIO_INSS">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="targetClient">
                                    MQ
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.REQ.CONSULTA_BENEFICIARIO_INSS
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIBAR.RSP.CANCELAMENTO_AVALIACAO_RISCO" pool-name="SIBAR.RSP.CANCELAMENTO_AVALIACAO_RISCO">
                                <config-property name="CCSID">
                                    500
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIBAR.RSP.CANCELAMENTO_AVALIACAO_RISCO
                                </config-property>
                            </admin-object>
                            <admin-object class-name="com.ibm.mq.connector.outbound.MQQueueProxy" jndi-name="java:/jms/SIFEC.RSP.PORTAL" enabled="true" use-java-context="false" pool-name="java:/jms/SIFEC.RSP.PORTAL">
                                <config-property name="CCSID">
                                    1208
                                </config-property>
                                <config-property name="baseQueueName">
                                    SIFEC.RSP.PORTAL
                                </config-property>
                            </admin-object>
                        </admin-objects>
                    </resource-adapter>
                </resource-adapters>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:sar:1.0"/>
        <subsystem xmlns="urn:jboss:domain:security:1.2">
            <security-domains>
                <security-domain name="other" cache-type="default">
                    <authentication>
                        <login-module code="Remoting" flag="optional">
                            <module-option name="password-stacking" value="useFirstPass"/>
                        </login-module>
                        <login-module code="RealmDirect" flag="required">
                            <module-option name="password-stacking" value="useFirstPass"/>
                        </login-module>
                    </authentication>
                </security-domain>
                <security-domain name="jboss-web-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
                <security-domain name="jboss-ejb-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
                <security-domain name="jaas-sifec" cache-type="default">
                        <authentication>
                            <login-module code="org.jboss.security.auth.spi.LdapExtLoginModule" flag="sufficient">
                                <module-option name="allowEmptyPasswords" value="true"/>
                                <module-option name="baseCtxDN" value="__LDAP_LOGIN_MODULE_LDAP_EXT_BASECTXDN__"/>
                                <module-option name="baseFilter" value="(uid={0})"/>
                                <module-option name="java.naming.provider.url" value="__LDAP_LOGIN_MODULE_LDAP_EXT_URL__"/>
                                <module-option name="java.naming.security.authentication" value="simple"/>
                                <module-option name="roleAttributeID" value="dn"/>
                                <module-option name="roleAttributeIsDN" value="true"/>
                                <module-option name="roleFilter" value="__LDAP_LOGIN_MODULE_LDAP_EXT_ROLEFILTER__"/>
                                <module-option name="roleNameAttributeID" value="cn"/>
                                <module-option name="rolesCtxDN" value="__LDAP_LOGIN_MODULE_LDAP_EXT_ROLESCTXDN__"/>
                                <module-option name="searchScope" value="SUBTREE_SCOPE"/>
                                <module-option name="searchTimeLimit" value="5000"/>
                                <module-option name="throwValidateError" value="true"/>
                            </login-module>
                            <login-module code="org.jboss.security.auth.spi.LdapLoginModule" flag="sufficient">
                                <module-option name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory"/>
                                <module-option name="java.naming.provider.url" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN_URL__"/>
                                <module-option name="java.naming.security.authentication" value="simple"/>
                                <module-option name="principalDNPrefix" value="uid="/>
                                <module-option name="principalDNSuffix" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN_PRINCIPALDNSUFFIX__"/>
                                <module-option name="rolesCtxDN" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN_ROLESCTXDN__"/>
                                <module-option name="uidAttributeID" value="uniqueMember"/>
                                <module-option name="matchOnUserDN" value="true"/>
                                <module-option name="roleAttributeID" value="cn"/>
                                <module-option name="roleAttributeIsDN" value="false"/>
                                <module-option name="searchTimeLimit" value="5000"/>
                                <module-option name="searchScope" value="SUBTREE_SCOPE"/>
                            </login-module>
                            <login-module name="org.jboss.security.auth.spi.LdapLoginModule-2" code="org.jboss.security.auth.spi.LdapLoginModule" flag="sufficient">
                                <module-option name="java.naming.factory.initial" value="com.sun.jndi.ldap.LdapCtxFactory"/>
                                <module-option name="java.naming.provider.url" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN2_URL__"/>
                                <module-option name="java.naming.security.authentication" value="simple"/>
                                <module-option name="principalDNPrefix" value="uid="/>
                                <module-option name="principalDNSuffix" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN2_PRINCIPALDNSUFFIX__"/>
                                <module-option name="rolesCtxDN" value="__LDAP_LOGIN_MODULE_LDAP_LOGIN2_ROLESCTXDN__"/>
                                <module-option name="uidAttributeID" value="uniqueMember"/>
                                <module-option name="matchOnUserDN" value="true"/>
                                <module-option name="roleAttributeID" value="cn"/>
                                <module-option name="roleAttributeIsDN" value="false"/>
                                <module-option name="searchTimeLimit" value="5000"/>
                                <module-option name="searchScope" value="SUBTREE_SCOPE"/>
                            </login-module>
                        </authentication>
                    </security-domain>
                    <security-domain name="keycloak">
                        <authentication>
                            <login-module code="org.keycloak.adapters.jboss.KeycloakLoginModule" flag="required"/>
                        </authentication>
                    </security-domain>
            </security-domains>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:threads:1.1"/>
        <subsystem xmlns="urn:jboss:domain:transactions:1.5">
            <core-environment>
                <process-id>
                    <uuid/>
                </process-id>
            </core-environment>
            <recovery-environment socket-binding="txn-recovery-environment" status-socket-binding="txn-status-manager"/>
            <coordinator-environment default-timeout="300"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:web:2.2" default-virtual-server="default-host" native="false">
            <connector name="http" protocol="HTTP/1.1" scheme="http" socket-binding="http" redirect-port="443"/>
            <connector name="ajp" protocol="AJP/1.3" scheme="http" socket-binding="ajp"/>
            <virtual-server name="default-host" enable-welcome-root="true">
                <alias name="localhost"/>
                <alias name="example.com"/>
            </virtual-server>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:webservices:1.2">
            <modify-wsdl-address>true</modify-wsdl-address>
            <wsdl-host>${jboss.bind.address:127.0.0.1}</wsdl-host>
            <endpoint-config name="Standard-Endpoint-Config"/>
            <endpoint-config name="Recording-Endpoint-Config">
                <pre-handler-chain name="recording-handlers" protocol-bindings="##SOAP11_HTTP ##SOAP11_HTTP_MTOM ##SOAP12_HTTP ##SOAP12_HTTP_MTOM">
                    <handler name="RecordingHandler" class="org.jboss.ws.common.invocation.RecordingServerHandler"/>
                </pre-handler-chain>
            </endpoint-config>
            <client-config name="Standard-Client-Config"/>
        </subsystem>
        <subsystem xmlns="urn:jboss:domain:weld:1.0"/>
        <subsystem xmlns="urn:jboss:domain:keycloak:1.1">
                <realm name="intranet">
                    <auth-server-url>__KEYCLOAK_AUTH_SERVER_URL_INTRANET__</auth-server-url>
                    <ssl-required>external</ssl-required>
                    <disable-trust-manager>true</disable-trust-manager>
                </realm>
                <realm name="internet">
                    <auth-server-url>__KEYCLOAK_AUTH_SERVER_URL_INTERNET__</auth-server-url>
                    <ssl-required>external</ssl-required>
                    <disable-trust-manager>true</disable-trust-manager>
                </realm>
                <secure-deployment name="hub-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="simtr-rest-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="gerenciadorminutas-api.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <auth-server-url>__KEYCLOAK_AUTH_SERVER_URL_INTRANET__</auth-server-url>
                    <disable-trust-manager>true</disable-trust-manager>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="bndes-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="novoex-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="fec-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="construcard-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="apx-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="emp-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="rural-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="sirur-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="garantias-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="mcm-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="empresas-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ir-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ccr-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="minutaGarantias-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="mge-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ori-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="lcr-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="fec-sicdt-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="apx-api.war">
                    <realm>internet</realm>
                    <resource>cli-mob-fec</resource>
                </secure-deployment>
                <secure-deployment name="workflow-credito-pj-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="emp-api.war">
                    <realm>internet</realm>
                    <resource>cli-mob-fec</resource>
                </secure-deployment>
                <secure-deployment name="fec-api.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="bdcaixa-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="manterdocumento-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ccr-parametros-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ccr-parametros-api.war">
                    <realm>intranet</realm>
                    <resource>cli-ser-fec_api</resource>
                    <bearer-only>true</bearer-only>
                </secure-deployment>
                <secure-deployment name="sifec-cdt-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="ccr-api.war">
                    <realm>internet</realm>
                    <resource>cli-ser-fec_api</resource>
                    <bearer-only>true</bearer-only>
                </secure-deployment>
                <secure-deployment name="pen-api.war">
                    <realm>intranet</realm>
                    <resource>cli-ser-fec_api</resource>
                    <bearer-only>true</bearer-only>
                </secure-deployment>
                <secure-deployment name="hub-api.war">
                    <realm>intranet</realm>
                    <resource>cli-ser-fec_api</resource>
                    <bearer-only>true</bearer-only>
                    <auth-server-url>__KEYCLOAK_AUTH_SERVER_URL_INTRANET__</auth-server-url>
                </secure-deployment>
                <secure-deployment name="gerenciador-minutas-api.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <ssl-required>none</ssl-required>
                    <disable-trust-manager>true</disable-trust-manager>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="gerenciador-minutas-web.war">
                    <realm>intranet</realm>
                    <resource>cli-web-fec</resource>
                    <ssl-required>none</ssl-required>
                    <disable-trust-manager>true</disable-trust-manager>
                    <credential name="secret">__KEYCLOAK_CREDENTIAL_SECRET__</credential>
                </secure-deployment>
                <secure-deployment name="fgo-pronampe-api.war">
                    <realm>intranet</realm>
                    <resource>cli-ser-fec_api</resource>
                    <bearer-only>true</bearer-only>
                </secure-deployment>
            </subsystem>
    </profile>
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
        <interface name="private">
            <inet-address value="${jboss.bind.address.private:127.0.0.1}"/>
        </interface>
        <interface name="unsecure">
            <inet-address value="${jboss.bind.address.unsecure:127.0.0.1}"/>
        </interface>
    </interfaces>
    <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
        <socket-binding name="management-native" interface="management" port="${jboss.management.native.port:9999}"/>
        <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>
        <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9443}"/>
        <socket-binding name="ajp" port="8009"/>
        <socket-binding name="http" port="8080"/>
        <socket-binding name="https" port="443"/>
        <socket-binding name="jacorb" interface="unsecure" port="3528"/>
        <socket-binding name="jacorb-ssl" interface="unsecure" port="3529"/>
        <socket-binding name="jgroups-mping" port="0" multicast-address="${jboss.default.multicast.address:230.0.0.4}" multicast-port="45700"/>
        <socket-binding name="jgroups-tcp" port="7600"/>
        <socket-binding name="jgroups-tcp-fd" port="57600"/>
        <socket-binding name="jgroups-udp" port="55200" multicast-address="${jboss.default.multicast.address:230.0.0.4}" multicast-port="45688"/>
        <socket-binding name="jgroups-udp-fd" port="54200"/>
        <socket-binding name="messaging" port="5445"/>
        <socket-binding name="messaging-group" port="0" multicast-address="${jboss.messaging.group.address:231.7.7.7}" multicast-port="${jboss.messaging.group.port:9876}"/>
        <socket-binding name="messaging-throughput" port="5455"/>
                <socket-binding name="modcluster" port="0" multicast-address="${jboss.modcluster.multicast.address:224.0.1.105}" multicast-port="23364"/>
        <socket-binding name="remoting" port="4447"/>
        <socket-binding name="txn-recovery-environment" port="4712"/>
        <socket-binding name="txn-status-manager" port="4713"/>
        <outbound-socket-binding name="mail-smtp">
            <remote-destination host="__MAIL_REMOTE_HOST__" port="__MAIL_REMOTE_PORT__"/>
        </outbound-socket-binding>	    
    </socket-binding-group>
</server>
