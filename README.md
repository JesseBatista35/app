exec java -Dquarkus.http.host=0.0.0.0 -Dquarkus.http.port=8080 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -javaagent:/deployments/lib/main/com.microsoft.azure.applicationinsights-agent-3.5.1.jar -Dcom.ibm.mq.cfg.TCP.Connect_Timeout=2 -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/quarkus-run.jar
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2026-12-02 16:38:48.479-03:00 WARN  c.a.c.h.netty.implementation.Utility - The following Netty dependencies have versions that do not match the versions specified in the azure-core-http-netty pom.xml file. This may result in unexpected behavior. If your application runs without issue this message can be ignored, otherwise please update the Netty dependencies to match the versions specified in the pom.xml file. Versions found in runtime: 'io.netty:netty-common' version not found (expected: 4.1.101.Final),'io.netty:netty-handler' version not found (expected: 4.1.101.Final),'io.netty:netty-handler-proxy' version not found (expected: 4.1.101.Final),'io.netty:netty-buffer' version not found (expected: 4.1.101.Final),'io.netty:netty-codec' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http' version not found (expected: 4.1.101.Final),'io.netty:netty-codec-http2' version not found (expected: 4.1.101.Final)
2026-12-02 16:38:51.452-03:00 INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.5.1 started successfully (PID 8, JVM running for 4.777 s)
2026-12-02 16:38:51.454-03:00 INFO  c.m.applicationinsights.agent - Java version: 17.0.7, vendor: Red Hat, Inc., home: /usr/lib/jvm/java-17-openjdk-17.0.7.0.7-3.el8.x86_64
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |S|I|P|C|S|-|A|U|D|I|T|O|R|I|A|-|P|R|O|D|U|Z|
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
               Powered by Quarkus 3.2.10.Final
2026-12-02 16:38:52,847 DEBUG [org.jbo.logging] (main) Logging Provider: org.jboss.logging.JBossLogManagerProvider
2026-12-02 16:38:53,955 DEBUG [io.net.uti.int.log.InternalLoggerFactory] (main) Using SLF4J as the default logging framework
2026-12-02 16:38:53,956 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.initialSize: 1024
2026-12-02 16:38:53,956 DEBUG [io.net.uti.int.InternalThreadLocalMap] (main) -Dio.netty.threadLocalMap.stringBuilder.maxSize: 4096
2026-12-02 16:38:54,054 DEBUG [io.qua.arc.impl] (main) ArC DI container initialized [beans=117, observers=9]
2026-12-02 16:38:54,171 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02 16:38:54,453 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 16:38:54,464 DEBUG [io.qua.arc.impl] (main) Loaded 109 removed beans lazily
2026-12-02 16:38:54,467 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 16:38:54,468 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReactiveStreamProvider()
2026-12-02 16:38:54,469 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 16:38:54,469 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 16:38:54,471 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02 16:38:54,560 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.microprofile.client.publisher.MpPublisherMessageBodyReader()
2026-12-02 16:38:54,562 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ServerContentEncodingAnnotationFeature()
2026-12-02 16:38:54,564 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.JsonProcessingExceptionMapper()
2026-12-02 16:38:54,565 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.CompletionStageProvider()
2026-12-02 16:38:54,565 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02 16:38:54,566 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationCompletionExceptionMapper()
2026-12-02 16:38:54,573 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,636 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,637 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,637 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,638 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,639 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,640 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,640 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,640 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 16:38:54,642 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 16:38:54,642 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 16:38:54,643 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 16:38:54,644 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,644 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,645 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,645 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,646 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.ForbiddenExceptionMapper()
2026-12-02 16:38:54,647 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.CompositeExceptionMapper()
2026-12-02 16:38:54,653 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationRedirectExceptionMapper()
2026-12-02 16:38:54,654 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02 16:38:54,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,656 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,657 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,657 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,658 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,658 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,658 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 16:38:54,659 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 16:38:54,660 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.UnauthorizedExceptionMapper()
2026-12-02 16:38:54,660 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.AuthenticationFailedExceptionMapper()
2026-12-02 16:38:54,661 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 16:38:54,661 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 16:38:54,662 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,662 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,662 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,662 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,665 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,665 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,666 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,666 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,666 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 16:38:54,666 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 16:38:54,667 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 16:38:54,668 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 16:38:54,668 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,668 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,669 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,669 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,748 DEBUG [io.qua.res.runtime] (main) Create resource constructor: public br.gov.caixa.sipcs.resource.AuditoriaResource()
2026-12-02 16:38:54,769 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.EagerSecurityFilter()
2026-12-02 16:38:54,777 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.PatchMethodFilter()
2026-12-02 16:38:54,834 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.sse.SseEventSinkInterceptor()
2026-12-02 16:38:54,835 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.MessageSanitizerContainerResponseFilter()
2026-12-02 16:38:54,843 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.CacheControlFeature()
2026-12-02 16:38:54,843 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.interceptors.ClientContentEncodingAnnotationFeature()
2026-12-02 16:38:54,843 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,843 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.jackson.ResteasyJackson2Provider()
2026-12-02 16:38:54,843 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileProvider()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.MultiValuedParamConverterProvider()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ByteArrayProvider()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StringTextStar()
2026-12-02 16:38:54,844 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.StreamingOutputProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.ReaderProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.DataSourceProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.AsyncStreamingOutputProvider()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.FileRangeWriter()
2026-12-02 16:38:54,845 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,846 DEBUG [io.qua.res.runtime] (main) Create constructor: public org.jboss.resteasy.plugins.providers.InputStreamProvider()
2026-12-02 16:38:54,846 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusObjectMapperContextResolver()
2026-12-02 16:38:54,846 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectWriter()
2026-12-02 16:38:54,847 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayWriter()
2026-12-02 16:38:54,847 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,848 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.common.runtime.jackson.QuarkusJacksonSerializer()
2026-12-02 16:38:54,848 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonArrayReader()
2026-12-02 16:38:54,848 DEBUG [io.qua.res.runtime] (main) Create constructor: public io.quarkus.resteasy.runtime.vertx.JsonObjectReader()
2026-12-02 16:38:55,176 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) -Dio.netty.noUnsafe: false
2026-12-02 16:38:55,176 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) Java version: 17
2026-12-02 16:38:55,235 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Buffer.address: available
2026-12-02 16:38:55,237 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.Bits.unaligned: available, true
2026-12-02 16:38:55,239 DEBUG [io.net.uti.int.PlatformDependent0] (Thread-15) java.nio.DirectByteBuffer.<init>(long, {int,long}): unavailable
2026-12-02 16:38:55,239 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) sun.misc.Unsafe: available
2026-12-02 16:38:55,251 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.tmpdir: /tmp (java.io.tmpdir)
2026-12-02 16:38:55,251 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.bitMode: 64 (sun.arch.data.model)
2026-12-02 16:38:55,253 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.maxDirectMemory: -1 bytes
2026-12-02 16:38:55,253 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.uninitializedArrayAllocationThreshold: -1
2026-12-02 16:38:55,258 DEBUG [io.net.uti.int.CleanerJava9] (Thread-15) java.nio.ByteBuffer.cleaner(): available
2026-12-02 16:38:55,258 DEBUG [io.net.uti.int.PlatformDependent] (Thread-15) -Dio.netty.noPreferDirect: false
2026-12-02 16:38:55,265 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.processId: 8 (auto-detected)
2026-12-02 16:38:55,268 DEBUG [io.net.cha.DefaultChannelId] (Thread-15) -Dio.netty.machineId: 4a:15:e6:12:97:30:71:78 (user-set)
2026-12-02 16:38:55,372 DEBUG [io.ver.cor.log.LoggerFactory] (main) Using io.vertx.core.logging.SLF4JLogDelegateFactory
2026-12-02 16:38:55,374 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vert.x Cache configured to: /tmp/vertx-cache/7050019546378973855
2026-12-02 16:38:55,446 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.level: simple
2026-12-02 16:38:55,446 DEBUG [io.net.uti.ResourceLeakDetector] (main) -Dio.netty.leakDetection.targetRecords: 4
2026-12-02 16:38:55,555 DEBUG [io.net.cha.MultithreadEventLoopGroup] (main) -Dio.netty.eventLoopThreads: 2
2026-12-02 16:38:55,646 DEBUG [io.net.uti.con.GlobalEventExecutor] (main) -Dio.netty.globalEventExecutor.quietPeriodSeconds: 1
2026-12-02 16:38:55,757 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.noKeySetOptimization: false
2026-12-02 16:38:55,758 DEBUG [io.net.cha.nio.NioEventLoop] (main) -Dio.netty.selectorAutoRebuildThreshold: 512
2026-12-02 16:38:55,763 DEBUG [io.net.uti.int.PlatformDependent] (main) org.jctools-core.MpscChunkedArrayQueue: available
2026-12-02 16:38:55,838 DEBUG [io.qua.ver.cor.run.VertxCoreRecorder] (main) Vertx has Native Transport Enabled: false
2026-12-02 16:38:55,935 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02 16:38:55,936 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02 16:38:55,940 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02 16:38:55,944 FINE  [jak.jso.spi.JsonProvider] (main) Checking system property jakarta.json.provider
2026-12-02 16:38:55,944 FINE  [jak.jso.spi.JsonProvider] (main) Checking ServiceLoader
2026-12-02 16:38:55,945 FINE  [jak.jso.spi.JsonProvider] (main) ServiceLoader loading Facility used; returning object [org.eclipse.parsson.JsonProviderImpl]
2026-12-02 16:38:56,068 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00226: Found incoming connectors: [smallrye-amqp, smallrye-jms]
2026-12-02 16:38:56,068 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00227: Found outgoing connectors: [smallrye-amqp, smallrye-jms]
2026-12-02 16:38:56,071 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00229: Channel manager initializing...
2026-12-02 16:38:56,150 WARN  [io.sma.rea.mes.jms] (main) Please add one of the additional mapping modules (-jsonb or -jackson) to be able to (de)serialize JSON messages.
2026-12-02 16:38:56,154 WARN  [io.sma.rea.mes.provider] (main) SRMSG00237: Use of @jakarta.inject.Named in Reactive Messaging is deprecated, use @io.smallrye.common.annotation.Identifier instead
2026-12-02 16:38:56,157 FINE  [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] INICIANDO A CONFIGURACAO DA CONNECTIONFACTORY..
2026-12-02 16:38:56,736 FINE  [br.gov.cai.sip.mq.con.MqSslContextFactory] (main) [MQ-SIPCS-AUDI][TLS] Certificado cliente carregado. Alias=dinamo hsm, Subject=CN=mtls.cli.sipcs.esteira.mq.des.caixa, O=Caixa Economica Federal, C=BR, SERIALNUMBER=00360305000104, Issuer=CN=AC Icptestes Sub, O=Caixa Economica Federal, C=BR, Validade=12/1/31, 5:05 PM
2026-12-02 16:38:56,749 INFO  [br.gov.cai.sip.mq.con.MqSslContextFactory] (main) [MQ-SIPCS-AUDI][TLS] SSLContext exclusivo criado com sucesso
2026-12-02 16:38:56,758 FINE  [cla.gov.cai.sip.mq.con.ConnectionFactoryQueen] (main) [MQ-SIPCS-AUDI][INFO] FINALIZANDO A CONFIGURACAO DA CONNECTIONFACTORY
2026-12-02 16:38:57,654 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00209: Beginning graph resolution, number of components detected: 1
2026-12-02 16:38:57,656 WARN  [io.sma.rea.mes.provider] (main) SRMSG00207: Some components are not connected to either downstream consumers or upstream producers:
	- OutgoingConnector{channel:'auditoria', attribute:'mp.messaging.outgoing.auditoria'} has no upstream

2026-12-02 16:38:57,657 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00210: Graph resolution completed in 2783248 ns
2026-12-02 16:38:57,657 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00235: Beginning materialization
2026-12-02 16:38:57,658 DEBUG [io.sma.rea.mes.provider] (main) SRMSG00236: Materialization completed in 5488 ns
2026-12-02 16:38:57,758 DEBUG [io.net.uti.NetUtil] (vert.x-eventloop-thread-0) -Djava.net.preferIPv4Stack: false
2026-12-02 16:38:57,760 DEBUG [io.net.uti.NetUtil] (vert.x-eventloop-thread-0) -Djava.net.preferIPv6Addresses: false
2026-12-02 16:38:57,761 DEBUG [io.net.uti.NetUtilInitializations] (vert.x-eventloop-thread-0) Loopback interface: lo (lo, 0:0:0:0:0:0:0:1%lo)
2026-12-02 16:38:57,762 DEBUG [io.net.uti.NetUtil] (vert.x-eventloop-thread-0) /proc/sys/net/core/somaxconn: 4096
2026-12-02 16:38:57,958 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.numHeapArenas: 2
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.numDirectArenas: 2
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.pageSize: 8192
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.maxOrder: 3
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.chunkSize: 65536
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.smallCacheSize: 256
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.normalCacheSize: 64
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.maxCachedBufferCapacity: 32768
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.cacheTrimInterval: 8192
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.cacheTrimIntervalMillis: 0
2026-12-02 16:38:57,959 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.useCacheForAllThreads: false
2026-12-02 16:38:57,960 DEBUG [io.net.buf.PooledByteBufAllocator] (vert.x-eventloop-thread-0) -Dio.netty.allocator.maxCachedByteBuffersPerChunk: 1023
2026-12-02 16:38:58,137 DEBUG [io.net.buf.ByteBufUtil] (vert.x-eventloop-thread-0) -Dio.netty.allocator.type: pooled
2026-12-02 16:38:58,137 DEBUG [io.net.buf.ByteBufUtil] (vert.x-eventloop-thread-0) -Dio.netty.threadLocalDirectBufferSize: 0
2026-12-02 16:38:58,137 DEBUG [io.net.buf.ByteBufUtil] (vert.x-eventloop-thread-0) -Dio.netty.maxThreadLocalCharBufferSize: 16384
2026-12-02 16:38:58,239 INFO  [io.quarkus] (main) sipcs-auditoria-produz 1.0.0.2 on JVM (powered by Quarkus 3.2.10.Final) started in 6.701s. Listening on: http://0.0.0.0:8080
2026-12-02 16:38:58,239 INFO  [io.quarkus] (main) Profile prod activated. 
2026-12-02 16:38:58,239 INFO  [io.quarkus] (main) Installed features: [caixa-auth-jwt, cdi, reactive-routes, rest-client, rest-client-jackson, resteasy, resteasy-jackson, security, smallrye-context-propagation, smallrye-fault-tolerance, smallrye-health, smallrye-jwt, smallrye-metrics, smallrye-openapi, smallrye-reactive-messaging, smallrye-reactive-messaging-amqp, swagger-ui, vertx]
