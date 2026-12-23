-sh-4.2$ NS=siavl-des
-sh-4.2$ POD=siavl-backend-tradicional-des-2-ppbxl
-sh-4.2$
-sh-4.2$ echo "== Motivo da queda"
== Motivo da queda
-sh-4.2$ oc get pod $POD -n $NS -o jsonpath='{range .status.containerStatuses[*]}{.name}{" exit="}{.lastState.terminated.exitCode}{" motivo="}{.lastState.terminated.reason}{" inicio="}{.lastState.terminated.startedAt}{" fim="}{.lastState.terminated.finishedAt}{"\n"}{end}'
siavl-backend-tradicional-des exit=137 motivo=Error inicio=2026-12-23T19:42:34Z fim=2026-12-23T19:44:33Z
-sh-4.2$
-sh-4.2$ echo "== Eventos"
== Eventos
-sh-4.2$ oc get events -n $NS | grep $POD | tail -15
59m         Normal    AddedInterface      pod/siavl-backend-tradicional-des-2-ppbxl               Add eth0 [25.3.15.253/23] from openshift-sdn
59m         Normal    Pulled              pod/siavl-backend-tradicional-des-2-ppbxl               Container image "default-route-openshift-image-registry.apps.produtos4.caixa/openshift/secrets-agent:v23.3.2" already present on machine
59m         Normal    Created             pod/siavl-backend-tradicional-des-2-ppbxl               Created container secrets-agent-sidecar
59m         Normal    Started             pod/siavl-backend-tradicional-des-2-ppbxl               Started container secrets-agent-sidecar
49m         Normal    Pulling             pod/siavl-backend-tradicional-des-2-ppbxl               Pulling image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siavl-backend-tradicional:0.1.0.4-SNAPSHOT"
59m         Normal    Pulled              pod/siavl-backend-tradicional-des-2-ppbxl               Successfully pulled image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siavl-backend-tradicional:0.1.0.4-SNAPSHOT" in 12.74000829s (12.740014992s including waiting)
57m         Normal    Created             pod/siavl-backend-tradicional-des-2-ppbxl               Created container siavl-backend-tradicional-des
57m         Normal    Started             pod/siavl-backend-tradicional-des-2-ppbxl               Started container siavl-backend-tradicional-des
34m         Warning   Unhealthy           pod/siavl-backend-tradicional-des-2-ppbxl               Liveness probe failed: command timed out
14m         Warning   Unhealthy           pod/siavl-backend-tradicional-des-2-ppbxl               Readiness probe failed: command timed out
58m         Normal    Killing             pod/siavl-backend-tradicional-des-2-ppbxl               Container siavl-backend-tradicional-des failed liveness probe, will be restarted
57m         Normal    Pulled              pod/siavl-backend-tradicional-des-2-ppbxl               Successfully pulled image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/siavl-backend-tradicional:0.1.0.4-SNAPSHOT" in 70.539228ms (70.547298ms including waiting)
4m49s       Warning   BackOff             pod/siavl-backend-tradicional-des-2-ppbxl               Back-off restarting failed container
24m         Warning   Unhealthy           pod/siavl-backend-tradicional-des-2-ppbxl               Readiness probe errored: rpc error: code = NotFound desc = container is not created or running: checking if PID of fd3c055544878ca8f130fa580d0811efe5d68d1d05b01279e9a94845acda8bd2 is running failed: container process not found
60m         Normal    SuccessfulCreate    replicationcontroller/siavl-backend-tradicional-des-2   Created pod: siavl-backend-tradicional-des-2-ppbxl
-sh-4.2$
-sh-4.2$ echo "== JAVA_OPTIONS_APPEND"
== JAVA_OPTIONS_APPEND
-sh-4.2$ oc set env dc/siavl-backend-tradicional-des -n $NS --list | grep '^JAVA_OPTIONS_APPEND'
-sh-4.2$
-sh-4.2$ echo "== Log da ultima queda"
== Log da ultima queda
-sh-4.2$ oc logs $POD -n $NS --previous --tail=80
        at org.jboss.as.ee.component.ComponentStartService$1.run(ComponentStartService.java:54)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511) [rt.jar:1.8.0_131]
        at java.util.concurrent.FutureTask.run(FutureTask.java:266) [rt.jar:1.8.0_131]
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142) [rt.jar:1.8.0_131]
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617) [rt.jar:1.8.0_131]
        at java.lang.Thread.run(Thread.java:748) [rt.jar:1.8.0_131]
        at org.jboss.threads.JBossThread.run(JBossThread.java:320)
Caused by: java.lang.RuntimeException: Unexpected error: java.security.InvalidAlgorithmParameterException: the trustAnchors parameter must be non-empty
        at sun.security.validator.PKIXValidator.<init>(PKIXValidator.java:90) [rt.jar:1.8.0_131]
        at sun.security.validator.Validator.getInstance(Validator.java:179) [rt.jar:1.8.0_131]
        at sun.security.ssl.X509TrustManagerImpl.getValidator(X509TrustManagerImpl.java:312) [jsse.jar:1.8.0_131]
        at sun.security.ssl.X509TrustManagerImpl.checkTrustedInit(X509TrustManagerImpl.java:171) [jsse.jar:1.8.0_131]
        at sun.security.ssl.X509TrustManagerImpl.checkTrusted(X509TrustManagerImpl.java:184) [jsse.jar:1.8.0_131]
        at sun.security.ssl.X509TrustManagerImpl.checkServerTrusted(X509TrustManagerImpl.java:124) [jsse.jar:1.8.0_131]
        at sun.security.ssl.ClientHandshaker.serverCertificate(ClientHandshaker.java:1496) [jsse.jar:1.8.0_131]
        at sun.security.ssl.ClientHandshaker.processMessage(ClientHandshaker.java:216) [jsse.jar:1.8.0_131]
        at sun.security.ssl.Handshaker.processLoop(Handshaker.java:1026) [jsse.jar:1.8.0_131]
        at sun.security.ssl.Handshaker.process_record(Handshaker.java:961) [jsse.jar:1.8.0_131]
        at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:1062) [jsse.jar:1.8.0_131]
        at sun.security.ssl.SSLSocketImpl.performInitialHandshake(SSLSocketImpl.java:1375) [jsse.jar:1.8.0_131]
        at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1403) [jsse.jar:1.8.0_131]
        ... 65 more
Caused by: java.security.InvalidAlgorithmParameterException: the trustAnchors parameter must be non-empty
        at java.security.cert.PKIXParameters.setTrustAnchors(PKIXParameters.java:200) [rt.jar:1.8.0_131]
        at java.security.cert.PKIXParameters.<init>(PKIXParameters.java:120) [rt.jar:1.8.0_131]
        at java.security.cert.PKIXBuilderParameters.<init>(PKIXBuilderParameters.java:104) [rt.jar:1.8.0_131]
        at sun.security.validator.PKIXValidator.<init>(PKIXValidator.java:88) [rt.jar:1.8.0_131]
        ... 77 more

16:43:44,619 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 102) Reflections took 404 ms to scan 1 urls, producing 27 keys and 41 values
16:43:44,620 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 88) Reflections took 405 ms to scan 1 urls, producing 34 keys and 42 values
16:43:44,709 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 93) Reflections took 395 ms to scan 1 urls, producing 84 keys and 283 values
16:43:45,725 INFO  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 102) RESTEASY002225: Deploying javax.ws.rs.core.Application: class br.gov.caixa.bsb.siavl.rest.SiavlRegister$Proxy$_$$_WeldClientProxy
16:43:45,810 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 102) Reflections took 2 ms to scan 1 urls, producing 27 keys and 41 values
16:43:45,909 INFO  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 88) RESTEASY002225: Deploying javax.ws.rs.core.Application: class br.gov.caixa.bsb.siavl.rest.SiavlRegister$Proxy$_$$_WeldClientProxy
16:43:45,911 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 88) Reflections took 2 ms to scan 1 urls, producing 34 keys and 42 values
16:43:46,212 WARN  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 102) RESTEASY002155: Provider class io.swagger.jaxrs.listing.SwaggerSerializers is already registered.  2nd registration is being ignored.
16:43:46,311 WARN  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 88) RESTEASY002155: Provider class io.swagger.jaxrs.listing.SwaggerSerializers is already registered.  2nd registration is being ignored.
16:43:46,709 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 102) WFLYUT0021: Registered web context: '/siavl-api-internet' for server 'default-server'
16:43:46,709 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 88) WFLYUT0021: Registered web context: '/siavl-api' for server 'default-server'
16:43:48,812 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 93) Reflections took 101 ms to scan 1 urls, producing 84 keys and 283 values
16:43:50,252 INFO  [stdout] (elastic-apm-server-reporter) 2026-12-23 16:43:50.252 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
16:43:52,024 INFO  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 93) RESTEASY002225: Deploying javax.ws.rs.core.Application: class br.gov.caixa.bsb.siavl.rest.SiavlRegister$Proxy$_$$_WeldClientProxy
16:43:52,110 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 93) Reflections took 85 ms to scan 1 urls, producing 84 keys and 283 values
16:43:53,108 INFO  [org.reflections.Reflections] (ServerService Thread Pool -- 93) Reflections took 87 ms to scan 1 urls, producing 84 keys and 283 values
16:43:53,514 WARN  [org.jboss.resteasy.resteasy_jaxrs.i18n] (ServerService Thread Pool -- 93) RESTEASY002155: Provider class io.swagger.jaxrs.listing.SwaggerSerializers is already registered.  2nd registration is being ignored.
16:43:54,111 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 93) WFLYUT0021: Registered web context: '/siavl-web' for server 'default-server'
16:43:54,215 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 41) WFLYSRV0010: Deployed "wmq.jmsra.rar" (runtime-name : "wmq.jmsra.rar")
16:43:54,215 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 41) WFLYSRV0010: Deployed "siavl-backend-tradicional.ear" (runtime-name : "siavl-backend-tradicional.ear")
16:43:54,918 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
16:43:55,018 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
16:43:55,018 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
16:43:55,019 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: JBoss EAP 7.1.6.GA (WildFly Core 3.0.21.Final-redhat-00001) started in 78608ms - Started 1934 of 2183 services (463 services are lazy, passive or on-demand)
16:44:20,040 INFO  [stdout] (elastic-apm-server-reporter) 2026-12-23 16:44:20.040 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
-sh-4.2$
