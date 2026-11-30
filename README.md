
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# systemctl restart jboss-eap-standalone
[root@caddeapllx2898 configuration]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info"
{
    "outcome" => "success",
    "result" => [
        {
            "driver-name" => "ojdbc6",
            "deployment-name" => undefined,
            "driver-module-name" => "com.oracle.ojdbc6",
            "module-slot" => "main",
            "driver-datasource-class-name" => "",
            "driver-xa-datasource-class-name" => "oracle.jdbc.xa.client.OracleXADataSource",
            "datasource-class-info" => [{"oracle.jdbc.xa.client.OracleXADataSource" => {
                "URL" => "java.lang.String",
                "connectionCacheName" => "java.lang.String",
                "connectionCacheProperties" => "java.util.Properties",
                "connectionCachingEnabled" => "boolean",
                "connectionProperties" => "java.util.Properties",
                "dataSourceName" => "java.lang.String",
                "databaseName" => "java.lang.String",
                "description" => "java.lang.String",
                "driverType" => "java.lang.String",
                "explicitCachingEnabled" => "boolean",
                "fastConnectionFailoverEnabled" => "boolean",
                "implicitCachingEnabled" => "boolean",
                "loginTimeout" => "int",
                "maxStatements" => "int",
                "nativeXA" => "boolean",
                "networkProtocol" => "java.lang.String",
                "oNSConfiguration" => "java.lang.String",
                "password" => "java.lang.String",
                "portNumber" => "int",
                "serverName" => "java.lang.String",
                "serviceName" => "java.lang.String",
                "tNSEntryName" => "java.lang.String",
                "user" => "java.lang.String"
            }}],
            "driver-class-name" => "oracle.jdbc.OracleDriver",
            "driver-major-version" => 11,
            "driver-minor-version" => 2,
            "jdbc-compliant" => true
        },
        {
            "driver-name" => "h2",
            "deployment-name" => undefined,
            "driver-module-name" => "com.h2database.h2",
            "module-slot" => "main",
            "driver-datasource-class-name" => "",
            "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource",
            "datasource-class-info" => [{"org.h2.jdbcx.JdbcDataSource" => {
                "URL" => "java.lang.String",
                "description" => "java.lang.String",
                "loginTimeout" => "int",
                "password" => "java.lang.String",
                "url" => "java.lang.String",
                "user" => "java.lang.String"
            }}],
            "driver-class-name" => "org.h2.Driver",
            "driver-major-version" => 1,
            "driver-minor-version" => 4,
            "jdbc-compliant" => true
        }
    ]
}
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
ojdbc.jar     ojdbc.jar     false      true    FAILED
sirta-ear.ear sirta-ear.ear false      true    FAILED
wmq.jmsra.rar wmq.jmsra.rar false      true    FAILED
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
