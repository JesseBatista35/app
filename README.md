package br.gov.caixa.sipcs.mq.config;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithName;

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
