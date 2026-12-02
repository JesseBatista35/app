package br.gov.caixa.sipcs.mq.config;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.mockito.Mockito.when;

import java.lang.reflect.Method;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import io.quarkus.runtime.annotations.StaticInitSafe;
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithName;

@ExtendWith(MockitoExtension.class)
class JmsPropertiesTest {

        private static final String CHANGE_IT = "changeit";
        private static final String SIPCS_SVRCONN = "SIPCS.SVRCONN";
        private static final String QM_SIPCS = "QM.SIPCS";
        private static final String SIPCS_USER = "sipcs-user";
        private static final String PKCS12 = "PKCS12";

    @Mock
    JmsProperties properties;

    @Test
    void deveRetornarTodasAsConfiguracoes() {
        when(properties.host()).thenReturn("mq-host.example");
        when(properties.port()).thenReturn(1414);
        when(properties.qManager()).thenReturn(QM_SIPCS);
        when(properties.channel()).thenReturn(SIPCS_SVRCONN);
        when(properties.username()).thenReturn(SIPCS_USER);
        when(properties.filaAuditoria()).thenReturn("SIPCS.AUDITORIA");
        when(properties.maximoConexoes()).thenReturn(10);
        when(properties.maximoSessoesPorConexao()).thenReturn(5);
        when(properties.sslCipherSuite())
                .thenReturn("TLS_AES_256_GCM_SHA384");
        when(properties.sslKeyStore())
                .thenReturn("/certificados/sipcs-keystore.p12");
        when(properties.sslKeyStorePassword()).thenReturn(CHANGE_IT);
        when(properties.sslKeyStoreType()).thenReturn(PKCS12);
        when(properties.sslTrustStore())
                .thenReturn("/certificados/sipcs-truststore.jks");
        when(properties.sslTrustStorePassword()).thenReturn(CHANGE_IT);
        when(properties.sslTrustStoreType()).thenReturn("JKS");

        assertEquals("mq-host.example", properties.host());
        assertEquals(1414, properties.port());
        assertEquals(QM_SIPCS, properties.qManager());
        assertEquals(SIPCS_SVRCONN, properties.channel());
        assertEquals(SIPCS_USER, properties.username());
        assertEquals("SIPCS.AUDITORIA", properties.filaAuditoria());
        assertEquals(10, properties.maximoConexoes());
        assertEquals(5, properties.maximoSessoesPorConexao());
        assertEquals(
                "TLS_AES_256_GCM_SHA384",
                properties.sslCipherSuite()
        );
        assertEquals(
                "/certificados/sipcs-keystore.p12",
                properties.sslKeyStore()
        );
        assertEquals(
                CHANGE_IT,
                properties.sslKeyStorePassword()
        );
        assertEquals(PKCS12, properties.sslKeyStoreType());
        assertEquals(
                "/certificados/sipcs-truststore.jks",
                properties.sslTrustStore()
        );
        assertEquals(
                CHANGE_IT,
                properties.sslTrustStorePassword()
        );
        assertEquals("JKS", properties.sslTrustStoreType());
    }

    @Test
    void devePossuirMapeamentoDeConfiguracaoCorreto() {
        ConfigMapping configMapping =
                JmsProperties.class.getAnnotation(ConfigMapping.class);

        StaticInitSafe staticInitSafe =
                JmsProperties.class.getAnnotation(StaticInitSafe.class);

        assertNotNull(configMapping);
        assertEquals("config-sipcs", configMapping.prefix());

        // JmsProperties NAO pode ser @StaticInitSafe: a senha do keystore vem do
        // cofre BeyondTrust (smallrye-config-source-file-system), que so fica
        // disponivel no runtime init. Com @StaticInitSafe o Quarkus tenta resolver
        // ${SIPCS_KEYSTORE_ESTEIRA_MQ} no static init e falha com SRCFG00011.
        assertNull(
                staticInitSafe,
                "JmsProperties nao deve ser @StaticInitSafe (secrets do cofre so existem no runtime init)"
        );
    }

    @Test
    void deveMapearTodosOsMetodosParaAsPropriedadesEsperadas()
            throws Exception {

        assertWithName("host", "mq-host");
        assertWithName("port", "mq-port");
        assertWithName("qManager", "mq-qmgr");
        assertWithName("channel", "mq-channel");
        assertWithName("username", "mq-user");
        assertWithName("filaAuditoria", "mq-auditoria");
        assertWithName(
                "maximoConexoes",
                "mq-pool-max-conexao"
        );
        assertWithName(
                "maximoSessoesPorConexao",
                "mq-pool-max-sessao-conexao"
        );
        assertWithName(
                "sslCipherSuite",
                "ssl-cipher-suite"
        );
        assertWithName(
                "sslKeyStore",
                "ssl-key-store"
        );
        assertWithName(
                "sslKeyStorePassword",
                "ssl-key-store-password"
        );
        assertWithName(
                "sslKeyStoreType",
                "ssl-key-store-type"
        );
        assertWithName(
                "sslTrustStore",
                "ssl-trust-store"
        );
        assertWithName(
                "sslTrustStorePassword",
                "ssl-trust-store-password"
        );
        assertWithName(
                "sslTrustStoreType",
                "ssl-trust-store-type"
        );
    }

    private void assertWithName(
            String methodName,
            String expectedPropertyName
    ) throws Exception {

        Method method =
                JmsProperties.class.getMethod(methodName);

        WithName withName =
                method.getAnnotation(WithName.class);

        assertNotNull(
                withName,
                "O método " + methodName + " deve possuir @WithName"
        );

        assertEquals(
                expectedPropertyName,
                withName.value()
        );
    }
}
