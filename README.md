root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/core-service=management:read-boot-errors"
{
    "outcome" => "success",
    "result" => [
        {
            "failed-operation" => {
                "operation" => "add",
                "address" => [("subsystem" => "modcluster")]
            },
            "failure-description" => "WFLYMODCLS0014: São necessários um host e uma porta válidos no formulário host:port,  não é válido"
        },
        {
            "failed-operation" => {
                "operation" => "add",
                "address" => [
                    ("subsystem" => "messaging-activemq"),
                    ("server" => "default")
                ]
            },
            "failure-description" => "WFLYCTL0211: Não foi possível resolver a expressão '${env.SIRTA_ARTEMIS_CLUSTER_PASSWORD}'"
        },
        {
            "failed-operation" => {
                "operation" => "add",
                "address" => [
                    ("subsystem" => "undertow"),
                    ("server" => "default-server"),
                    ("https-listener" => "https")
                ]
            },
            "failure-description" => "{\"WFLYCTL0080: Falha de serviços\" => {\"org.wildfly.undertow.listener.https\" => \"Failed to start service
    Caused by: java.lang.IllegalStateException: WFLYUT0079: Nenhum Contexto SSL disponível a partir do domínio de segurança 'ApplicationRealm'. Ou o domínio não está configurado para SSL, ou o servidor foi recarregado depois que a configuração SSL foi adicionada.\"}}",
            "failed-services" => {"org.wildfly.undertow.listener.https" => "Failed to start service
    Caused by: java.lang.IllegalStateException: WFLYUT0079: Nenhum Contexto SSL disponível a partir do domínio de segurança 'ApplicationRealm'. Ou o domínio não está configurado para SSL, ou o servidor foi recarregado depois que a configuração SSL foi adicionada."}
        }
    ]
}
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/
404
[root@caddeapllx2898 configuration]#
