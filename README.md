
-sh-4.1$
-sh-4.1$ ss -nt state established '( sport = :9999 )'
Recv-Q Send-Q                                                                      Local Address:Port                                                                        Peer Address:Port
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.22:56764
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.24:57899
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.23:47246
0      0                                                                            10.116.88.20:9999                                                                       10.116.96.151:48087
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.25:36794
0      0                                                                            10.116.88.20:9999                                                                       10.116.89.252:53076
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.28:41053
0      0                                                                            10.116.88.20:9999                                                                        10.116.88.29:34857
0      0                                                                            10.116.88.20:9999                                                                       10.116.94.187:52925
-sh-4.1$ cd /opt/jboss/jboss-eap/bin
-sh-4.1$ CLI="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
-sh-4.1$
-sh-4.1$ $CLI --command="ls /host"
Authenticating against security realm: ManagementRealm
Username: $CLI --command="ls /server-group"
Password:
Failed to connect to the controller: Unable to authenticate against controller at 10.116.88.20:9999: Authentication failed: the server presented no authentication mechanisms
org.jboss.as.cli.CliInitializationException: Failed to connect to the controller
        at org.jboss.as.cli.impl.CliLauncher.initCommandContext(CliLauncher.java:306)
        at org.jboss.as.cli.impl.CliLauncher.main(CliLauncher.java:271)
        at org.jboss.as.cli.CommandLineMain.main(CommandLineMain.java:45)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.jboss.modules.Module.run(Module.java:318)
        at org.jboss.modules.Main.main(Main.java:473)
Caused by: org.jboss.as.cli.CommandLineException: Unable to authenticate against controller at 10.116.88.20:9999
        at org.jboss.as.cli.impl.CommandContextImpl.tryConnection(CommandContextImpl.java:1062)
        at org.jboss.as.cli.impl.CommandContextImpl.connectController(CommandContextImpl.java:903)
        at org.jboss.as.cli.impl.CommandContextImpl.connectController(CommandContextImpl.java:879)
        at org.jboss.as.cli.impl.CliLauncher.initCommandContext(CliLauncher.java:304)
        ... 8 more
Caused by: javax.security.sasl.SaslException: Authentication failed: the server presented no authentication mechanisms
        at org.jboss.remoting3.remote.ClientConnectionOpenListener$Capabilities.handleEvent(ClientConnectionOpenListener.java:414)
        at org.jboss.remoting3.remote.ClientConnectionOpenListener$Capabilities.handleEvent(ClientConnectionOpenListener.java:244)
        at org.xnio.ChannelListeners.invokeChannelListener(ChannelListeners.java:72)
        at org.xnio.channels.TranslatingSuspendableChannel.handleReadable(TranslatingSuspendableChannel.java:189)
        at org.xnio.channels.TranslatingSuspendableChannel$1.handleEvent(TranslatingSuspendableChannel.java:103)
        at org.xnio.ChannelListeners.invokeChannelListener(ChannelListeners.java:72)
        at org.xnio.channels.TranslatingSuspendableChannel.handleReadable(TranslatingSuspendableChannel.java:189)
        at org.xnio.ssl.JsseConnectedSslStreamChannel.handleReadable(JsseConnectedSslStreamChannel.java:183)
        at org.xnio.channels.TranslatingSuspendableChannel$1.handleEvent(TranslatingSuspendableChannel.java:103)
        at org.xnio.ChannelListeners.invokeChannelListener(ChannelListeners.java:72)
        at org.xnio.nio.NioHandle.run(NioHandle.java:90)
        at org.xnio.nio.WorkerThread.run(WorkerThread.java:198)
        at ...asynchronous invocation...(Unknown Source)
        at org.jboss.remoting3.EndpointImpl.doConnect(EndpointImpl.java:293)
        at org.jboss.remoting3.EndpointImpl.doConnect(EndpointImpl.java:274)
        at org.jboss.remoting3.EndpointImpl.connect(EndpointImpl.java:386)
        at org.jboss.remoting3.EndpointImpl.connect(EndpointImpl.java:374)
        at org.jboss.as.protocol.ProtocolConnectionUtils.connect(ProtocolConnectionUtils.java:84)
        at org.jboss.as.protocol.ProtocolConnectionUtils.connectSync(ProtocolConnectionUtils.java:103)
        at org.jboss.as.protocol.ProtocolConnectionManager$EstablishingConnection.connect(ProtocolConnectionManager.java:256)
        at org.jboss.as.protocol.ProtocolConnectionManager.connect(ProtocolConnectionManager.java:70)
        at org.jboss.as.protocol.mgmt.FutureManagementChannel$Establishing.getChannel(FutureManagementChannel.java:208)
        at org.jboss.as.cli.impl.CLIModelControllerClient.getOrCreateChannel(CLIModelControllerClient.java:169)
        at org.jboss.as.cli.impl.CLIModelControllerClient$2.getChannel(CLIModelControllerClient.java:129)
        at org.jboss.as.protocol.mgmt.ManagementChannelHandler.executeRequest(ManagementChannelHandler.java:123)
        at org.jboss.as.protocol.mgmt.ManagementChannelHandler.executeRequest(ManagementChannelHandler.java:98)
        at org.jboss.as.controller.client.impl.AbstractModelControllerClient.executeRequest(AbstractModelControllerClient.java:263)
        at org.jboss.as.controller.client.impl.AbstractModelControllerClient.execute(AbstractModelControllerClient.java:168)
        at org.jboss.as.controller.client.impl.AbstractModelControllerClient.executeForResult(AbstractModelControllerClient.java:147)
        at org.jboss.as.controller.client.impl.AbstractModelControllerClient.execute(AbstractModelControllerClient.java:75)
        at org.jboss.as.cli.impl.CommandContextImpl.tryConnection(CommandContextImpl.java:1053)
        ... 11 more
-sh-4.1$
-sh-4.1$
-sh-4.1$ for h in $($CLI --command="ls /host" | tr -s ' \t' '\n'); do
>   echo "=== $h"
>   $CLI --command="/host=$h/server-config=*:read-resource(include-runtime=true)" \
>     | grep -E '"(server-config|group|status|auto-start)"'
> done > /tmp/status_domain.txt

-sh-4.1$ grep -iE "===|fec" /tmp/status_domain.txt
-sh-4.1$ ls -la /logs/jboss-eap/dc/
total 400
drwxr-xr-x 2 jboss jboss   4096 Apr 15  2026 .
drwxr-xr-x 3 jboss jboss   4096 Jun 29  2016 ..
-rw-rw-r-- 1 jboss jboss 203589 Apr 28  2026 boot.out
-rw-r--r-- 1 root  root   99219 Dec 23 20:59 console-stdout.log
-rw-rw-r-- 1 jboss jboss  89813 Dec 23 20:59 host-controller.log
-rw-rw-r-- 1 jboss jboss    209 Dec 23 11:20 process-controller.log
-sh-4.1$ grep -iE "regist|lost|disconnect|unreachable|ERROR" /logs/jboss-eap/dc/host-controller.log | tail -60
11:21:05,440 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 33) JBAS010918: Registered remote slave host "risco_sbrdeapllx093", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:07,615 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 35) JBAS010918: Registered remote slave host "azure_teste_dr_sbrdeapllx067", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:10,401 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 37) JBAS010918: Registered remote slave host "habitacao_sbrdeapllx0004", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:13,251 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 39) JBAS010918: Registered remote slave host "corporativo_sbrdeapllx0011", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:15,930 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 36) JBAS010918: Registered remote slave host "financeiro_sbrdeapllx0006", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:18,001 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 41) JBAS010918: Registered remote slave host "negocial_sbrdeapllx0003", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:20,983 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 40) JBAS010918: Registered remote slave host "corporativo_sbrdeapllx0010", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:22,923 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 43) JBAS010918: Registered remote slave host "credito_cbrdeapllx242", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:25,337 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 38) JBAS010918: Registered remote slave host "credito_sbrdeapllx0009", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:21:27,669 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 42) JBAS010918: Registered remote slave host "habitacao_sbrdeapllx0005", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
11:28:58,775 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-8) JBAS010925: Unregistered remote slave host "corporativo_sbrdeapllx0011"
11:32:53,349 ERROR [org.jboss.as.controller.management-operation] (management-handler-thread - 1) JBAS014781: Step handler org.jboss.as.domain.controller.operations.coordination.DomainSlaveHandler@5e9b99ca for operation composite at address [] failed handling operation rollback -- java.util.concurrent.CancellationException: Operation was cancelled: java.util.concurrent.CancellationException: Operation was cancelled
12:04:23,622 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-10) JBAS010925: Unregistered remote slave host "financeiro_sbrdeapllx0006"
12:05:05,403 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 163) JBAS010918: Registered remote slave host "financeiro_sbrdeapllx0006", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:00:06,450 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-12) JBAS010925: Unregistered remote slave host "azure_teste_dr_sbrdeapllx067"
20:00:07,876 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-4) JBAS010925: Unregistered remote slave host "corporativo_sbrdeapllx0010"
20:00:09,329 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-13) JBAS010925: Unregistered remote slave host "credito_cbrdeapllx242"
20:00:10,867 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-5) JBAS010925: Unregistered remote slave host "credito_sbrdeapllx0009"
20:00:12,255 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-3) JBAS010925: Unregistered remote slave host "financeiro_sbrdeapllx0006"
20:00:13,930 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-7) JBAS010925: Unregistered remote slave host "habitacao_sbrdeapllx0004"
20:00:15,110 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-16) JBAS010925: Unregistered remote slave host "habitacao_sbrdeapllx0005"
20:00:15,947 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 326) JBAS010918: Registered remote slave host "financeiro_sbrdeapllx0006", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:00:16,576 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-10) JBAS010925: Unregistered remote slave host "negocial_sbrdeapllx0003"
20:00:18,043 INFO  [org.jboss.as.domain] (Remoting "sbrdeapllx0001.extra.caixa.gov.br:MANAGEMENT" task-2) JBAS010925: Unregistered remote slave host "risco_sbrdeapllx093"
20:03:21,553 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 328) JBAS010918: Registered remote slave host "credito_cbrdeapllx242", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:05:25,642 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 329) JBAS010918: Registered remote slave host "risco_sbrdeapllx093", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:05:42,730 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 330) JBAS010918: Registered remote slave host "negocial_sbrdeapllx0003", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:05:46,919 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 330) JBAS010918: Registered remote slave host "habitacao_sbrdeapllx0005", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:06:57,220 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 331) JBAS010918: Registered remote slave host "corporativo_sbrdeapllx0010", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:09:22,734 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 332) JBAS010918: Registered remote slave host "habitacao_sbrdeapllx0004", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:29:02,715 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 335) JBAS010918: Registered remote slave host "credito_sbrdeapllx0009", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
20:45:07,155 INFO  [org.jboss.as.domain] (Host Controller Service Threads - 336) JBAS010918: Registered remote slave host "azure_teste_dr_sbrdeapllx067", JBoss EAP 6.4.24.GA (AS 7.5.24.Final-redhat-00001)
-sh-4.1$
