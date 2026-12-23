
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -i -n siavl-des siavl-backend-des-86-b6w5b -- sh <<'EOF'
> echo "== Arquivos"
> grep -rlisE 'rocketchat|sicpu|client.?secret|<datasource ' "$JBOSS_HOME" --include=*.xml --include=*.properties --include=*.conf --include=*.cli
> echo "== Propriedades no XML"
> grep -rhosE '<property name="[^"]+"' "$JBOSS_HOME/standalone/configuration" --include=*.xml | sort -u | grep -iE 'siavl|sicpu|rocket|secret|senha|pass|chave'
> echo "== Propriedades via -D"
> for f in /proc/[0-9]*/cmdline; do tr '\0' '\n' < $f 2>/dev/null; done | grep '^-D' | cut -d= -f1 | sort -u
> EOF
== Arquivos
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/appclient/appclient.xml
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/domain/domain.xml
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/standalone/standalone-full-ha.xml
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/standalone/standalone-full.xml
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/standalone/standalone-ha.xml
/opt/jboss/.installation/patches/eap-716-jbeap-16502/configuration/standalone/standalone.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/appclient/appclient.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/domain/domain.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/standalone/standalone-full-ha.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/standalone/standalone-full.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/standalone/standalone-ha.xml
/opt/jboss/.installation/patches/jboss-eap-7.1.6.CP/configuration/standalone/standalone.xml
/opt/jboss/appclient/configuration/appclient.xml
/opt/jboss/docs/examples/configs/domain-ec2.xml
/opt/jboss/docs/examples/configs/standalone-activemq-colocated.xml
/opt/jboss/docs/examples/configs/standalone-azure-full-ha.xml
/opt/jboss/docs/examples/configs/standalone-azure-ha.xml
/opt/jboss/docs/examples/configs/standalone-ec2-full-ha.xml
/opt/jboss/docs/examples/configs/standalone-ec2-ha.xml
/opt/jboss/docs/examples/configs/standalone-genericjms.xml
/opt/jboss/docs/examples/configs/standalone-gossip-full-ha.xml
/opt/jboss/docs/examples/configs/standalone-gossip-ha.xml
/opt/jboss/docs/examples/configs/standalone-jts.xml
/opt/jboss/docs/examples/configs/standalone-picketlink.xml
/opt/jboss/docs/examples/configs/standalone-rts.xml
/opt/jboss/docs/examples/configs/standalone-xts.xml
/opt/jboss/standalone/configuration/standalone-full-ha.xml
/opt/jboss/standalone/configuration/standalone-full.xml
/opt/jboss/standalone/configuration/standalone-ha.xml
/opt/jboss/standalone/configuration/standalone.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.boot.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.initial.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.last.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml
/opt/jboss/standalone/configuration/standalone-okd.xml
== Propriedades no XML
<property name="SIAVL.REQ.FILA_CHAT"
<property name="SIAVL.RSP.FILA_CHAT"
<property name="SIAVL_API_KEY"
<property name="SIAVL_ARQUIVOS_WHATSAPP"
<property name="SIAVL_CODIGO_CANAL_SIROT"
<property name="SIAVL_CODIGO_DESBLOQUEIO_DOCUMENTO_SIGMS"
<property name="SIAVL_CODIGO_PROTOCOLO_SIGMS"
<property name="SIAVL_CODIGO_PROTOCOLO_SIGMS_SEM_CONTATO"
<property name="SIAVL_CODIGO_TRANSACAO_ATIVACAO_SIGMS"
<property name="SIAVL_CODIGO_TRANSACAO_MANUTENCAO_SIGMS"
<property name="SIAVL_EMAIL_HOST_IMAP"
<property name="SIAVL_EMAIL_HOST_SMTP"
<property name="SIAVL_EMAIL_PORTA_IMAP"
<property name="SIAVL_EMAIL_PORTA_SMTP"
<property name="SIAVL_EMAIL_USUARIO_SERVICO_AGD"
<property name="SIAVL_FILE_SYSTEM_BASE_PATH"
<property name="SIAVL_JAVAX_NET_SSL_TRUSTSTORETYPE"
<property name="SIAVL_MDB_MQ_CHANNEL"
<property name="SIAVL_MDB_MQ_DESTINATION"
<property name="SIAVL_MDB_MQ_HOSTNAME"
<property name="SIAVL_MDB_MQ_PASSWORD"
<property name="SIAVL_MDB_MQ_PORT"
<property name="SIAVL_MDB_MQ_QUEUEMANAGER"
<property name="SIAVL_MDB_MQ_TRANSPORTTYPE"
<property name="SIAVL_MDB_MQ_USERNAME"
<property name="SIAVL_MOBILEFIRST_RUNTIME"
<property name="SIAVL_MOBILEFIRST_URL_ENDPOINT"
<property name="SIAVL_MOBILEFIRST_URL_SERVIDOR"
<property name="SIAVL_NUMERO_SERVICO_SIIPC"
<property name="SIAVL_SICPU_APP_CHAVE_SISTEMA"
<property name="SIAVL_SICPU_IMAGE_URL"
<property name="SIAVL_SICPU_URL_ENDPOINT"
<property name="SIAVL_SICPU_USUARIO_SERVICO"
<property name="SIAVL_SICPU_USUARIO_SERVICO_PASSWORD"
<property name="SIAVL_SIECM_LOCAL_ARMAZENAMENTO"
<property name="SIAVL_SIECM_SSO_CLIENT_ID"
<property name="SIAVL_SIECM_SSO_CLIENT_SECRET"
<property name="SIAVL_SIECM_URL"
<property name="SIAVL_SIRAN_SOAP_URL"
<property name="SIAVL_SISTEMA_INTEGRACAO_SIBAR"
<property name="SIAVL_SKYPE_URL_ENDPOINT"
<property name="SIAVL_URL_API_CAIXA"
<property name="SIAVL_URL_GRAVADOR_TECNET"
<property name="SIAVL_URL_SIFWC_VERIFICACAO_CADES"
<property name="SIAVL_URL_SSO_INTERNET"
<property name="SIAVL_URL_SSO_INTRANET"
<property name="SIAVL_USUARIO_SERVICO_SIBAR"
== Propriedades via -D
-D[Standalone]
-Delastic.apm.application_packages
-Delastic.apm.config_file
-Delastic.apm.environment
-Delastic.apm.global_labels
-Delastic.apm.server_urls
-Delastic.apm.service_name
-Djava.awt.headless
-Djava.net.preferIPv4Stack
-Djava.util.logging.manager
-Djavax.net.ssl.trustStore
-Djavax.net.ssl.trustStorePassword
-Djboss.home.dir
-Djboss.modules.policy-permissions
-Djboss.modules.system.pkgs
-Djboss.server.base.dir
-Dlogging.configuration
-Dorg.jboss.boot.log.file
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -i -n siavl-des siavl-backend-des-86-b6w5b -- sh <<'EOF'
> grep -rnisE 'client.?secret|rocketchat.{0,5}pass|sicpu.{0,30}(pass|chave)|email.{0,10}senha|<user-name>|<password>|password=' "$JBOSS_HOME/standalone/configuration" --include=*.xml --include=*.properties
> EOF
/opt/jboss/standalone/configuration/standalone-full-ha.xml:54:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone-full-ha.xml:146:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone-full-ha.xml:147:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone-full-ha.xml:448:                <cluster password="${jboss.messaging.cluster.password:CHANGE ME!!}"/>
/opt/jboss/standalone/configuration/standalone-full.xml:51:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone-full.xml:150:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone-full.xml:151:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone-ha.xml:51:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone-ha.xml:150:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone-ha.xml:151:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone-load-balancer.xml:23:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone.xml:49:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone.xml:148:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone.xml:149:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.boot.xml:49:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.boot.xml:148:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.boot.xml:149:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.initial.xml:48:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.initial.xml:147:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.initial.xml:148:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.last.xml:49:                        <keystore path="application.keystore" relative-to="jboss.server.config.dir" keystore-password="password" alias="server" key-password="password" generate-self-signed-certificate-host="localhost"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.last.xml:148:                        <user-name>sa</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone.last.xml:149:                        <password>sa</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml:62:        <property name="SIAVL_SICPU_USUARIO_SERVICO_PASSWORD" value="7c4a8d09ca3762af61e59520943dc26494f8941b"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml:63:        <property name="SIAVL_SICPU_APP_CHAVE_SISTEMA" value="fb9d37aa560e5641f14dc959aa53e0c40b7b65c6"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml:67:        <property name="SIAVL_SIECM_SSO_CLIENT_SECRET" value="04908642-8015-422f-af4c-bc9269464913"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml:230:                        <user-name>SAVLSD01</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.initial.xml:231:                        <password>SAV2017D04</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml:62:        <property name="SIAVL_SICPU_USUARIO_SERVICO_PASSWORD" value="7c4a8d09ca3762af61e59520943dc26494f8941b"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml:63:        <property name="SIAVL_SICPU_APP_CHAVE_SISTEMA" value="fb9d37aa560e5641f14dc959aa53e0c40b7b65c6"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml:67:        <property name="SIAVL_SIECM_SSO_CLIENT_SECRET" value="04908642-8015-422f-af4c-bc9269464913"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml:230:                        <user-name>SAVLSD01</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.last.xml:231:                        <password>SAV2017D04</password>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml:62:        <property name="SIAVL_SICPU_USUARIO_SERVICO_PASSWORD" value="7c4a8d09ca3762af61e59520943dc26494f8941b"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml:63:        <property name="SIAVL_SICPU_APP_CHAVE_SISTEMA" value="fb9d37aa560e5641f14dc959aa53e0c40b7b65c6"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml:67:        <property name="SIAVL_SIECM_SSO_CLIENT_SECRET" value="04908642-8015-422f-af4c-bc9269464913"/>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml:230:                        <user-name>SAVLSD01</user-name>
/opt/jboss/standalone/configuration/standalone_xml_history/standalone-okd.boot.xml:231:                        <password>SAV2017D04</password>
/opt/jboss/standalone/configuration/standalone-okd.xml:62:        <property name="SIAVL_SICPU_USUARIO_SERVICO_PASSWORD" value="7c4a8d09ca3762af61e59520943dc26494f8941b"/>
/opt/jboss/standalone/configuration/standalone-okd.xml:63:        <property name="SIAVL_SICPU_APP_CHAVE_SISTEMA" value="fb9d37aa560e5641f14dc959aa53e0c40b7b65c6"/>
/opt/jboss/standalone/configuration/standalone-okd.xml:67:        <property name="SIAVL_SIECM_SSO_CLIENT_SECRET" value="04908642-8015-422f-af4c-bc9269464913"/>
/opt/jboss/standalone/configuration/standalone-okd.xml:230:                        <user-name>SAVLSD01</user-name>
/opt/jboss/standalone/configuration/standalone-okd.xml:231:                        <password>SAV2017D04</password>
-sh-4.2$
