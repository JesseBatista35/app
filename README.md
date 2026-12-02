package br.gov.caixa.sipcs.mq.config;

import jakarta.enterprise.context.ApplicationScoped;

import javax.net.ssl.KeyManagerFactory;
import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManagerFactory;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.KeyStore;
import java.security.PrivateKey;
import java.security.cert.X509Certificate;
import java.util.Arrays;
import java.util.Enumeration;
import java.util.logging.Level;
import java.util.logging.Logger;

@ApplicationScoped
public class MqSslContextFactory {

    private static final Logger log =
            Logger.getLogger(MqSslContextFactory.class.getName());

    public SSLContext create(JmsProperties properties) {
        char[] keyStorePassword =
                properties.sslKeyStorePassword().toCharArray();

        char[] trustStorePassword =
                properties.sslTrustStorePassword().toCharArray();

        try {
            KeyStore clientKeyStore = loadKeyStore(
                    properties.sslKeyStoreType(),
                    properties.sslKeyStore(),
                    keyStorePassword
            );

            validarCertificadoCliente(
                    clientKeyStore,
                    keyStorePassword
            );

            KeyStore trustStore = loadKeyStore(
                    properties.sslTrustStoreType(),
                    properties.sslTrustStore(),
                    trustStorePassword
            );

            KeyManagerFactory keyManagerFactory =
                    KeyManagerFactory.getInstance(
                            KeyManagerFactory.getDefaultAlgorithm()
                    );

            keyManagerFactory.init(
                    clientKeyStore,
                    keyStorePassword
            );

            TrustManagerFactory trustManagerFactory =
                    TrustManagerFactory.getInstance(
                            TrustManagerFactory.getDefaultAlgorithm()
                    );

            trustManagerFactory.init(trustStore);

            SSLContext sslContext = SSLContext.getInstance("TLS");

            sslContext.init(
                    keyManagerFactory.getKeyManagers(),
                    trustManagerFactory.getTrustManagers(),
                    null
            );

            log.info(
                    "[MQ-SIPCS-AUDI][TLS] SSLContext exclusivo criado com sucesso"
            );

            return sslContext;

        } catch (Exception e) {
            throw new IllegalStateException(
                    "Falha ao criar SSLContext exclusivo do IBM MQ",
                    e
            );
        } finally {
            Arrays.fill(keyStorePassword, '\0');
            Arrays.fill(trustStorePassword, '\0');
        }
    }

    private KeyStore loadKeyStore(
            String type,
            String file,
            char[] password
    ) throws Exception {

        Path path = Path.of(file);

        if (!Files.isRegularFile(path)) {
            throw new IllegalStateException(
                    "Arquivo TLS não encontrado: " + path
            );
        }

        if (!Files.isReadable(path)) {
            throw new IllegalStateException(
                    "Arquivo TLS sem permissão de leitura: " + path
            );
        }

        KeyStore keyStore = KeyStore.getInstance(type);

        try (InputStream inputStream = Files.newInputStream(path)) {
            keyStore.load(inputStream, password);
        }

        return keyStore;
    }

    private void validarCertificadoCliente(
            KeyStore keyStore,
            char[] password
    ) throws Exception {

        boolean privateKeyFound = false;

        Enumeration<String> aliases = keyStore.aliases();

        while (aliases.hasMoreElements()) {
            String alias = aliases.nextElement();

            if (!keyStore.isKeyEntry(alias)) {
                continue;
            }

            if (!(keyStore.getKey(alias, password) instanceof PrivateKey)) {
                continue;
            }

            privateKeyFound = true;

            X509Certificate certificate =
                    (X509Certificate) keyStore.getCertificate(alias);

            certificate.checkValidity();


        log.log(
        Level.FINE,
        "[MQ-SIPCS-AUDI][TLS] Certificado cliente carregado. Alias={0}, Subject={1}, Issuer={2}, Validade={3}",
        new Object[]{
                alias,
                certificate.getSubjectX500Principal(),
                certificate.getIssuerX500Principal(),
                certificate.getNotAfter()
        }
);

        }

        if (!privateKeyFound) {
            throw new IllegalStateException(
                    "O PKCS12 não possui uma PrivateKeyEntry utilizável"
            );
        }
    }
}



package br.gov.caixa.sipcs.mq.config;
import io.quarkus.runtime.annotations.StaticInitSafe;
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithName;

@StaticInitSafe
@ConfigMapping(prefix = "config-sipcs")
public interface JmsProperties {

    @WithName("mq-host")
    String host();

    @WithName("mq-port")
    Integer port();

    @WithName("mq-qmgr")
    String qManager();

    @WithName("mq-channel")
    String channel();

    @WithName("mq-user")
    String username();

//    @WithName("mq-password")
//    String password();

    @WithName("mq-auditoria")
    String filaAuditoria();

    @WithName("mq-pool-max-conexao")
    Integer maximoConexoes ();

    @WithName("mq-pool-max-sessao-conexao")
    Integer maximoSessoesPorConexao();

    @WithName("ssl-cipher-suite")
    String sslCipherSuite();

    @WithName("ssl-key-store")
    String sslKeyStore();

    @WithName("ssl-key-store-password")
    String sslKeyStorePassword();

    @WithName("ssl-key-store-type")
    String sslKeyStoreType();

    @WithName("ssl-trust-store")
    String sslTrustStore();

    @WithName("ssl-trust-store-password")
    String sslTrustStorePassword();

    @WithName("ssl-trust-store-type")
    String sslTrustStoreType();

}


package br.gov.caixa.sipcs.mq.config;



import com.ibm.msg.client.jakarta.jms.JmsConnectionFactory;
import com.ibm.msg.client.jakarta.jms.JmsConstants;
import com.ibm.msg.client.jakarta.jms.JmsFactoryFactory;
import com.ibm.msg.client.jakarta.wmq.WMQConstants;
import com.ibm.msg.client.jakarta.wmq.common.CommonConstants;
import io.quarkus.arc.DefaultBean;
import io.smallrye.config.ConfigMapping;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Inject;
import jakarta.inject.Named;
import jakarta.jms.ConnectionFactory;
import org.messaginghub.pooled.jms.JmsPoolConnectionFactory;
import javax.net.ssl.SSLContext;


import java.util.logging.Logger;

@ApplicationScoped
@DefaultBean
public class ConnectionFactoryQueen {

    static final java.util.logging.Logger log = Logger.getLogger(ConnectionFactoryQueen.class.toString());

    @Inject
    @ConfigMapping(prefix = "config-sipcs")
    JmsProperties properties;

    @Inject
    MqSslContextFactory mqSslContextFactory;

    @Produces
    @Named("AuditoriaProduzConnectionFactory")
    ConnectionFactory factory() {
        try {
            log.fine("[MQ-SIPCS-AUDI][INFO] INICIANDO A CONFIGURACAO DA CONNECTIONFACTORY..");

            JmsFactoryFactory ff = JmsFactoryFactory.getInstance(JmsConstants.JAKARTA_WMQ_PROVIDER);
            JmsConnectionFactory factory = ff.createConnectionFactory("AuditoriaProduzConnectionFactory");

            factory.setIntProperty(CommonConstants.WMQ_CONNECTION_MODE, CommonConstants.WMQ_CM_CLIENT);
            factory.setStringProperty(CommonConstants.WMQ_HOST_NAME,  properties.host());
            factory.setIntProperty(CommonConstants.WMQ_PORT, properties.port());
            factory.setStringProperty(CommonConstants.WMQ_CHANNEL, properties.channel());
            factory.setStringProperty(CommonConstants.WMQ_QUEUE_MANAGER, properties.qManager());
            factory.setStringProperty(WMQConstants.USERID, properties.username());
            factory.setIntProperty(WMQConstants.WMQ_READ_AHEAD_ALLOWED, WMQConstants.WMQ_READ_AHEAD_ALLOWED_ENABLED);
            factory.setStringProperty(WMQConstants.WMQ_SSL_CIPHER_SUITE,properties.sslCipherSuite());

            SSLContext sslContext = mqSslContextFactory.create(properties);
            factory.setObjectProperty(
                    WMQConstants.WMQ_SSL_SOCKET_FACTORY,
                    sslContext.getSocketFactory()
            );

            JmsPoolConnectionFactory pool = new JmsPoolConnectionFactory();
            pool.setMaxConnections(properties.maximoConexoes());
            pool.setMaxSessionsPerConnection(properties.maximoSessoesPorConexao());
            pool.setConnectionFactory(factory);

            log.fine("[MQ-SIPCS-AUDI][INFO] FINALIZANDO A CONFIGURACAO DA CONNECTIONFACTORY");

            return pool;
        } catch (Exception e) {
            log.severe(
                    "[MQ-SIPCS-AUDI][INFO] ERRO DURANTE A CONFIGURACAO DA CONNECTIONFACTORY" + e.getMessage());
            throw new RuntimeException(e);
        }
    }
}
