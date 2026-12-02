Boa tarde Jesse, tudo bem?
 
Estou em sala com uns colegas do SIPCS, e estão usando BeyondTrust no módulo SIPCS-auditoria-produz em DES
 
No cofre a credencial é lida, mas por algum motivo na esteira está dando problema com a variável _ENV.SIPCS_KEYSTORE_MQ_PASSWORD
 
Você conseguiria ajudar?



 

 2026-12-02T18:31:05.2384245Z ##[section]Starting: Logs da Aplicação
2026-12-02T18:31:05.2387253Z ==============================================================================
2026-12-02T18:31:05.2387358Z Task         : Bash
2026-12-02T18:31:05.2387402Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T18:31:05.2387474Z Version      : 3.227.0
2026-12-02T18:31:05.2387517Z Author       : Microsoft Corporation
2026-12-02T18:31:05.2387569Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T18:31:05.2387651Z ==============================================================================
2026-12-02T18:31:05.3675169Z Generating script.
2026-12-02T18:31:05.3688272Z ========================== Starting Command Output ===========================
2026-12-02T18:31:05.3696779Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/12f210aa-0b97-430b-9425-0db89163d533.sh
2026-12-02T18:31:05.3753295Z + shopt -s expand_aliases
2026-12-02T18:31:05.3753706Z + [[ -n okd4_nprd ]]
2026-12-02T18:31:05.3754345Z + [[ okd4_nprd =~ ocp ]]
2026-12-02T18:31:05.3754679Z + [[ -n okd4_nprd ]]
2026-12-02T18:31:05.3754791Z + [[ okd4_nprd =~ (okd4|openshift|apl4) ]]
2026-12-02T18:31:05.3755073Z + app=sipcs-auditoria-produz-des
2026-12-02T18:31:05.3755189Z + oc version
2026-12-02T18:31:05.4361896Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-02T18:31:05.4362129Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-02T18:31:05.4362327Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-02T18:31:05.4389005Z ++ oc get pod -l name=sipcs-auditoria-produz-des -n sipcs-des -o 'jsonpath={range .items[*]}{.metadata.name}{"\n"}' --sort-by=.metadata.creationTimestamp
2026-12-02T18:31:05.4389696Z ++ tac
2026-12-02T18:31:05.4391232Z ++ grep -v '^$'
2026-12-02T18:31:05.4392540Z ++ head -n1
2026-12-02T18:31:05.5248543Z + last_pod=sipcs-auditoria-produz-des-66-4g4v8
2026-12-02T18:31:05.5248867Z + echo 'Logs do POD: sipcs-auditoria-produz-des-66-4g4v8'
2026-12-02T18:31:05.5250241Z + oc logs sipcs-auditoria-produz-des-66-4g4v8 -c sipcs-auditoria-produz-des -n sipcs-des
2026-12-02T18:31:05.5250763Z Logs do POD: sipcs-auditoria-produz-des-66-4g4v8
2026-12-02T18:31:05.6158706Z exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.1.jar -Dcom.ibm.mq.cfg.TCP.Connect_Timeout=2 -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
2026-12-02T18:31:05.6159527Z OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-12-02T18:31:05.6161445Z 2026-12-02 15:30:20.280-03:00 WARN  c.a.c.h.netty.implementation.Utility - The following Netty dependencies have versions that do not match the versions specified in the azure-core-http-netty pom.xml file. This may result in unexpected behavior. If your application runs without issue this message can be ignored, otherwise please update the Netty dependencies to match the versions specified in the pom.xml file. Versions found in runtime: 'io.netty:netty-common' version not found (expected: 4.1.101.Final),'io.netty:netty-handler' version not found (expected: 4.1.101.Final),'io.netty:netty-handler-proxy' version not found (expected: 4.1.101.Final),'io.netty:netty-buffer' version not found (expected: 4.1.101.Final),'io.netty:netty-codec' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http2' version not found (expected: 4.1.101.Final)
2026-12-02T18:31:05.6162518Z 2026-12-02 15:30:23.360-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.5.1 started successfully (PID 8, JVM running for 4.956 s)
2026-12-02T18:31:05.6162889Z 2026-12-02 15:30:23.362-03:00 INFO  c.m.applicationinsights.agent - Java version: 17.0.7, vendor: Red Hat, Inc., home: /usr/lib/jvm/java-17-openjdk-17.0.7.0.7-3.el8.x86_64
2026-12-02T18:31:05.6163137Z  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
2026-12-02T18:31:05.6163755Z  |S|I|P|C|S|-|A|U|D|I|T|O|R|I|A|-|P|R|O|D|U|Z|
2026-12-02T18:31:05.6163928Z  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
2026-12-02T18:31:05.6164059Z                Powered by Quarkus 3.2.10.Final
2026-12-02T18:31:05.6164373Z 2026-12-02 15:30:24,663 DEBUG [org.jbo.logging] (main) Logging Provider: org.jboss.logging.JBossLogManagerProvider
2026-12-02T18:31:05.6164670Z 2026-12-02 15:30:25,849 DEBUG [io.net.uti.int.log.InternalLoggerFactory] (main) Using SLF4J as the default logging framework
2026-12-02T18:31:05.6165028Z 2026-12-02 15:30:25,850 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.initialSize: 1024
2026-12-02T18:31:05.6165351Z 2026-12-02 15:30:25,850 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.maxSize: 4096
2026-12-02T18:31:05.6165671Z 2026-12-02 15:30:25,879 DEBUG [io.qua.arc.impl] (main) ArC DI container initialized [beans=117, observers=9]
2026-12-02T18:31:05.6166033Z 2026-12-02 15:30:26,054 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02T18:31:05.6166366Z 2026-12-02 15:30:26,270 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02T18:31:05.6166738Z 2026-12-02 15:30:26,283 DEBUG [io.qua.arc.impl] (main) Loaded 109 removed beans lazily
2026-12-02T18:31:05.6167019Z 2026-12-02 15:30:26,286 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02T18:31:05.6167385Z 2026-12-02 15:30:26,287 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReactiveStreamProvider()
2026-12-02T18:31:05.6167746Z 2026-12-02 15:30:26,288 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02T18:31:05.6168061Z 2026-12-02 15:30:26,288 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02T18:31:05.6168426Z 2026-12-02 15:30:26,290 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02T18:31:05.6168770Z 2026-12-02 15:30:26,381 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02T18:31:05.6169107Z 2026-12-02 15:30:26,383 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ServerContentEncodingAnnotationFeature()
2026-12-02T18:31:05.6169447Z 2026-12-02 15:30:26,385 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.JsonProcessingExceptionMapper()
2026-12-02T18:31:05.6169772Z 2026-12-02 15:30:26,385 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.CompletionStageProvider()
2026-12-02T18:31:05.6170185Z 2026-12-02 15:30:26,386 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02T18:31:05.6170545Z 2026-12-02 15:30:26,386 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationCompletionExceptionMapper()
2026-12-02T18:31:05.6170880Z 2026-12-02 15:30:26,452 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6171210Z 2026-12-02 15:30:26,457 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6171538Z 2026-12-02 15:30:26,458 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6171946Z 2026-12-02 15:30:26,458 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6172324Z 2026-12-02 15:30:26,459 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6172650Z 2026-12-02 15:30:26,460 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6172974Z 2026-12-02 15:30:26,460 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6173297Z 2026-12-02 15:30:26,461 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6173602Z 2026-12-02 15:30:26,461 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02T18:31:05.6173904Z 2026-12-02 15:30:26,462 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02T18:31:05.6174207Z 2026-12-02 15:30:26,463 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02T18:31:05.6174625Z 2026-12-02 15:30:26,463 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02T18:31:05.6174958Z 2026-12-02 15:30:26,464 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6175260Z 2026-12-02 15:30:26,465 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6175555Z 2026-12-02 15:30:26,465 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6175876Z 2026-12-02 15:30:26,465 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6176238Z 2026-12-02 15:30:26,466 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.ForbiddenExceptionMapper()
2026-12-02T18:31:05.6176584Z 2026-12-02 15:30:26,467 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.CompositeExceptionMapper()
2026-12-02T18:31:05.6176905Z 2026-12-02 15:30:26,472 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationRedirectExceptionMapper()
2026-12-02T18:31:05.6177320Z 2026-12-02 15:30:26,474 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02T18:31:05.6177765Z 2026-12-02 15:30:26,475 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6178076Z 2026-12-02 15:30:26,476 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6178408Z 2026-12-02 15:30:26,476 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6178712Z 2026-12-02 15:30:26,476 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6179011Z 2026-12-02 15:30:26,478 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6179311Z 2026-12-02 15:30:26,478 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6179612Z 2026-12-02 15:30:26,478 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6179987Z 2026-12-02 15:30:26,478 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6180429Z 2026-12-02 15:30:26,479 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02T18:31:05.6180731Z 2026-12-02 15:30:26,479 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02T18:31:05.6181041Z 2026-12-02 15:30:26,480 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.UnauthorizedExceptionMapper()
2026-12-02T18:31:05.6181358Z 2026-12-02 15:30:26,480 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationFailedExceptionMapper()
2026-12-02T18:31:05.6181678Z 2026-12-02 15:30:26,481 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02T18:31:05.6182101Z 2026-12-02 15:30:26,481 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02T18:31:05.6182420Z 2026-12-02 15:30:26,482 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6182728Z 2026-12-02 15:30:26,482 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6183032Z 2026-12-02 15:30:26,482 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6183339Z 2026-12-02 15:30:26,482 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6183645Z 2026-12-02 15:30:26,485 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6183956Z 2026-12-02 15:30:26,485 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6184265Z 2026-12-02 15:30:26,485 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6184574Z 2026-12-02 15:30:26,485 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6184896Z 2026-12-02 15:30:26,486 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02T18:31:05.6185224Z 2026-12-02 15:30:26,486 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02T18:31:05.6185536Z 2026-12-02 15:30:26,487 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02T18:31:05.6185846Z 2026-12-02 15:30:26,487 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02T18:31:05.6186148Z 2026-12-02 15:30:26,488 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6186460Z 2026-12-02 15:30:26,488 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6186766Z 2026-12-02 15:30:26,488 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6187074Z 2026-12-02 15:30:26,488 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6187386Z 2026-12-02 15:30:26,560 DEBUG [io.qua.res.runtime] (main) Create resource constructor: public br.gov.caixa.sipcs.resource.AuditoriaResource()
2026-12-02T18:31:05.6187759Z 2026-12-02 15:30:26,580 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.EagerSecurityFilter()
2026-12-02T18:31:05.6188073Z 2026-12-02 15:30:26,588 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.PatchMethodFilter()
2026-12-02T18:31:05.6188393Z 2026-12-02 15:30:26,588 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.sse.SseEventSinkInterceptor()
2026-12-02T18:31:05.6188729Z 2026-12-02 15:30:26,589 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.MessageSanitizerContainerResponseFilter()
2026-12-02T18:31:05.6189052Z 2026-12-02 15:30:26,653 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02T18:31:05.6189383Z 2026-12-02 15:30:26,653 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02T18:31:05.6189719Z 2026-12-02 15:30:26,653 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6190044Z 2026-12-02 15:30:26,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02T18:31:05.6190474Z 2026-12-02 15:30:26,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6190776Z 2026-12-02 15:30:26,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02T18:31:05.6191094Z 2026-12-02 15:30:26,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02T18:31:05.6191409Z 2026-12-02 15:30:26,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6191714Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02T18:31:05.6192016Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6192314Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02T18:31:05.6192620Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02T18:31:05.6192925Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6193224Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02T18:31:05.6193527Z 2026-12-02 15:30:26,655 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6193829Z 2026-12-02 15:30:26,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02T18:31:05.6194143Z 2026-12-02 15:30:26,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02T18:31:05.6194520Z 2026-12-02 15:30:26,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02T18:31:05.6194830Z 2026-12-02 15:30:26,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6195210Z 2026-12-02 15:30:26,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02T18:31:05.6195551Z 2026-12-02 15:30:26,657 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02T18:31:05.6195867Z 2026-12-02 15:30:26,657 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02T18:31:05.6196204Z 2026-12-02 15:30:26,658 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02T18:31:05.6196522Z 2026-12-02 15:30:26,658 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6196846Z 2026-12-02 15:30:26,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02T18:31:05.6197159Z 2026-12-02 15:30:26,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02T18:31:05.6197523Z 2026-12-02 15:30:26,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02T18:31:05.6197938Z 2026-12-02 15:30:26,751 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) -Dio.netty.noUnsafe: false
2026-12-02T18:31:05.6198290Z 2026-12-02 15:30:26,751 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) Java version: 17
2026-12-02T18:31:05.6198563Z 2026-12-02 15:30:26,753 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Buffer.address: available
2026-12-02T18:31:05.6198845Z 2026-12-02 15:30:26,754 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Bits.unaligned: available, true
2026-12-02T18:31:05.6199240Z 2026-12-02 15:30:26,755 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.DirectByteBuffer.<init>(long, {int,long}): unavailable
2026-12-02T18:31:05.6199644Z 2026-12-02 15:30:26,755 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) sun.misc.Unsafe: available
2026-12-02T18:31:05.6199923Z 2026-12-02 15:30:26,755 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.tmpdir: /tmp (java.io.tmpdir)
2026-12-02T18:31:05.6200281Z 2026-12-02 15:30:26,755 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.bitMode: 64 (sun.arch.data.model)
2026-12-02T18:31:05.6200570Z 2026-12-02 15:30:26,757 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.maxDirectMemory: -1 bytes
2026-12-02T18:31:05.6200864Z 2026-12-02 15:30:26,757 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.uninitializedArrayAllocationThreshold: -1
2026-12-02T18:31:05.6201148Z 2026-12-02 15:30:26,757 DEBUG [io.net.uti.int.CleanerJava9] (Thread-15) java.nio.ByteBuffer.cleaner(): available
2026-12-02T18:31:05.6201419Z 2026-12-02 15:30:26,757 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.noPreferDirect: false
2026-12-02T18:31:05.6201697Z 2026-12-02 15:30:26,759 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.processId: 8 (auto-detected)
2026-12-02T18:31:05.6201996Z 2026-12-02 15:30:26,761 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.machineId: 3f:4f:ca:f1:a5:82:3f:29 (user-set)
2026-12-02T18:31:05.6202290Z 2026-12-02 15:30:27,254 DEBUG [io.ver.cor.log.LoggerFactory] (main) Using io.vertx.core.logging.SLF4JLogDelegateFactory
2026-12-02T18:31:05.6202597Z 2026-12-02 15:30:27,262 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vert.x Cache configured to: /tmp/vertx-cache/8612743557235294701
2026-12-02T18:31:05.6202886Z 2026-12-02 15:30:27,279 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.level: simple
2026-12-02T18:31:05.6203159Z 2026-12-02 15:30:27,279 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.targetRecords: 4
2026-12-02T18:31:05.6203424Z 2026-12-02 15:30:27,447 DEBUG [io.net.cha.MultithreadEventLoopGroup] (main) -Dio.netty.eventLoopThreads: 2
2026-12-02T18:31:05.6203826Z 2026-12-02 15:30:27,484 DEBUG [io.net.uti.con.GlobalEventExecutor] (main) -Dio.netty.globalEventExecutor.quietPeriodSeconds: 1
2026-12-02T18:31:05.6204096Z 2026-12-02 15:30:27,651 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.noKeySetOptimization: false
2026-12-02T18:31:05.6204362Z 2026-12-02 15:30:27,651 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.selectorAutoRebuildThreshold: 512
2026-12-02T18:31:05.6204639Z 2026-12-02 15:30:27,658 DEBUG [io.net.uti.int.PlatformDependent] (main) org.jctools-core.MpscChunkedArrayQueue: available
2026-12-02T18:31:05.6204921Z 2026-12-02 15:30:27,680 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vertx has Native Transport Enabled: false
2026-12-02T18:31:05.6205255Z 2026-12-02 15:30:27,775 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02T18:31:05.6205510Z 2026-12-02 15:30:27,776 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02T18:31:05.6205833Z 2026-12-02 15:30:27,780 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02T18:31:05.6206129Z 2026-12-02 15:30:27,783 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02T18:31:05.6206373Z 2026-12-02 15:30:27,784 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02T18:31:05.6206682Z 2026-12-02 15:30:27,784 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02T18:31:05.6207020Z 2026-12-02 15:30:27,976 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00226: Found incoming connectors: [smallrye-amqp, smallrye-jms]
2026-12-02T18:31:05.6207342Z 2026-12-02 15:30:27,977 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00227: Found outgoing connectors: [smallrye-amqp, smallrye-jms]
2026-12-02T18:31:05.6207618Z 2026-12-02 15:30:27,980 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00229: Channel manager initializing...
2026-12-02T18:31:05.6208068Z 2026-12-02 15:30:28,060 WARN  [io.sma.rea.mes.jms] (main) Please add one of the additional mapping modules (-jsonb or -jackson) to be able to (de)serialize JSON messages.
2026-12-02T18:31:05.6208478Z 2026-12-02 15:30:28,063 WARN  [io.sma.rea.mes.provider] (main) SRMSG00237: Use of @jakarta.inject.Named in Reactive Messaging is deprecated, use @io.smallrye.common.annotation.Identifier instead
2026-12-02T18:31:05.6208834Z 2026-12-02 15:30:28,065 FINE  [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] INICIANDO A CONFIGURACAO DA CONNECTIONFACTORY..
2026-12-02T18:31:05.6209212Z 2026-12-02 15:30:28,657 SEVERE [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] ERRO DURANTE A CONFIGURACAO DA CONNECTIONFACTORYFalha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6209671Z 2026-12-02 15:30:28,658 ERROR [io.sma.rea.mes.provider] (main) SRMSG00230: Unable to create the publisher or subscriber during initialization: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6209965Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:71)
2026-12-02T18:31:05.6210268Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.doCreate(Unknown Source)
2026-12-02T18:31:05.6210514Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.create(Unknown Source)
2026-12-02T18:31:05.6210744Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
2026-12-02T18:31:05.6211047Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
2026-12-02T18:31:05.6211402Z 	at io.quarkus.arc.impl.InstanceImpl.getBeanInstance(InstanceImpl.java:325)
2026-12-02T18:31:05.6211710Z 	at io.quarkus.arc.impl.InstanceImpl$InstanceIterator.next(InstanceImpl.java:363)
2026-12-02T18:31:05.6211915Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.pickTheFactory(JmsConnector.java:186)
2026-12-02T18:31:05.6212111Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.createJmsContext(JmsConnector.java:137)
2026-12-02T18:31:05.6212399Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.getSubscriber(JmsConnector.java:149)
2026-12-02T18:31:05.6212599Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber$$superforward(Unknown Source)
2026-12-02T18:31:05.6212781Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass$$function$$2.apply(Unknown Source)
2026-12-02T18:31:05.6212978Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:73)
2026-12-02T18:31:05.6213253Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:62)
2026-12-02T18:31:05.6213516Z 	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor.intercept(DuplicatedContextConnectorFactoryInterceptor.java:37)
2026-12-02T18:31:05.6213766Z 	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor_Bean.intercept(Unknown Source)
2026-12-02T18:31:05.6213965Z 	at io.quarkus.arc.impl.InterceptorInvocation.invoke(InterceptorInvocation.java:42)
2026-12-02T18:31:05.6214167Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.perform(AroundInvokeInvocationContext.java:30)
2026-12-02T18:31:05.6214370Z 	at io.quarkus.arc.impl.InvocationContexts.performAroundInvoke(InvocationContexts.java:27)
2026-12-02T18:31:05.6214555Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber(Unknown Source)
2026-12-02T18:31:05.6214732Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_ClientProxy.getSubscriber(Unknown Source)
2026-12-02T18:31:05.6214945Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.createSubscriber(ConfiguredChannelFactory.java:190)
2026-12-02T18:31:05.6215185Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.register(ConfiguredChannelFactory.java:145)
2026-12-02T18:31:05.6215424Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.initialize(ConfiguredChannelFactory.java:106)
2026-12-02T18:31:05.6215639Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory_ClientProxy.initialize(Unknown Source)
2026-12-02T18:31:05.6215822Z 	at java.base/java.util.Iterator.forEachRemaining(Iterator.java:133)
2026-12-02T18:31:05.6216007Z 	at java.base/java.util.Spliterators$IteratorSpliterator.forEachRemaining(Spliterators.java:1845)
2026-12-02T18:31:05.6216209Z 	at java.base/java.util.stream.ReferencePipeline$Head.forEach(ReferencePipeline.java:762)
2026-12-02T18:31:05.6216418Z 	at io.smallrye.reactive.messaging.providers.extension.MediatorManager.start(MediatorManager.java:212)
2026-12-02T18:31:05.6216626Z 	at io.smallrye.reactive.messaging.providers.extension.MediatorManager_ClientProxy.start(Unknown Source)
2026-12-02T18:31:05.6216865Z 	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:52)
2026-12-02T18:31:05.6217137Z 	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle_Observer_onApplicationStart_68e7b57eb97cb75d597c5b816682366e888d0d9b.notify(Unknown Source)
2026-12-02T18:31:05.6217357Z 	at io.quarkus.arc.impl.EventImpl$Notifier.notifyObservers(EventImpl.java:346)
2026-12-02T18:31:05.6217534Z 	at io.quarkus.arc.impl.EventImpl$Notifier.notify(EventImpl.java:328)
2026-12-02T18:31:05.6217699Z 	at io.quarkus.arc.impl.EventImpl.fire(EventImpl.java:82)
2026-12-02T18:31:05.6217951Z 	at io.quarkus.arc.runtime.ArcRecorder.fireLifecycleEvent(ArcRecorder.java:155)
2026-12-02T18:31:05.6218148Z 	at io.quarkus.arc.runtime.ArcRecorder.handleLifecycleEvents(ArcRecorder.java:106)
2026-12-02T18:31:05.6218406Z 	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy_0(Unknown Source)
2026-12-02T18:31:05.6218594Z 	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy(Unknown Source)
2026-12-02T18:31:05.6218758Z 	at io.quarkus.runner.ApplicationImpl.doStart(Unknown Source)
2026-12-02T18:31:05.6218916Z 	at io.quarkus.runtime.Application.start(Application.java:101)
2026-12-02T18:31:05.6219099Z 	at io.quarkus.runtime.ApplicationLifecycleManager.run(ApplicationLifecycleManager.java:111)
2026-12-02T18:31:05.6219272Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:71)
2026-12-02T18:31:05.6219424Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:44)
2026-12-02T18:31:05.6219574Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:124)
2026-12-02T18:31:05.6219721Z 	at io.quarkus.runner.GeneratedMain.main(Unknown Source)
2026-12-02T18:31:05.6219876Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-02T18:31:05.6220069Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
2026-12-02T18:31:05.6220357Z 	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-02T18:31:05.6220548Z 	at java.base/java.lang.reflect.Method.invoke(Method.java:568)
2026-12-02T18:31:05.6220724Z 	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.doRun(QuarkusEntryPoint.java:61)
2026-12-02T18:31:05.6220914Z 	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.main(QuarkusEntryPoint.java:32)
2026-12-02T18:31:05.6221094Z Caused by: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6221280Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:82)
2026-12-02T18:31:05.6221463Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory_ClientProxy.create(Unknown Source)
2026-12-02T18:31:05.6221645Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:54)
2026-12-02T18:31:05.6221798Z 	... 51 more
2026-12-02T18:31:05.6221924Z Caused by: java.io.IOException: keystore password was incorrect
2026-12-02T18:31:05.6222092Z 	at java.base/sun.security.pkcs12.PKCS12KeyStore.engineLoad(PKCS12KeyStore.java:2159)
2026-12-02T18:31:05.6222356Z 	at java.base/sun.security.util.KeyStoreDelegator.engineLoad(KeyStoreDelegator.java:221)
2026-12-02T18:31:05.6222581Z 	at java.base/java.security.KeyStore.load(KeyStore.java:1473)
2026-12-02T18:31:05.6222762Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.loadKeyStore(MqSslContextFactory.java:115)
2026-12-02T18:31:05.6222959Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:33)
2026-12-02T18:31:05.6223103Z 	... 53 more
2026-12-02T18:31:05.6223307Z Caused by: java.security.UnrecoverableKeyException: failed to decrypt safe contents entry: javax.crypto.BadPaddingException: Given final block not properly padded. Such issues can arise if a bad key is used during decryption.
2026-12-02T18:31:05.6223514Z 	... 58 more
2026-12-02T18:31:05.6223555Z 
2026-12-02T18:31:05.6223785Z 2026-12-02 15:30:28,670 DEBUG [io.qua.arc.impl] (main) ArC DI container shut down
2026-12-02T18:31:05.6224085Z 2026-12-02 15:30:28,778 DEBUG [io.qua.thread-pool] (main) loop: 1, remaining: 60000000000, intervalRemaining: 5000000000, interruptRemaining: 10000000000
2026-12-02T18:31:05.6224426Z 2026-12-02 15:30:28,781 ERROR [io.qua.run.Application] (main) Failed to start application (with profile [prod]): java.lang.RuntimeException: Failed to start quarkus
2026-12-02T18:31:05.6224621Z 	at io.quarkus.runner.ApplicationImpl.doStart(Unknown Source)
2026-12-02T18:31:05.6224777Z 	at io.quarkus.runtime.Application.start(Application.java:101)
2026-12-02T18:31:05.6224958Z 	at io.quarkus.runtime.ApplicationLifecycleManager.run(ApplicationLifecycleManager.java:111)
2026-12-02T18:31:05.6225134Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:71)
2026-12-02T18:31:05.6225336Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:44)
2026-12-02T18:31:05.6225513Z 	at io.quarkus.runtime.Quarkus.run(Quarkus.java:124)
2026-12-02T18:31:05.6225663Z 	at io.quarkus.runner.GeneratedMain.main(Unknown Source)
2026-12-02T18:31:05.6225820Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-02T18:31:05.6226013Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
2026-12-02T18:31:05.6226230Z 	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-02T18:31:05.6226421Z 	at java.base/java.lang.reflect.Method.invoke(Method.java:568)
2026-12-02T18:31:05.6226597Z 	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.doRun(QuarkusEntryPoint.java:61)
2026-12-02T18:31:05.6226787Z 	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.main(QuarkusEntryPoint.java:32)
2026-12-02T18:31:05.6227011Z Caused by: jakarta.enterprise.inject.spi.DeploymentException: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6227281Z 	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:57)
2026-12-02T18:31:05.6227549Z 	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle_Observer_onApplicationStart_68e7b57eb97cb75d597c5b816682366e888d0d9b.notify(Unknown Source)
2026-12-02T18:31:05.6227771Z 	at io.quarkus.arc.impl.EventImpl$Notifier.notifyObservers(EventImpl.java:346)
2026-12-02T18:31:05.6227948Z 	at io.quarkus.arc.impl.EventImpl$Notifier.notify(EventImpl.java:328)
2026-12-02T18:31:05.6228113Z 	at io.quarkus.arc.impl.EventImpl.fire(EventImpl.java:82)
2026-12-02T18:31:05.6228282Z 	at io.quarkus.arc.runtime.ArcRecorder.fireLifecycleEvent(ArcRecorder.java:155)
2026-12-02T18:31:05.6228460Z 	at io.quarkus.arc.runtime.ArcRecorder.handleLifecycleEvents(ArcRecorder.java:106)
2026-12-02T18:31:05.6228649Z 	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy_0(Unknown Source)
2026-12-02T18:31:05.6228840Z 	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy(Unknown Source)
2026-12-02T18:31:05.6228977Z 	... 13 more
2026-12-02T18:31:05.6229128Z Caused by: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6229332Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:71)
2026-12-02T18:31:05.6229550Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.doCreate(Unknown Source)
2026-12-02T18:31:05.6229786Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.create(Unknown Source)
2026-12-02T18:31:05.6230014Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
2026-12-02T18:31:05.6230315Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
2026-12-02T18:31:05.6230570Z 	at io.quarkus.arc.impl.InstanceImpl.getBeanInstance(InstanceImpl.java:325)
2026-12-02T18:31:05.6230756Z 	at io.quarkus.arc.impl.InstanceImpl$InstanceIterator.next(InstanceImpl.java:363)
2026-12-02T18:31:05.6230954Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.pickTheFactory(JmsConnector.java:186)
2026-12-02T18:31:05.6231154Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.createJmsContext(JmsConnector.java:137)
2026-12-02T18:31:05.6231350Z 	at io.smallrye.reactive.messaging.jms.JmsConnector.getSubscriber(JmsConnector.java:149)
2026-12-02T18:31:05.6231542Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber$$superforward(Unknown Source)
2026-12-02T18:31:05.6231723Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass$$function$$2.apply(Unknown Source)
2026-12-02T18:31:05.6232003Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:73)
2026-12-02T18:31:05.6232249Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:62)
2026-12-02T18:31:05.6232499Z 	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor.intercept(DuplicatedContextConnectorFactoryInterceptor.java:37)
2026-12-02T18:31:05.6232749Z 	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor_Bean.intercept(Unknown Source)
2026-12-02T18:31:05.6232955Z 	at io.quarkus.arc.impl.InterceptorInvocation.invoke(InterceptorInvocation.java:42)
2026-12-02T18:31:05.6233156Z 	at io.quarkus.arc.impl.AroundInvokeInvocationContext.perform(AroundInvokeInvocationContext.java:30)
2026-12-02T18:31:05.6233359Z 	at io.quarkus.arc.impl.InvocationContexts.performAroundInvoke(InvocationContexts.java:27)
2026-12-02T18:31:05.6233547Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber(Unknown Source)
2026-12-02T18:31:05.6233760Z 	at io.smallrye.reactive.messaging.jms.JmsConnector_ClientProxy.getSubscriber(Unknown Source)
2026-12-02T18:31:05.6233973Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.createSubscriber(ConfiguredChannelFactory.java:190)
2026-12-02T18:31:05.6234216Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.register(ConfiguredChannelFactory.java:145)
2026-12-02T18:31:05.6234454Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.initialize(ConfiguredChannelFactory.java:106)
2026-12-02T18:31:05.6234673Z 	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory_ClientProxy.initialize(Unknown Source)
2026-12-02T18:31:05.6234859Z 	at java.base/java.util.Iterator.forEachRemaining(Iterator.java:133)
2026-12-02T18:31:05.6235054Z 	at java.base/java.util.Spliterators$IteratorSpliterator.forEachRemaining(Spliterators.java:1845)
2026-12-02T18:31:05.6235259Z 	at java.base/java.util.stream.ReferencePipeline$Head.forEach(ReferencePipeline.java:762)
2026-12-02T18:31:05.6235467Z 	at io.smallrye.reactive.messaging.providers.extension.MediatorManager.start(MediatorManager.java:212)
2026-12-02T18:31:05.6235669Z 	at io.smallrye.reactive.messaging.providers.extension.MediatorManager_ClientProxy.start(Unknown Source)
2026-12-02T18:31:05.6235905Z 	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:52)
2026-12-02T18:31:05.6236084Z 	... 21 more
2026-12-02T18:31:05.6236214Z Caused by: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
2026-12-02T18:31:05.6236401Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:82)
2026-12-02T18:31:05.6236588Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory_ClientProxy.create(Unknown Source)
2026-12-02T18:31:05.6236779Z 	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:54)
2026-12-02T18:31:05.6236929Z 	... 51 more
2026-12-02T18:31:05.6237052Z Caused by: java.io.IOException: keystore password was incorrect
2026-12-02T18:31:05.6237223Z 	at java.base/sun.security.pkcs12.PKCS12KeyStore.engineLoad(PKCS12KeyStore.java:2159)
2026-12-02T18:31:05.6237416Z 	at java.base/sun.security.util.KeyStoreDelegator.engineLoad(KeyStoreDelegator.java:221)
2026-12-02T18:31:05.6237592Z 	at java.base/java.security.KeyStore.load(KeyStore.java:1473)
2026-12-02T18:31:05.6237775Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.loadKeyStore(MqSslContextFactory.java:115)
2026-12-02T18:31:05.6237974Z 	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:33)
2026-12-02T18:31:05.6238115Z 	... 53 more
2026-12-02T18:31:05.6238314Z Caused by: java.security.UnrecoverableKeyException: failed to decrypt safe contents entry: javax.crypto.BadPaddingException: Given final block not properly padded. Such issues can arise if a bad key is used during decryption.
2026-12-02T18:31:05.6238582Z 	... 58 more
2026-12-02T18:31:05.6238631Z 
2026-12-02T18:31:05.6238849Z 2026-12-02 15:30:28,782 DEBUG [io.qua.run.Application] (main) Stopping application
2026-12-02T18:31:05.6239093Z 2026-12-02 15:30:28,782 DEBUG [io.qua.run.Application] (main) Shutting down with exit code 1
2026-12-02T18:31:05.6286560Z ##[section]Finishing: Logs da Aplicação









exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.1.jar -Dcom.ibm.mq.cfg.TCP.Connect_Timeout=2 -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-12-02 15:32:57.351-03:00 WARN  c.a.c.h.netty.implementation.Utility - The following Netty dependencies have versions that do not match the versions specified in the azure-core-http-netty pom.xml file. This may result in unexpected behavior. If your application runs without issue this message can be ignored, otherwise please update the Netty dependencies to match the versions specified in the pom.xml file. Versions found in runtime: 'io.netty:netty-common' version not found (expected: 4.1.101.Final),'io.netty:netty-handler' version not found (expected: 4.1.101.Final),'io.netty:netty-handler-proxy' version not found (expected: 4.1.101.Final),'io.netty:netty-buffer' version not found (expected: 4.1.101.Final),'io.netty:netty-codec' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http2' version not found (expected: 4.1.101.Final)
2026-12-02 15:33:00.478-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.5.1 started successfully (PID 8, JVM running for 5.055 s)
2026-12-02 15:33:00.549-03:00 INFO  c.m.applicationinsights.agent - Java version: 17.0.7, vendor: Red Hat, Inc., home: /usr/lib/jvm/java-17-openjdk-17.0.7.0.7-3.el8.x86_64
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |S|I|P|C|S|-|A|U|D|I|T|O|R|I|A|-|P|R|O|D|U|Z|
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
               Powered by Quarkus 3.2.10.Final
2026-12-02 15:33:02,068 DEBUG [org.jbo.logging] (main) Logging Provider: org.jboss.logging.JBossLogManagerProvider
2026-12-02 15:33:03,284 DEBUG [io.net.uti.int.log.InternalLoggerFactory] (main) Using SLF4J as the default logging framework
2026-12-02 15:33:03,285 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.initialSize: 1024
2026-12-02 15:33:03,285 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.maxSize: 4096
2026-12-02 15:33:03,372 DEBUG [io.qua.arc.impl] (main) ArC DI container initialized [beans=117, observers=9]
2026-12-02 15:33:03,558 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02 15:33:03,893 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 15:33:03,959 DEBUG [io.qua.arc.impl] (main) Loaded 109 removed beans lazily
2026-12-02 15:33:03,962 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 15:33:03,963 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReactiveStreamProvider()
2026-12-02 15:33:03,964 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 15:33:03,965 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 15:33:03,967 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02 15:33:04,067 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02 15:33:04,069 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ServerContentEncodingAnnotationFeature()
2026-12-02 15:33:04,071 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.JsonProcessingExceptionMapper()
2026-12-02 15:33:04,072 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.CompletionStageProvider()
2026-12-02 15:33:04,073 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02 15:33:04,073 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationCompletionExceptionMapper()
2026-12-02 15:33:04,081 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,087 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,088 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,088 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,148 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,150 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,150 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,151 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,152 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 15:33:04,153 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 15:33:04,154 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 15:33:04,154 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 15:33:04,156 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,157 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,157 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,157 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,157 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.ForbiddenExceptionMapper()
2026-12-02 15:33:04,159 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.CompositeExceptionMapper()
2026-12-02 15:33:04,165 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationRedirectExceptionMapper()
2026-12-02 15:33:04,167 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02 15:33:04,169 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,170 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,170 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,170 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,172 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,172 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,173 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,173 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,173 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 15:33:04,174 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 15:33:04,174 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.UnauthorizedExceptionMapper()
2026-12-02 15:33:04,175 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationFailedExceptionMapper()
2026-12-02 15:33:04,176 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 15:33:04,176 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 15:33:04,177 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,177 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,177 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,177 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,181 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,181 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,181 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,181 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,182 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 15:33:04,182 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 15:33:04,183 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 15:33:04,184 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 15:33:04,185 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,185 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,185 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,185 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,270 DEBUG [io.qua.res.runtime] (main) Create resource constructor: public br.gov.caixa.sipcs.resource.AuditoriaResource()
2026-12-02 15:33:04,283 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.EagerSecurityFilter()
2026-12-02 15:33:04,292 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.PatchMethodFilter()
2026-12-02 15:33:04,293 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.sse.SseEventSinkInterceptor()
2026-12-02 15:33:04,293 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.MessageSanitizerContainerResponseFilter()
2026-12-02 15:33:04,354 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 15:33:04,354 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02 15:33:04,355 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,355 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 15:33:04,355 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,355 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 15:33:04,356 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02 15:33:04,356 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,356 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 15:33:04,356 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,356 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 15:33:04,357 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 15:33:04,358 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 15:33:04,358 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,358 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 15:33:04,358 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02 15:33:04,358 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 15:33:04,359 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 15:33:04,360 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,360 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 15:33:04,360 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 15:33:04,361 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 15:33:04,459 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) -Dio.netty.noUnsafe: false
2026-12-02 15:33:04,460 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) Java version: 17
2026-12-02 15:33:04,464 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Buffer.address: available
2026-12-02 15:33:04,465 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Bits.unaligned: available, true
2026-12-02 15:33:04,466 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.DirectByteBuffer.<init>(long, {int,long}): unavailable
2026-12-02 15:33:04,466 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) sun.misc.Unsafe: available
2026-12-02 15:33:04,466 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.tmpdir: /tmp (java.io.tmpdir)
2026-12-02 15:33:04,467 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.bitMode: 64 (sun.arch.data.model)
2026-12-02 15:33:04,469 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.maxDirectMemory: -1 bytes
2026-12-02 15:33:04,469 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.uninitializedArrayAllocationThreshold: -1
2026-12-02 15:33:04,470 DEBUG [io.net.uti.int.CleanerJava9] (Thread-15) java.nio.ByteBuffer.cleaner(): available
2026-12-02 15:33:04,470 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.noPreferDirect: false
2026-12-02 15:33:04,472 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.processId: 8 (auto-detected)
2026-12-02 15:33:04,473 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.machineId: 3f:4f:ca:f1:a5:82:3f:29 (user-set)
2026-12-02 15:33:05,050 DEBUG [io.ver.cor.log.LoggerFactory] (main) Using io.vertx.core.logging.SLF4JLogDelegateFactory
2026-12-02 15:33:05,060 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vert.x Cache configured to: /tmp/vertx-cache/895782354381878426
2026-12-02 15:33:05,081 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.level: simple
2026-12-02 15:33:05,081 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.targetRecords: 4
2026-12-02 15:33:05,265 DEBUG [io.net.cha.MultithreadEventLoopGroup] (main) -Dio.netty.eventLoopThreads: 2
2026-12-02 15:33:05,363 DEBUG [io.net.uti.con.GlobalEventExecutor] (main) -Dio.netty.globalEventExecutor.quietPeriodSeconds: 1
2026-12-02 15:33:05,477 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.noKeySetOptimization: false
2026-12-02 15:33:05,477 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.selectorAutoRebuildThreshold: 512
2026-12-02 15:33:05,484 DEBUG [io.net.uti.int.PlatformDependent] (main) org.jctools-core.MpscChunkedArrayQueue: available
2026-12-02 15:33:05,569 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vertx has Native Transport Enabled: false
2026-12-02 15:33:05,677 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02 15:33:05,678 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02 15:33:05,681 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02 15:33:05,685 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02 15:33:05,685 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02 15:33:05,686 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02 15:33:05,964 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00226: Found incoming connectors: [smallrye-amqp, smallrye-jms]
2026-12-02 15:33:05,964 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00227: Found outgoing connectors: [smallrye-amqp, smallrye-jms]
2026-12-02 15:33:05,967 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00229: Channel manager initializing...
2026-12-02 15:33:06,049 WARN  [io.sma.rea.mes.jms] (main) Please add one of the additional mapping modules (-jsonb or -jackson) to be able to (de)serialize JSON messages.
2026-12-02 15:33:06,053 WARN  [io.sma.rea.mes.provider] (main) SRMSG00237: Use of @jakarta.inject.Named in Reactive Messaging is deprecated, use @io.smallrye.common.annotation.Identifier instead
2026-12-02 15:33:06,056 FINE  [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] INICIANDO A CONFIGURACAO DA CONNECTIONFACTORY..
2026-12-02 15:33:06,573 SEVERE [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] ERRO DURANTE A CONFIGURACAO DA CONNECTIONFACTORYFalha ao criar SSLContext exclusivo do IBM MQ
2026-12-02 15:33:06,574 ERROR [io.sma.rea.mes.provider] (main) SRMSG00230: Unable to create the publisher or subscriber during initialization: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:71)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.doCreate(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.create(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
	at io.quarkus.arc.impl.InstanceImpl.getBeanInstance(InstanceImpl.java:325)
	at io.quarkus.arc.impl.InstanceImpl$InstanceIterator.next(InstanceImpl.java:363)
	at io.smallrye.reactive.messaging.jms.JmsConnector.pickTheFactory(JmsConnector.java:186)
	at io.smallrye.reactive.messaging.jms.JmsConnector.createJmsContext(JmsConnector.java:137)
	at io.smallrye.reactive.messaging.jms.JmsConnector.getSubscriber(JmsConnector.java:149)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber$$superforward(Unknown Source)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass$$function$$2.apply(Unknown Source)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:73)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:62)
	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor.intercept(DuplicatedContextConnectorFactoryInterceptor.java:37)
	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor_Bean.intercept(Unknown Source)
	at io.quarkus.arc.impl.InterceptorInvocation.invoke(InterceptorInvocation.java:42)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.perform(AroundInvokeInvocationContext.java:30)
	at io.quarkus.arc.impl.InvocationContexts.performAroundInvoke(InvocationContexts.java:27)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber(Unknown Source)
	at io.smallrye.reactive.messaging.jms.JmsConnector_ClientProxy.getSubscriber(Unknown Source)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.createSubscriber(ConfiguredChannelFactory.java:190)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.register(ConfiguredChannelFactory.java:145)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.initialize(ConfiguredChannelFactory.java:106)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory_ClientProxy.initialize(Unknown Source)
	at java.base/java.util.Iterator.forEachRemaining(Iterator.java:133)
	at java.base/java.util.Spliterators$IteratorSpliterator.forEachRemaining(Spliterators.java:1845)
	at java.base/java.util.stream.ReferencePipeline$Head.forEach(ReferencePipeline.java:762)
	at io.smallrye.reactive.messaging.providers.extension.MediatorManager.start(MediatorManager.java:212)
	at io.smallrye.reactive.messaging.providers.extension.MediatorManager_ClientProxy.start(Unknown Source)
	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:52)
	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle_Observer_onApplicationStart_68e7b57eb97cb75d597c5b816682366e888d0d9b.notify(Unknown Source)
	at io.quarkus.arc.impl.EventImpl$Notifier.notifyObservers(EventImpl.java:346)
	at io.quarkus.arc.impl.EventImpl$Notifier.notify(EventImpl.java:328)
	at io.quarkus.arc.impl.EventImpl.fire(EventImpl.java:82)
	at io.quarkus.arc.runtime.ArcRecorder.fireLifecycleEvent(ArcRecorder.java:155)
	at io.quarkus.arc.runtime.ArcRecorder.handleLifecycleEvents(ArcRecorder.java:106)
	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy_0(Unknown Source)
	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy(Unknown Source)
	at io.quarkus.runner.ApplicationImpl.doStart(Unknown Source)
	at io.quarkus.runtime.Application.start(Application.java:101)
	at io.quarkus.runtime.ApplicationLifecycleManager.run(ApplicationLifecycleManager.java:111)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:71)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:44)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:124)
	at io.quarkus.runner.GeneratedMain.main(Unknown Source)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:568)
	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.doRun(QuarkusEntryPoint.java:61)
	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.main(QuarkusEntryPoint.java:32)
Caused by: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:82)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory_ClientProxy.create(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:54)
	... 51 more
Caused by: java.io.IOException: keystore password was incorrect
	at java.base/sun.security.pkcs12.PKCS12KeyStore.engineLoad(PKCS12KeyStore.java:2159)
	at java.base/sun.security.util.KeyStoreDelegator.engineLoad(KeyStoreDelegator.java:221)
	at java.base/java.security.KeyStore.load(KeyStore.java:1473)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.loadKeyStore(MqSslContextFactory.java:115)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:33)
	... 53 more
Caused by: java.security.UnrecoverableKeyException: failed to decrypt safe contents entry: javax.crypto.BadPaddingException: Given final block not properly padded. Such issues can arise if a bad key is used during decryption.
	... 58 more

2026-12-02 15:33:06,585 DEBUG [io.qua.arc.impl] (main) ArC DI container shut down
2026-12-02 15:33:06,685 DEBUG [io.qua.thread-pool] (main) loop: 1, remaining: 60000000000, intervalRemaining: 5000000000, interruptRemaining: 10000000000
2026-12-02 15:33:06,687 ERROR [io.qua.run.Application] (main) Failed to start application (with profile [prod]): java.lang.RuntimeException: Failed to start quarkus
	at io.quarkus.runner.ApplicationImpl.doStart(Unknown Source)
	at io.quarkus.runtime.Application.start(Application.java:101)
	at io.quarkus.runtime.ApplicationLifecycleManager.run(ApplicationLifecycleManager.java:111)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:71)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:44)
	at io.quarkus.runtime.Quarkus.run(Quarkus.java:124)
	at io.quarkus.runner.GeneratedMain.main(Unknown Source)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:568)
	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.doRun(QuarkusEntryPoint.java:61)
	at io.quarkus.bootstrap.runner.QuarkusEntryPoint.main(QuarkusEntryPoint.java:32)
Caused by: jakarta.enterprise.inject.spi.DeploymentException: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:57)
	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle_Observer_onApplicationStart_68e7b57eb97cb75d597c5b816682366e888d0d9b.notify(Unknown Source)
	at io.quarkus.arc.impl.EventImpl$Notifier.notifyObservers(EventImpl.java:346)
	at io.quarkus.arc.impl.EventImpl$Notifier.notify(EventImpl.java:328)
	at io.quarkus.arc.impl.EventImpl.fire(EventImpl.java:82)
	at io.quarkus.arc.runtime.ArcRecorder.fireLifecycleEvent(ArcRecorder.java:155)
	at io.quarkus.arc.runtime.ArcRecorder.handleLifecycleEvents(ArcRecorder.java:106)
	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy_0(Unknown Source)
	at io.quarkus.deployment.steps.LifecycleEventsBuildStep$startupEvent1144526294.deploy(Unknown Source)
	... 13 more
Caused by: java.lang.RuntimeException: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:71)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.doCreate(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.create(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen_ProducerMethod_factory_83e93b1cfd66cbce6d9629a0c18d0c51e5651681_Bean.get(Unknown Source)
	at io.quarkus.arc.impl.InstanceImpl.getBeanInstance(InstanceImpl.java:325)
	at io.quarkus.arc.impl.InstanceImpl$InstanceIterator.next(InstanceImpl.java:363)
	at io.smallrye.reactive.messaging.jms.JmsConnector.pickTheFactory(JmsConnector.java:186)
	at io.smallrye.reactive.messaging.jms.JmsConnector.createJmsContext(JmsConnector.java:137)
	at io.smallrye.reactive.messaging.jms.JmsConnector.getSubscriber(JmsConnector.java:149)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber$$superforward(Unknown Source)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass$$function$$2.apply(Unknown Source)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:73)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.proceed(AroundInvokeInvocationContext.java:62)
	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor.intercept(DuplicatedContextConnectorFactoryInterceptor.java:37)
	at io.quarkus.smallrye.reactivemessaging.runtime.DuplicatedContextConnectorFactoryInterceptor_Bean.intercept(Unknown Source)
	at io.quarkus.arc.impl.InterceptorInvocation.invoke(InterceptorInvocation.java:42)
	at io.quarkus.arc.impl.AroundInvokeInvocationContext.perform(AroundInvokeInvocationContext.java:30)
	at io.quarkus.arc.impl.InvocationContexts.performAroundInvoke(InvocationContexts.java:27)
	at io.smallrye.reactive.messaging.jms.JmsConnector_Subclass.getSubscriber(Unknown Source)
	at io.smallrye.reactive.messaging.jms.JmsConnector_ClientProxy.getSubscriber(Unknown Source)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.createSubscriber(ConfiguredChannelFactory.java:190)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.register(ConfiguredChannelFactory.java:145)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory.initialize(ConfiguredChannelFactory.java:106)
	at io.smallrye.reactive.messaging.providers.impl.ConfiguredChannelFactory_ClientProxy.initialize(Unknown Source)
	at java.base/java.util.Iterator.forEachRemaining(Iterator.java:133)
	at java.base/java.util.Spliterators$IteratorSpliterator.forEachRemaining(Spliterators.java:1845)
	at java.base/java.util.stream.ReferencePipeline$Head.forEach(ReferencePipeline.java:762)
	at io.smallrye.reactive.messaging.providers.extension.MediatorManager.start(MediatorManager.java:212)
	at io.smallrye.reactive.messaging.providers.extension.MediatorManager_ClientProxy.start(Unknown Source)
	at io.quarkus.smallrye.reactivemessaging.runtime.SmallRyeReactiveMessagingLifecycle.onApplicationStart(SmallRyeReactiveMessagingLifecycle.java:52)
	... 21 more
Caused by: java.lang.IllegalStateException: Falha ao criar SSLContext exclusivo do IBM MQ
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:82)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory_ClientProxy.create(Unknown Source)
	at br.gov.caixa.sipcs.mq.config.ConnectionFactoryQueen.factory(ConnectionFactoryQueen.java:54)
	... 51 more
Caused by: java.io.IOException: keystore password was incorrect
	at java.base/sun.security.pkcs12.PKCS12KeyStore.engineLoad(PKCS12KeyStore.java:2159)
	at java.base/sun.security.util.KeyStoreDelegator.engineLoad(KeyStoreDelegator.java:221)
	at java.base/java.security.KeyStore.load(KeyStore.java:1473)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.loadKeyStore(MqSslContextFactory.java:115)
	at br.gov.caixa.sipcs.mq.config.MqSslContextFactory.create(MqSslContextFactory.java:33)
	... 53 more
Caused by: java.security.UnrecoverableKeyException: failed to decrypt safe contents entry: javax.crypto.BadPaddingException: Given final block not properly padded. Such issues can arise if a bad key is used during decryption.
	... 58 more

2026-12-02 15:33:06,688 DEBUG [io.qua.run.Application] (main) Stopping application
2026-12-02 15:33:06,688 DEBUG [io.qua.run.Application] (main) Shutting down with exit code 1



-- Resultados da Comparacao ---
Sucesso! O conteudo do diretorio corresponde a lista esperada.

2026-12-02 18:00:41,311 INFO Getting secrets just once, POLLING_WAIT_BETWEEN_REQUESTS_MINUTES was not configured
2026-12-02 18:00:41,311 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) APP VERSION: 2.1.0
2026-12-02 18:00:41,311 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Starting Execution...4994f5e8-ee7a-11f1-8075-0a5819010878
2026-12-02 18:00:41,311 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) You are using: <,> as List delimiter
2026-12-02 18:00:41,311 WARNING (4994f5e8-ee7a-11f1-8075-0a5819010878) InsecureRequestWarning: Unverified HTTPS request is being made to host https://sicsn.caixa/BeyondTrust/api/public/v3'. Adding certificate verification isstrongly advised. See: https://urllib3.readthedocs.io/en/1.26.x/advanced-usage.html#ssl-warnings
2026-12-02 18:00:41,311 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Certificate was not configured
2026-12-02 18:00:41,315 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) How long to wait for the server to connect and send data before giving up: connection timeout: 30 seconds, request timeout 30 seconds
2026-12-02 18:00:41,315 WARNING (4994f5e8-ee7a-11f1-8075-0a5819010878) verify_ca=false is insecure, it instructs the caller to not verify the certificate authority when making API calls.
2026-12-02 18:00:41,369 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Calling sign_app_in endpoint: https://sicsn.caixa/BeyondTrust/api/public/v3
2026-12-02 18:00:41,428 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Running get_secret method in SecretsSafe class
2026-12-02 18:00:41,428 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) **************** secret path: SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ *****************
2026-12-02 18:00:41,433 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Calling get_secret_by_path endpoint: /secrets-safe/secrets?path=SIPCS_DES&separator=%2F&version=3.1&title=SIPCS_KEYSTORE_ESTEIRA_MQ
2026-12-02 18:00:41,433 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) GET request to URL: https://sicsn.caixa/BeyondTrust/api/public/v3/secrets-safe/secrets?path=SIPCS_DES&separator=%2F&version=3.1&title=SIPCS_KEYSTORE_ESTEIRA_MQ
2026-12-02 18:00:41,523 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Secret type: Text
2026-12-02 18:00:41,523 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Secret was successfully retrieved
2026-12-02 18:00:41,523 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Secrets folder Path /usr/src/app/secrets_files
2026-12-02 18:00:41,523 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Creating files with the secrets as content, number of files 2
2026-12-02 18:00:41,523 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) File saved succesfully: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ_Metadata
2026-12-02 18:00:41,524 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) File saved succesfully: /usr/src/app/secrets_files/SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ
2026-12-02 18:00:41,524 DEBUG (4994f5e8-ee7a-11f1-8075-0a5819010878) Calling sign_app_out endpoint: https://sicsn.caixa/BeyondTrust/api/public/v3/Auth/Signout
2026-12-02 18:00:41,556 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) {
    "execution_id": "4994f5e8-ee7a-11f1-8075-0a5819010878",
    "input": {
        "secret_list": [
            "SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ"
        ],
        "folder_list": [],
        "managed_account_list": [],
        "secret_safe_url": "https://sicsn.caixa/BeyondTrust/api/public/v3",
        "user": {
            "UserId": 1749,
            "SID": null,
            "EmailAddress": null,
            "UserName": "SPCSDB04",
            "Name": "SPCSDB04"
        }
    },
    "output": {
        "secrets": [
            {
                "path": "SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ_Metadata",
                "content": "{\"Username\": null, \"Group\": null, \"FileName\": null, \"FileHash\": null, \"Text\": null, \"SecretType\": \"Text\", \"Id\": \"d79e1f47-3d65-4354-8eec-08df4fdfe407\", \"Title\": \"SIPCS_KEYSTORE_ESTEIRA_MQ  \", \"Description\": \"\", \"OwnerId\": null, \"GroupId\": null, \"FolderId\": \"2079102a-a7c0-461c-e5e8-08ddcea4afbd\", \"CreatedOn\": \"2026-12-01T20:44:29.71Z\", \"CreatedBy\": \"Kalew Piveta\", \"ModifiedOn\": \"2026-12-01T20:46:30.66677Z\", \"ModifiedBy\": \"Kalew Piveta\", \"Owner\": null, \"Folder\": \"SIPCS_DES\", \"FolderPath\": \"SIPCS_DES\", \"Owners\": [{\"OwnerId\": null, \"GroupId\": null, \"UserId\": 1343, \"Owner\": null, \"Name\": \"clientid_SPCSDB03\", \"Email\": null}], \"OwnerType\": null, \"Notes\": \"\", \"Urls\": []}"
            },
            {
                "path": "SIPCS_DES/SIPCS_KEYSTORE_ESTEIRA_MQ",
                "content": "***************"
            }
        ],
        "messages": [
            {
                "message": "Creating files with the secrets as content, number of files 2",
                "type": "INFO"
            }
        ],
        "errors": []
    }
}
2026-12-02 18:00:41,556 INFO (4994f5e8-ee7a-11f1-8075-0a5819010878) Ending Execution...4994f5e8-ee7a-11f1-8075-0a5819010878


