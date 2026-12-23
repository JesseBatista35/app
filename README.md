2026-12-22T21:02:21.3459885Z ##[section]Starting: Maven
2026-12-22T21:02:21.3464339Z ==============================================================================
2026-12-22T21:02:21.3464428Z Task         : Maven
2026-12-22T21:02:21.3464486Z Description  : Build, test, and deploy with Apache Maven
2026-12-22T21:02:21.3464555Z Version      : 4.225.0
2026-12-22T21:02:21.3464612Z Author       : Microsoft Corporation
2026-12-22T21:02:21.3464665Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/build/maven
2026-12-22T21:02:21.3464738Z ==============================================================================
2026-12-22T21:02:23.5144602Z [command]/opt/apache-maven/apache-maven-3.8.5/bin/mvn -version
2026-12-22T21:02:23.6598585Z Apache Maven 3.8.5 (3599d3414f046de2324203b78ddcf9b5e4388aa0)
2026-12-22T21:02:23.6608421Z Maven home: /opt/apache-maven/apache-maven-3.8.5
2026-12-22T21:02:23.6608668Z Java version: 1.8.0_221, vendor: Oracle Corporation, runtime: /usr/java/jdk1.8.0_221/jre
2026-12-22T21:02:23.6608841Z Default locale: pt_BR, platform encoding: UTF-8
2026-12-22T21:02:23.6609152Z OS name: "linux", version: "3.10.0-1062.9.1.el7.x86_64", arch: "amd64", family: "unix"
2026-12-22T21:02:23.6671038Z [command]/opt/apache-maven/apache-maven-3.8.5/bin/mvn -f /opt/ads-agent/_work/13754/s/siavl/pom.xml clean install -U -Dversao.sistema=0.1.0.2 -DskipTests=false
2026-12-22T21:02:24.3918533Z [INFO] Scanning for projects...
2026-12-22T21:02:24.4551388Z [WARNING] 
2026-12-22T21:02:24.4572698Z [WARNING] Some problems were encountered while building the effective model for br.gov.caixa.bsb.siavl:siavl-ejb:ejb:0.1.0.2
2026-12-22T21:02:24.4573293Z [WARNING] 'version' contains an expression but should be a constant. @ br.gov.caixa.bsb.siavl:siavl:${versao-siavl}, /opt/ads-agent/_work/13754/s/siavl/pom.xml, line 10, column 11
2026-12-22T21:02:24.4574026Z [WARNING] 'dependencyManagement.dependencies.dependency.(groupId:artifactId:type:classifier)' must be unique: junit:junit:jar -> version ${version.junit} vs (?) @ br.gov.caixa.bsb.siavl:siavl:${versao-siavl}, /opt/ads-agent/_work/13754/s/siavl/pom.xml, line 437, column 16
2026-12-22T21:02:24.4574786Z [WARNING] 'build.plugins.plugin.version' for org.apache.maven.plugins:maven-surefire-report-plugin is missing. @ br.gov.caixa.bsb.siavl:siavl-ejb:${versao-siavl}, /opt/ads-agent/_work/13754/s/siavl/ejb/pom.xml, line 334, column 13
2026-12-22T21:02:24.4575693Z [WARNING] 
2026-12-22T21:02:24.4576000Z [WARNING] Some problems were encountered while building the effective model for br.gov.caixa.bsb.siavl:siavl:pom:0.1.0.2
2026-12-22T21:02:24.4576514Z [WARNING] 'version' contains an expression but should be a constant. @ br.gov.caixa.bsb.siavl:siavl:${versao-siavl}, /opt/ads-agent/_work/13754/s/siavl/pom.xml, line 10, column 11
2026-12-22T21:02:24.4577115Z [WARNING] 'dependencyManagement.dependencies.dependency.(groupId:artifactId:type:classifier)' must be unique: junit:junit:jar -> version ${version.junit} vs (?) @ br.gov.caixa.bsb.siavl:siavl:${versao-siavl}, /opt/ads-agent/_work/13754/s/siavl/pom.xml, line 437, column 16
2026-12-22T21:02:24.4577502Z [WARNING] 
2026-12-22T21:02:24.4577795Z [WARNING] It is highly recommended to fix these problems because they threaten the stability of your build.
2026-12-22T21:02:24.4578217Z [WARNING] 
2026-12-22T21:02:24.4579605Z [WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
2026-12-22T21:02:24.4579810Z [WARNING] 
2026-12-22T21:02:24.4583384Z [INFO] ------------------------------------------------------------------------
2026-12-22T21:02:24.4583645Z [INFO] Reactor Build Order:
2026-12-22T21:02:24.4583844Z [INFO] 
2026-12-22T21:02:24.4588728Z [INFO] siavl                                                              [pom]
2026-12-22T21:02:24.4589054Z [INFO] siavl-ejb                                                          [ejb]
2026-12-22T21:02:24.4589755Z [INFO] siavl-web                                                          [war]
2026-12-22T21:02:24.4590095Z [INFO] siavl-api                                                          [war]
2026-12-22T21:02:24.4590668Z [INFO] siavl-api-internet                                                 [war]
2026-12-22T21:02:24.4591331Z [INFO] siavl-ear                                                          [ear]
2026-12-22T21:02:24.4644617Z [INFO] 
2026-12-22T21:02:24.4645201Z [INFO] --------------------< br.gov.caixa.bsb.siavl:siavl >--------------------
2026-12-22T21:02:24.4645510Z [INFO] Building siavl 0.1.0.2                                             [1/6]
2026-12-22T21:02:24.4645900Z [INFO] --------------------------------[ pom ]---------------------------------
2026-12-22T21:02:24.5000119Z [INFO] 
2026-12-22T21:02:24.5000929Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl ---
2026-12-22T21:02:24.5492448Z [INFO] 
2026-12-22T21:02:24.5493129Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl ---
2026-12-22T21:02:24.6046686Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl/0.1.0.2/siavl-0.1.0.2.pom
2026-12-22T21:02:24.6170133Z [INFO] 
2026-12-22T21:02:24.6170892Z [INFO] ------------------< br.gov.caixa.bsb.siavl:siavl-ejb >------------------
2026-12-22T21:02:24.6171416Z [INFO] Building siavl-ejb 0.1.0.2                                         [2/6]
2026-12-22T21:02:24.6172252Z [INFO] --------------------------------[ ejb ]---------------------------------
2026-12-22T21:02:24.8341738Z Downloading from Nexus Caixa: http://binario.caixa:8081/repository/caixa-group-br/org/apache/maven/plugins/maven-surefire-report-plugin/maven-metadata.xml
2026-12-22T21:02:24.9993437Z Progress (1): 2.6 kB
2026-12-22T21:02:24.9995260Z                     
2026-12-22T21:02:24.9995930Z Downloaded from Nexus Caixa: http://binario.caixa:8081/repository/caixa-group-br/org/apache/maven/plugins/maven-surefire-report-plugin/maven-metadata.xml (2.6 kB at 16 kB/s)
2026-12-22T21:02:25.6308873Z [WARNING] The artifact org.apache.commons:commons-io:jar:1.3.2 has been relocated to commons-io:commons-io:jar:1.3.2: https://issues.sonatype.org/browse/MVNCENTRAL-244
2026-12-22T21:02:25.6390362Z [INFO] 
2026-12-22T21:02:25.6441813Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl-ejb ---
2026-12-22T21:02:25.6444205Z [INFO] Deleting /opt/ads-agent/_work/13754/s/siavl/ejb/target
2026-12-22T21:02:25.8040296Z [INFO] 
2026-12-22T21:02:25.8041192Z [INFO] --- jacoco-maven-plugin:0.8.8:prepare-agent (default) @ siavl-ejb ---
2026-12-22T21:02:25.8548183Z [INFO] argLine set to -javaagent:/opt/ads-agent/.m2/repository/org/jacoco/org.jacoco.agent/0.8.8/org.jacoco.agent-0.8.8-runtime.jar=destfile=/opt/ads-agent/_work/13754/s/siavl/ejb/target/jacoco.exec,append=true
2026-12-22T21:02:25.8548841Z [INFO] 
2026-12-22T21:02:25.8549377Z [INFO] --- jacoco-maven-plugin:0.8.8:prepare-agent (jacoco-initialize) @ siavl-ejb ---
2026-12-22T21:02:25.8568147Z [INFO] argLine set to -javaagent:/opt/ads-agent/.m2/repository/org/jacoco/org.jacoco.agent/0.8.8/org.jacoco.agent-0.8.8-runtime.jar=destfile=/opt/ads-agent/_work/13754/s/siavl/ejb/target/jacoco.exec,append=true
2026-12-22T21:02:25.8568850Z [INFO] 
2026-12-22T21:02:25.8569247Z [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ siavl-ejb ---
2026-12-22T21:02:25.9068529Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:25.9107096Z [INFO] Copying 16 resources
2026-12-22T21:02:25.9142843Z [INFO] 
2026-12-22T21:02:25.9151448Z [INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ siavl-ejb ---
2026-12-22T21:02:26.1878063Z [INFO] Compiling 754 source files to /opt/ads-agent/_work/13754/s/siavl/ejb/target/classes
2026-12-22T21:02:32.2433498Z [INFO] 
2026-12-22T21:02:32.2438387Z [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ siavl-ejb ---
2026-12-22T21:02:32.2447499Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:32.2448252Z [INFO] Copying 2 resources
2026-12-22T21:02:32.2448579Z [INFO] 
2026-12-22T21:02:32.2448978Z [INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ siavl-ejb ---
2026-12-22T21:02:32.2515993Z [INFO] Compiling 87 source files to /opt/ads-agent/_work/13754/s/siavl/ejb/target/test-classes
2026-12-22T21:02:33.8197515Z [INFO] 
2026-12-22T21:02:33.8199003Z [INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ siavl-ejb ---
2026-12-22T21:02:34.1034353Z [INFO] 
2026-12-22T21:02:34.1035039Z [INFO] -------------------------------------------------------
2026-12-22T21:02:34.1035375Z [INFO]  T E S T S
2026-12-22T21:02:34.1035690Z [INFO] -------------------------------------------------------
2026-12-22T21:02:34.8018625Z [INFO] Running br.gov.caixa.bsb.siavl.test.OptinStatusEJBTest
2026-12-22T21:02:34.8629125Z [INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.047 s - in br.gov.caixa.bsb.siavl.test.OptinStatusEJBTest
2026-12-22T21:02:34.8689559Z [INFO] Running br.gov.caixa.bsb.siavl.test.StatusOptinDTOTest
2026-12-22T21:02:34.8690647Z [INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in br.gov.caixa.bsb.siavl.test.StatusOptinDTOTest
2026-12-22T21:02:34.8691194Z [INFO] Running br.gov.caixa.bsb.siavl.test.AtendimentoTest
2026-12-22T21:02:35.2403959Z dez 22, 2026 6:02:35 PM org.hibernate.validator.internal.util.Version <clinit>
2026-12-22T21:02:35.2404506Z INFO: HV000001: Hibernate Validator 5.4.1.Final
2026-12-22T21:02:35.4659762Z [INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.593 s - in br.gov.caixa.bsb.siavl.test.AtendimentoTest
2026-12-22T21:02:35.4704048Z [INFO] Running br.gov.caixa.bsb.siavl.test.FilaAtendimentoTest
2026-12-22T21:02:35.6428434Z [INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.172 s - in br.gov.caixa.bsb.siavl.test.FilaAtendimentoTest
2026-12-22T21:02:35.6538278Z [INFO] Running br.gov.caixa.bsb.siavl.test.NegocioTest
2026-12-22T21:02:36.3774504Z [INFO] Tests run: 32, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.73 s - in br.gov.caixa.bsb.siavl.test.NegocioTest
2026-12-22T21:02:36.3830343Z [INFO] Running br.gov.caixa.bsb.siavl.test.SigmsEJBEnviaMensagensAtivasTest
2026-12-22T21:02:36.4064064Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4064779Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4065280Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4066092Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4066635Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4067063Z 	at br.gov.caixa.bsb.siavl.service.GaleriaArquivoEJB.<clinit>(GaleriaArquivoEJB.java:66)
2026-12-22T21:02:36.4067638Z 	at sun.reflect.GeneratedSerializationConstructorAccessor39.newInstance(Unknown Source)
2026-12-22T21:02:36.4068013Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4068387Z 	at org.objenesis.instantiator.sun.SunReflectionFactoryInstantiator.newInstance(SunReflectionFactoryInstantiator.java:45)
2026-12-22T21:02:36.4068694Z 	at org.objenesis.ObjenesisBase.newInstance(ObjenesisBase.java:73)
2026-12-22T21:02:36.4069012Z 	at org.mockito.internal.creation.instance.ObjenesisInstantiator.newInstance(ObjenesisInstantiator.java:14)
2026-12-22T21:02:36.4069368Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.createProxy(ClassImposterizer.java:144)
2026-12-22T21:02:36.4069791Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:59)
2026-12-22T21:02:36.4070158Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:50)
2026-12-22T21:02:36.4070593Z 	at org.powermock.api.mockito.repackaged.CglibMockMaker.createMock(CglibMockMaker.java:25)
2026-12-22T21:02:36.4071416Z 	at org.powermock.api.mockito.internal.mockmaker.PowerMockMaker.createMock(PowerMockMaker.java:47)
2026-12-22T21:02:36.4071862Z 	at org.mockito.internal.util.MockUtil.createMock(MockUtil.java:33)
2026-12-22T21:02:36.4072170Z 	at org.mockito.internal.MockitoCore.mock(MockitoCore.java:59)
2026-12-22T21:02:36.4072455Z 	at org.mockito.Mockito.mock(Mockito.java:1285)
2026-12-22T21:02:36.4072793Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:33)
2026-12-22T21:02:36.4073209Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:16)
2026-12-22T21:02:36.4073627Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.createMockFor(DefaultAnnotationEngine.java:43)
2026-12-22T21:02:36.4074030Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.process(DefaultAnnotationEngine.java:66)
2026-12-22T21:02:36.4074401Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processIndependentAnnotations(InjectingAnnotationEngine.java:71)
2026-12-22T21:02:36.4074818Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:55)
2026-12-22T21:02:36.4075191Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4075653Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4076036Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4076393Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4076702Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4076993Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4077451Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4077786Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4078129Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4078499Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4078790Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4079134Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4079497Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4079841Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4080188Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4080512Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4080868Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4081240Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4081649Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4082004Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4082340Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4082495Z 
2026-12-22T21:02:36.4089859Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4090393Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4090855Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4091297Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4091974Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4092473Z 	at br.gov.caixa.bsb.siavl.service.GaleriaArquivoEJB.<clinit>(GaleriaArquivoEJB.java:188)
2026-12-22T21:02:36.4092816Z 	at sun.reflect.GeneratedSerializationConstructorAccessor39.newInstance(Unknown Source)
2026-12-22T21:02:36.4093174Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4093554Z 	at org.objenesis.instantiator.sun.SunReflectionFactoryInstantiator.newInstance(SunReflectionFactoryInstantiator.java:45)
2026-12-22T21:02:36.4094109Z 	at org.objenesis.ObjenesisBase.newInstance(ObjenesisBase.java:73)
2026-12-22T21:02:36.4094481Z 	at org.mockito.internal.creation.instance.ObjenesisInstantiator.newInstance(ObjenesisInstantiator.java:14)
2026-12-22T21:02:36.4094907Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.createProxy(ClassImposterizer.java:144)
2026-12-22T21:02:36.4095281Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:59)
2026-12-22T21:02:36.4095643Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:50)
2026-12-22T21:02:36.4096012Z 	at org.powermock.api.mockito.repackaged.CglibMockMaker.createMock(CglibMockMaker.java:25)
2026-12-22T21:02:36.4096386Z 	at org.powermock.api.mockito.internal.mockmaker.PowerMockMaker.createMock(PowerMockMaker.java:47)
2026-12-22T21:02:36.4096735Z 	at org.mockito.internal.util.MockUtil.createMock(MockUtil.java:33)
2026-12-22T21:02:36.4097046Z 	at org.mockito.internal.MockitoCore.mock(MockitoCore.java:59)
2026-12-22T21:02:36.4097462Z 	at org.mockito.Mockito.mock(Mockito.java:1285)
2026-12-22T21:02:36.4097806Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:33)
2026-12-22T21:02:36.4098207Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:16)
2026-12-22T21:02:36.4098609Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.createMockFor(DefaultAnnotationEngine.java:43)
2026-12-22T21:02:36.4099001Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.process(DefaultAnnotationEngine.java:66)
2026-12-22T21:02:36.4099431Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processIndependentAnnotations(InjectingAnnotationEngine.java:71)
2026-12-22T21:02:36.4099866Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:55)
2026-12-22T21:02:36.4100233Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4100603Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4101006Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4101369Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4101731Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4102069Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4102379Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4102687Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4103008Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4103332Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4103638Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4103984Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4104341Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4104684Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4105148Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4105523Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4105820Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4106162Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4106475Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4106782Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4107091Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4107340Z 
2026-12-22T21:02:36.4126153Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4126678Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4127560Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4127914Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4128150Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4128467Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4128668Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4128915Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4129238Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4129535Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4129800Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4130130Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4130354Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4130650Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4130970Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4131278Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4131645Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4131963Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4132298Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4132537Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4132770Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4133099Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4133343Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4133684Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4134186Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4134589Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4134884Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4135159Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4135440Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4135676Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4135963Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4136233Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4136471Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4136746Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4136930Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4137103Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4137396Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4137699Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4137899Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4138185Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4138492Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4138754Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4139022Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4139306Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4139505Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4139721Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4139863Z 
2026-12-22T21:02:36.4532030Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4534348Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4534934Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4535539Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4536671Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4537571Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4538003Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4538457Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4538885Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4539276Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4539693Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4540148Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4540944Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4541565Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4542081Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4542583Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4543086Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4543563Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4544030Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4544556Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4545037Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4545505Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4545973Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4546408Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4546839Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4547391Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4547828Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4548277Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4548674Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4549062Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4549406Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4549802Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4550199Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4550597Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4550983Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4551374Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4551801Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4552285Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4552747Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4553203Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4553662Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4554101Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4554725Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4555215Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4555642Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4556255Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4556570Z 
2026-12-22T21:02:36.4556881Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4557548Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4558080Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4558528Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4559043Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4559492Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4559879Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4560283Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4560724Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4561130Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4561569Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4562053Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4562484Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4562959Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4563479Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4563944Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4564591Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4565079Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4565599Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4566101Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4566578Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4567040Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4567691Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4568170Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4568628Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4569146Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4569554Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4570011Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4570420Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4571058Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4571460Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4571932Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4572321Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4572813Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4573201Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4573646Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4574098Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4574574Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4575032Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4575443Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4575845Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4576238Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4576667Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4577084Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4577543Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4577919Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4578584Z 
2026-12-22T21:02:36.4579077Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4579617Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4580173Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4580596Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4581022Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4581389Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4581726Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4582087Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4582479Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4582860Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4583260Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4583731Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4584142Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4584575Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4585051Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4585500Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4585943Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4586882Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4587689Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4587945Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4588202Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4588440Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4588677Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4588912Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4589155Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4589370Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4589585Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4589804Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4590009Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4590216Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4590409Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4590591Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4590777Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4590962Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4591245Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4591428Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4591629Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4591839Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4592066Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4592285Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4592499Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4592707Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4592922Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4593142Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4593354Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4593554Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4593650Z 
2026-12-22T21:02:36.4593807Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4594149Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4594435Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4594659Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4594998Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4595200Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4595448Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4595650Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4595878Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4596121Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4596390Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4596627Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4596913Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4597406Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4597704Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4597953Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4598346Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4598600Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4598846Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4599088Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4599324Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4599667Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4599907Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4600144Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4600378Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4600637Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4600850Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4601075Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4601287Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4601487Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4601679Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4601858Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4602044Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4602285Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4602470Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4602648Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4602845Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4603138Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4603385Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4603593Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4603809Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4604021Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4604239Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4604558Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4604768Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4604969Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4605063Z 
2026-12-22T21:02:36.4605214Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4605487Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4605778Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4606001Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4606219Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4606422Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4606596Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4606788Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4607011Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4607406Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4607766Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4608076Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4608389Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4608661Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4609007Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4609328Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4609577Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4609822Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4610108Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4610362Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4610676Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4611090Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4611508Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4611785Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4612021Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4612231Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4612445Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4612671Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4612879Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4613092Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4613288Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4613472Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4613668Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4613853Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4614035Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4614213Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4614411Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4614619Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4614826Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4615032Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4615247Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4615452Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4615706Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4616006Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4616294Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4616563Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4616695Z 
2026-12-22T21:02:36.4616939Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.4617378Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4617699Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.4617926Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.4618154Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.4618352Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:36.4618533Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.4618732Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.4618954Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.4619198Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.4619478Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:36.4619797Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:36.4620058Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:36.4620298Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:36.4620659Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:36.4621005Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:36.4621250Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4621489Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4621746Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:36.4622084Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:36.4622321Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:36.4622551Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:36.4622792Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:36.4623023Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:36.4623256Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:36.4623463Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:36.4623684Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:36.4623903Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:36.4624104Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:36.4624300Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:36.4624549Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:36.4624731Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:36.4624914Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:36.4625093Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:36.4625278Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:36.4625451Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:36.4625654Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:36.4625878Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:36.4626194Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.4626404Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.4626622Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.4626833Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.4627046Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.4627454Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.4627712Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.4627954Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.4628083Z 
2026-12-22T21:02:36.4628420Z [INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.072 s - in br.gov.caixa.bsb.siavl.test.SigmsEJBEnviaMensagensAtivasTest
2026-12-22T21:02:36.4628620Z [INFO] Running br.gov.caixa.bsb.siavl.test.SibkoEJBTest
2026-12-22T21:02:36.8729266Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.8768027Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8768435Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8768703Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.8780215Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.8780704Z 	at br.gov.caixa.bsb.siavl.service.SibkoEJB.<clinit>(SibkoEJB.java:64)
2026-12-22T21:02:36.8781174Z 	at java.lang.Class.forName0(Native Method)
2026-12-22T21:02:36.8781401Z 	at java.lang.Class.forName(Class.java:264)
2026-12-22T21:02:36.8781580Z 	at javassist.runtime.Desc.getClassObject(Desc.java:43)
2026-12-22T21:02:36.8781757Z 	at javassist.runtime.Desc.getClassType(Desc.java:152)
2026-12-22T21:02:36.8782027Z 	at javassist.runtime.Desc.getType(Desc.java:122)
2026-12-22T21:02:36.8782189Z 	at javassist.runtime.Desc.getType(Desc.java:78)
2026-12-22T21:02:36.8782371Z 	at br.gov.caixa.bsb.siavl.test.SibkoEJBTest.<init>(SibkoEJBTest.java:50)
2026-12-22T21:02:36.8782551Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.8782758Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.8782982Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.8783184Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.8783417Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTestInstance(PowerMockJUnit44RunnerDelegateImpl.java:187)
2026-12-22T21:02:36.8783684Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTest(PowerMockJUnit44RunnerDelegateImpl.java:172)
2026-12-22T21:02:36.8783967Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.invokeTestMethod(PowerMockJUnit44RunnerDelegateImpl.java:194)
2026-12-22T21:02:36.8784230Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.runMethods(PowerMockJUnit44RunnerDelegateImpl.java:147)
2026-12-22T21:02:36.8784496Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl$1.run(PowerMockJUnit44RunnerDelegateImpl.java:121)
2026-12-22T21:02:36.8784724Z 	at org.junit.internal.runners.ClassRoadie.runUnprotected(ClassRoadie.java:33)
2026-12-22T21:02:36.8784919Z 	at org.junit.internal.runners.ClassRoadie.runProtected(ClassRoadie.java:45)
2026-12-22T21:02:36.8785191Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.run(PowerMockJUnit44RunnerDelegateImpl.java:123)
2026-12-22T21:02:36.8785452Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:36.8785698Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:36.8785916Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:36.8786584Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.8786914Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.8787531Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.8788003Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.8788346Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.8788710Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.8789032Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.8789260Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.8789348Z 
2026-12-22T21:02:36.8789501Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.8789837Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8790130Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8790368Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.8790666Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.8790868Z 	at br.gov.caixa.bsb.siavl.service.SibkoEJB.<clinit>(SibkoEJB.java:65)
2026-12-22T21:02:36.8791035Z 	at java.lang.Class.forName0(Native Method)
2026-12-22T21:02:36.8791185Z 	at java.lang.Class.forName(Class.java:264)
2026-12-22T21:02:36.8791346Z 	at javassist.runtime.Desc.getClassObject(Desc.java:43)
2026-12-22T21:02:36.8791514Z 	at javassist.runtime.Desc.getClassType(Desc.java:152)
2026-12-22T21:02:36.8791683Z 	at javassist.runtime.Desc.getType(Desc.java:122)
2026-12-22T21:02:36.8791842Z 	at javassist.runtime.Desc.getType(Desc.java:78)
2026-12-22T21:02:36.8792023Z 	at br.gov.caixa.bsb.siavl.test.SibkoEJBTest.<init>(SibkoEJBTest.java:50)
2026-12-22T21:02:36.8792202Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.8792396Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.8792623Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.8792826Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.8793054Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTestInstance(PowerMockJUnit44RunnerDelegateImpl.java:187)
2026-12-22T21:02:36.8793408Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTest(PowerMockJUnit44RunnerDelegateImpl.java:172)
2026-12-22T21:02:36.8793681Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.invokeTestMethod(PowerMockJUnit44RunnerDelegateImpl.java:194)
2026-12-22T21:02:36.8793948Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.runMethods(PowerMockJUnit44RunnerDelegateImpl.java:147)
2026-12-22T21:02:36.8794205Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl$1.run(PowerMockJUnit44RunnerDelegateImpl.java:121)
2026-12-22T21:02:36.8794429Z 	at org.junit.internal.runners.ClassRoadie.runUnprotected(ClassRoadie.java:33)
2026-12-22T21:02:36.8794616Z 	at org.junit.internal.runners.ClassRoadie.runProtected(ClassRoadie.java:45)
2026-12-22T21:02:36.8794834Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.run(PowerMockJUnit44RunnerDelegateImpl.java:123)
2026-12-22T21:02:36.8795078Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:36.8795453Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:36.8795765Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:36.8795962Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.8796277Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.8796637Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.8796963Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.8797430Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.8797778Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.8798119Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.8798445Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.8798592Z 
2026-12-22T21:02:36.8798832Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.8799252Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8799692Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8800051Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.8800283Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.8800485Z 	at br.gov.caixa.bsb.siavl.service.SibkoEJB.<clinit>(SibkoEJB.java:66)
2026-12-22T21:02:36.8800661Z 	at java.lang.Class.forName0(Native Method)
2026-12-22T21:02:36.8800806Z 	at java.lang.Class.forName(Class.java:264)
2026-12-22T21:02:36.8800963Z 	at javassist.runtime.Desc.getClassObject(Desc.java:43)
2026-12-22T21:02:36.8801131Z 	at javassist.runtime.Desc.getClassType(Desc.java:152)
2026-12-22T21:02:36.8801294Z 	at javassist.runtime.Desc.getType(Desc.java:122)
2026-12-22T21:02:36.8801450Z 	at javassist.runtime.Desc.getType(Desc.java:78)
2026-12-22T21:02:36.8801621Z 	at br.gov.caixa.bsb.siavl.test.SibkoEJBTest.<init>(SibkoEJBTest.java:50)
2026-12-22T21:02:36.8801802Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.8801992Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.8802207Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.8802460Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.8802696Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTestInstance(PowerMockJUnit44RunnerDelegateImpl.java:187)
2026-12-22T21:02:36.8803024Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTest(PowerMockJUnit44RunnerDelegateImpl.java:172)
2026-12-22T21:02:36.8803289Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.invokeTestMethod(PowerMockJUnit44RunnerDelegateImpl.java:194)
2026-12-22T21:02:36.8803553Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.runMethods(PowerMockJUnit44RunnerDelegateImpl.java:147)
2026-12-22T21:02:36.8803808Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl$1.run(PowerMockJUnit44RunnerDelegateImpl.java:121)
2026-12-22T21:02:36.8804029Z 	at org.junit.internal.runners.ClassRoadie.runUnprotected(ClassRoadie.java:33)
2026-12-22T21:02:36.8804218Z 	at org.junit.internal.runners.ClassRoadie.runProtected(ClassRoadie.java:45)
2026-12-22T21:02:36.8804542Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.run(PowerMockJUnit44RunnerDelegateImpl.java:123)
2026-12-22T21:02:36.8804846Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:36.8805093Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:36.8805312Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:36.8805508Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.8805714Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.8805923Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.8806125Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.8806334Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.8806547Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.8806746Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.8806936Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.8807017Z 
2026-12-22T21:02:36.8807181Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.8807589Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8807877Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8808096Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.8808322Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.8808596Z 	at br.gov.caixa.bsb.siavl.service.SibkoEJB.<clinit>(SibkoEJB.java:67)
2026-12-22T21:02:36.8808905Z 	at java.lang.Class.forName0(Native Method)
2026-12-22T21:02:36.8809092Z 	at java.lang.Class.forName(Class.java:264)
2026-12-22T21:02:36.8809253Z 	at javassist.runtime.Desc.getClassObject(Desc.java:43)
2026-12-22T21:02:36.8809422Z 	at javassist.runtime.Desc.getClassType(Desc.java:152)
2026-12-22T21:02:36.8809585Z 	at javassist.runtime.Desc.getType(Desc.java:122)
2026-12-22T21:02:36.8809743Z 	at javassist.runtime.Desc.getType(Desc.java:78)
2026-12-22T21:02:36.8810001Z 	at br.gov.caixa.bsb.siavl.test.SibkoEJBTest.<init>(SibkoEJBTest.java:50)
2026-12-22T21:02:36.8810184Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.8810374Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.8810613Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.8810919Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.8811205Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTestInstance(PowerMockJUnit44RunnerDelegateImpl.java:187)
2026-12-22T21:02:36.8811491Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTest(PowerMockJUnit44RunnerDelegateImpl.java:172)
2026-12-22T21:02:36.8811817Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.invokeTestMethod(PowerMockJUnit44RunnerDelegateImpl.java:194)
2026-12-22T21:02:36.8812082Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.runMethods(PowerMockJUnit44RunnerDelegateImpl.java:147)
2026-12-22T21:02:36.8812346Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl$1.run(PowerMockJUnit44RunnerDelegateImpl.java:121)
2026-12-22T21:02:36.8812646Z 	at org.junit.internal.runners.ClassRoadie.runUnprotected(ClassRoadie.java:33)
2026-12-22T21:02:36.8812882Z 	at org.junit.internal.runners.ClassRoadie.runProtected(ClassRoadie.java:45)
2026-12-22T21:02:36.8813104Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.run(PowerMockJUnit44RunnerDelegateImpl.java:123)
2026-12-22T21:02:36.8813400Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:36.8813663Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:36.8813879Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:36.8814076Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.8814286Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.8814495Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.8814700Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.8814905Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.8815116Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.8815316Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.8815502Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.8815593Z 
2026-12-22T21:02:36.8815742Z dez 22, 2026 6:02:36 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:36.8816008Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8816284Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:36.8816506Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:36.8816727Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:36.8816922Z 	at br.gov.caixa.bsb.siavl.service.SibkoEJB.<clinit>(SibkoEJB.java:68)
2026-12-22T21:02:36.8817168Z 	at java.lang.Class.forName0(Native Method)
2026-12-22T21:02:36.8817479Z 	at java.lang.Class.forName(Class.java:264)
2026-12-22T21:02:36.8817647Z 	at javassist.runtime.Desc.getClassObject(Desc.java:43)
2026-12-22T21:02:36.8817815Z 	at javassist.runtime.Desc.getClassType(Desc.java:152)
2026-12-22T21:02:36.8818012Z 	at javassist.runtime.Desc.getType(Desc.java:122)
2026-12-22T21:02:36.8818215Z 	at javassist.runtime.Desc.getType(Desc.java:78)
2026-12-22T21:02:36.8818396Z 	at br.gov.caixa.bsb.siavl.test.SibkoEJBTest.<init>(SibkoEJBTest.java:50)
2026-12-22T21:02:36.8818580Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:36.8818768Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:36.8818981Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:36.8819180Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:36.8819406Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTestInstance(PowerMockJUnit44RunnerDelegateImpl.java:187)
2026-12-22T21:02:36.8819736Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.createTest(PowerMockJUnit44RunnerDelegateImpl.java:172)
2026-12-22T21:02:36.8819996Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.invokeTestMethod(PowerMockJUnit44RunnerDelegateImpl.java:194)
2026-12-22T21:02:36.8820329Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.runMethods(PowerMockJUnit44RunnerDelegateImpl.java:147)
2026-12-22T21:02:36.8820622Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl$1.run(PowerMockJUnit44RunnerDelegateImpl.java:121)
2026-12-22T21:02:36.8820843Z 	at org.junit.internal.runners.ClassRoadie.runUnprotected(ClassRoadie.java:33)
2026-12-22T21:02:36.8821030Z 	at org.junit.internal.runners.ClassRoadie.runProtected(ClassRoadie.java:45)
2026-12-22T21:02:36.8821245Z 	at org.powermock.modules.junit4.internal.impl.PowerMockJUnit44RunnerDelegateImpl.run(PowerMockJUnit44RunnerDelegateImpl.java:123)
2026-12-22T21:02:36.8821490Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:36.8821735Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:36.8821954Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:36.8822150Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:36.8822351Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:36.8822556Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:36.8822758Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:36.8823038Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:36.8823262Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:36.8823464Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:36.8823658Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:36.8823741Z 
2026-12-22T21:02:37.0879424Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB criarPendenciaMiniApp
2026-12-22T21:02:37.0880160Z INFORMAÇÕES: Iniciando criação de pendência no Backoffice - Pós-Venda (SIBKO)
2026-12-22T21:02:37.0898722Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB criarPendenciaMiniApp
2026-12-22T21:02:37.0899340Z INFORMAÇÕES: finalizando criação de pendência no Backoffice - Pós-Venda (SIBKO)
2026-12-22T21:02:37.1001478Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB criarPendenciaMiniApp
2026-12-22T21:02:37.1002089Z INFORMAÇÕES: Iniciando criação de pendência no Backoffice - Pós-Venda (SIBKO)
2026-12-22T21:02:37.1002440Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB criarPendenciaMiniApp
2026-12-22T21:02:37.1002834Z INFORMAÇÕES: Demanda já existente no Backoffice - Pós-Venda (SIBKO)
2026-12-22T21:02:37.3832558Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB consultaDemanda
2026-12-22T21:02:37.3833253Z INFORMAÇÕES: -> Iniciando buscarPendenciasAtendimentoNota 
2026-12-22T21:02:37.3835035Z dez 22, 2026 6:02:37 PM br.gov.caixa.bsb.siavl.service.SibkoEJB consultaDemanda
2026-12-22T21:02:37.3835348Z INFORMAÇÕES: -> Iniciando buscarPendenciasAtendimentoNota 
2026-12-22T21:02:37.3879716Z [INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.933 s - in br.gov.caixa.bsb.siavl.test.SibkoEJBTest
2026-12-22T21:02:37.3880173Z [INFO] Running br.gov.caixa.bsb.siavl.test.ControleCreditosTest
2026-12-22T21:02:37.4905299Z java.text.ParseException: Unparseable date: "7"
2026-12-22T21:02:37.4921692Z 	at java.text.DateFormat.parse(DateFormat.java:366)
2026-12-22T21:02:37.4922036Z 	at br.gov.caixa.bsb.siavl.dto.RelatorioEnvioMensagemSinteticoDTO.retornaDate(RelatorioEnvioMensagemSinteticoDTO.java:141)
2026-12-22T21:02:37.4922460Z 	at br.gov.caixa.bsb.siavl.dto.RelatorioEnvioMensagemSinteticoDTO.converteObjetoParaMensagens(RelatorioEnvioMensagemSinteticoDTO.java:101)
2026-12-22T21:02:37.4923325Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB.criaRelatorioSinteticoExcelPush(ControleCreditosEJB.java:340)
2026-12-22T21:02:37.4923681Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50.CGLIB$criaRelatorioSinteticoExcelPush$26(<generated>)
2026-12-22T21:02:37.4924062Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50$$FastClassByMockitoWithCGLIB$$706fe466.invoke(<generated>)
2026-12-22T21:02:37.4924404Z 	at org.mockito.cglib.proxy.MethodProxy.invokeSuper(MethodProxy.java:216)
2026-12-22T21:02:37.4924758Z 	at org.powermock.api.mockito.repackaged.DelegatingMockitoMethodProxy.invokeSuper(DelegatingMockitoMethodProxy.java:20)
2026-12-22T21:02:37.4925167Z 	at org.mockito.internal.invocation.realmethod.DefaultRealMethod.invoke(DefaultRealMethod.java:21)
2026-12-22T21:02:37.4925560Z 	at org.mockito.internal.invocation.realmethod.CleanTraceRealMethod.invoke(CleanTraceRealMethod.java:30)
2026-12-22T21:02:37.4925914Z 	at org.mockito.internal.invocation.InvocationImpl.callRealMethod(InvocationImpl.java:112)
2026-12-22T21:02:37.4926248Z 	at org.mockito.internal.stubbing.answers.CallsRealMethods.answer(CallsRealMethods.java:41)
2026-12-22T21:02:37.4926588Z 	at org.mockito.internal.handler.MockHandlerImpl.handle(MockHandlerImpl.java:93)
2026-12-22T21:02:37.4926913Z 	at org.mockito.internal.handler.NullResultGuardian.handle(NullResultGuardian.java:29)
2026-12-22T21:02:37.4927363Z 	at org.mockito.internal.handler.InvocationNotifierHandler.handle(InvocationNotifierHandler.java:38)
2026-12-22T21:02:37.4927632Z 	at org.powermock.api.mockito.repackaged.MethodInterceptorFilter.intercept(MethodInterceptorFilter.java:60)
2026-12-22T21:02:37.4927885Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50.criaRelatorioSinteticoExcelPush(<generated>)
2026-12-22T21:02:37.4928147Z 	at br.gov.caixa.bsb.siavl.test.ControleCreditosTest.deve_criar_relatorio_sintetico_excel_push(ControleCreditosTest.java:396)
2026-12-22T21:02:37.4928386Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:37.4928593Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:37.4928826Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:37.4929035Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:37.4929245Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:37.4929474Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:37.4929699Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:37.4929923Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:37.4930136Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:37.4930353Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:37.4930588Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:37.4930798Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:37.4931000Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:37.4931208Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:37.4931411Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:37.4931612Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:37.4931810Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:37.4932026Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:37.4932252Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:37.4932569Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:37.4932841Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:37.4933077Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:37.4933303Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:37.4933534Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:37.4933820Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:37.4934056Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:37.4934266Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:37.6754223Z java.text.ParseException: Unparseable date: "7"
2026-12-22T21:02:37.6754601Z 	at java.text.DateFormat.parse(DateFormat.java:366)
2026-12-22T21:02:37.6754883Z 	at br.gov.caixa.bsb.siavl.dto.RelatorioEnvioMensagemSinteticoDTO.retornaDate(RelatorioEnvioMensagemSinteticoDTO.java:141)
2026-12-22T21:02:37.6755183Z 	at br.gov.caixa.bsb.siavl.dto.RelatorioEnvioMensagemSinteticoDTO.converteObjetoParaMensagens(RelatorioEnvioMensagemSinteticoDTO.java:101)
2026-12-22T21:02:37.6755453Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB.criaRelatorioSinteticoExcel(ControleCreditosEJB.java:302)
2026-12-22T21:02:37.6755707Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50.CGLIB$criaRelatorioSinteticoExcel$25(<generated>)
2026-12-22T21:02:37.6755959Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50$$FastClassByMockitoWithCGLIB$$706fe466.invoke(<generated>)
2026-12-22T21:02:37.6756194Z 	at org.mockito.cglib.proxy.MethodProxy.invokeSuper(MethodProxy.java:216)
2026-12-22T21:02:37.6794118Z 	at org.powermock.api.mockito.repackaged.DelegatingMockitoMethodProxy.invokeSuper(DelegatingMockitoMethodProxy.java:20)
2026-12-22T21:02:37.6796984Z 	at org.mockito.internal.invocation.realmethod.DefaultRealMethod.invoke(DefaultRealMethod.java:21)
2026-12-22T21:02:37.6798420Z 	at org.mockito.internal.invocation.realmethod.CleanTraceRealMethod.invoke(CleanTraceRealMethod.java:30)
2026-12-22T21:02:37.6799789Z 	at org.mockito.internal.invocation.InvocationImpl.callRealMethod(InvocationImpl.java:112)
2026-12-22T21:02:37.6800165Z 	at org.mockito.internal.stubbing.answers.CallsRealMethods.answer(CallsRealMethods.java:41)
2026-12-22T21:02:37.6800513Z 	at org.mockito.internal.handler.MockHandlerImpl.handle(MockHandlerImpl.java:93)
2026-12-22T21:02:37.6800837Z 	at org.mockito.internal.handler.NullResultGuardian.handle(NullResultGuardian.java:29)
2026-12-22T21:02:37.6801163Z 	at org.mockito.internal.handler.InvocationNotifierHandler.handle(InvocationNotifierHandler.java:38)
2026-12-22T21:02:37.6801519Z 	at org.powermock.api.mockito.repackaged.MethodInterceptorFilter.intercept(MethodInterceptorFilter.java:60)
2026-12-22T21:02:37.6801850Z 	at br.gov.caixa.bsb.siavl.service.ControleCreditosEJB$$EnhancerByMockitoWithCGLIB$$762eff50.criaRelatorioSinteticoExcel(<generated>)
2026-12-22T21:02:37.6802201Z 	at br.gov.caixa.bsb.siavl.test.ControleCreditosTest.deve_criar_relatorio_sintetico_excel(ControleCreditosTest.java:379)
2026-12-22T21:02:37.6802542Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:37.6803822Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:37.6804213Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:37.6804799Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:37.6805090Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:37.6805333Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:37.6805887Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:37.6807074Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:37.6807888Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:37.6808366Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:37.6808615Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:37.6808835Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:37.6809048Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:37.6809318Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:37.6809536Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:37.6809784Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:37.6809988Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:37.6810216Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:37.6810442Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:37.6811058Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:37.6811308Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:37.6811541Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:37.6811771Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:37.6812004Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:37.6812251Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:37.6812476Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:37.6812695Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:37.7019776Z AQUIIErro Banco
2026-12-22T21:02:37.7613314Z [INFO] Tests run: 82, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.371 s - in br.gov.caixa.bsb.siavl.test.ControleCreditosTest
2026-12-22T21:02:37.7613927Z [INFO] Running br.gov.caixa.bsb.siavl.test.NegocioEJBTest
2026-12-22T21:02:37.8993605Z [INFO] Tests run: 43, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.134 s - in br.gov.caixa.bsb.siavl.test.NegocioEJBTest
2026-12-22T21:02:37.8994132Z [INFO] Running br.gov.caixa.bsb.siavl.test.SirmcTest
2026-12-22T21:02:38.0971550Z Notifications are not supported for behaviour ALL_TESTINSTANCES_ARE_CREATED_FIRST
2026-12-22T21:02:38.2165450Z Notifications are not supported when all test-instances are created first!
2026-12-22T21:02:38.2632521Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.2638127Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.2638734Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.2639145Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.2639520Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.2639979Z 	at br.gov.caixa.bsb.siavl.service.SirmcEJB.requestEnvioMensagemRelacionamentoCaixa(SirmcEJB.java:49)
2026-12-22T21:02:38.2640357Z 	at br.gov.caixa.bsb.siavl.test.SirmcTest.deve_enviar_descricao_mensagem_whatsapp_para_sirmc(SirmcTest.java:72)
2026-12-22T21:02:38.2641600Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:38.2641931Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:38.2642465Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:38.2642663Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:38.2642856Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:38.2643075Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:38.2643280Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:38.2643486Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:38.2643683Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:38.2643878Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.2644084Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.2644277Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.2644459Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.2644644Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.2644828Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.2645007Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.2645181Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.2645375Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.2645578Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.2645790Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:148)
2026-12-22T21:02:38.2646034Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.2646388Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.withContextClassLoader(DelegatingPowerMockRunner.java:131)
2026-12-22T21:02:38.2646660Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.run(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.2646908Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:38.2647165Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:38.2647507Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:38.2647711Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.2647926Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.2648140Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.2648346Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.2648561Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.2648776Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.2648982Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.2649175Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.2649268Z 
2026-12-22T21:02:38.2649422Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.2649864Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.2650147Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.2650411Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.2650637Z 	at br.gov.caixa.bsb.siavl.service.SirmcEJB.requestEnvioMensagemRelacionamentoCaixa(SirmcEJB.java:50)
2026-12-22T21:02:38.2650865Z 	at br.gov.caixa.bsb.siavl.test.SirmcTest.deve_enviar_descricao_mensagem_whatsapp_para_sirmc(SirmcTest.java:72)
2026-12-22T21:02:38.2651058Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:38.2651236Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:38.2651437Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:38.2651625Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:38.2651816Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:38.2652025Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:38.2652232Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:38.2652434Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:38.2652622Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:38.2652809Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.2653006Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.2653197Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.2653374Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.2653553Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.2653729Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.2653910Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.2654087Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.2654278Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.2654483Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.2654694Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:148)
2026-12-22T21:02:38.2654936Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.2655179Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.withContextClassLoader(DelegatingPowerMockRunner.java:131)
2026-12-22T21:02:38.2655420Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.run(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.2655656Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:38.2655901Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:38.2656122Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:38.2656315Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.2656523Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.2656730Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.2657031Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.2657381Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.2657652Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.2657857Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.2658047Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.2658130Z 
2026-12-22T21:02:38.5054626Z Notifications are not supported for behaviour ALL_TESTINSTANCES_ARE_CREATED_FIRST
2026-12-22T21:02:38.5055241Z Notifications are not supported for behaviour ALL_TESTINSTANCES_ARE_CREATED_FIRST
2026-12-22T21:02:38.5055589Z Notifications are not supported for behaviour ALL_TESTINSTANCES_ARE_CREATED_FIRST
2026-12-22T21:02:38.5080956Z Notifications are not supported when all test-instances are created first!
2026-12-22T21:02:38.5191999Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.5192719Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.5193398Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.5193790Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.5194371Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.5194859Z 	at br.gov.caixa.bsb.siavl.service.SirmcEJB.requestEnvioMensagemRelacionamentoCaixaPush(SirmcEJB.java:68)
2026-12-22T21:02:38.5196287Z 	at br.gov.caixa.bsb.siavl.test.SirmcTest.deve_enviar_descricao_mensagem_push_para_sirmc(SirmcTest.java:113)
2026-12-22T21:02:38.5196626Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:38.5196879Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:38.5197998Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:38.5198336Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:38.5199196Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:38.5199512Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:38.5199864Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:38.5200208Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:38.5200467Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:38.5200860Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.5201248Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.5201598Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.5201998Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.5202526Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.5203949Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.5204368Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.5204716Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.5205186Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.5205660Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.5206097Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:148)
2026-12-22T21:02:38.5207470Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.5209723Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.withContextClassLoader(DelegatingPowerMockRunner.java:131)
2026-12-22T21:02:38.5210300Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.run(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.5210708Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:38.5211085Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:38.5211382Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:38.5211600Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.5211809Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.5212029Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.5212268Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.5212488Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.5212706Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.5212932Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.5213127Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.5213209Z 
2026-12-22T21:02:38.5213366Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.5213693Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.5213983Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.5214212Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.5214442Z 	at br.gov.caixa.bsb.siavl.service.SirmcEJB.requestEnvioMensagemRelacionamentoCaixaPush(SirmcEJB.java:69)
2026-12-22T21:02:38.5214673Z 	at br.gov.caixa.bsb.siavl.test.SirmcTest.deve_enviar_descricao_mensagem_push_para_sirmc(SirmcTest.java:113)
2026-12-22T21:02:38.5214886Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:38.5215071Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:38.5215274Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:38.5215462Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:38.5215646Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:38.5215859Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:38.5216064Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:38.5216261Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:38.5216446Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:38.5216634Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.5216829Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.5217011Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.5217187Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.5217472Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.5217760Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.5217947Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.5218169Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.5218378Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.5218651Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.5218870Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:148)
2026-12-22T21:02:38.5219109Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner$2.call(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.5219356Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.withContextClassLoader(DelegatingPowerMockRunner.java:131)
2026-12-22T21:02:38.5219605Z 	at org.powermock.modules.junit4.internal.impl.DelegatingPowerMockRunner.run(DelegatingPowerMockRunner.java:140)
2026-12-22T21:02:38.5219852Z 	at org.powermock.modules.junit4.common.internal.impl.JUnit4TestSuiteChunkerImpl.run(JUnit4TestSuiteChunkerImpl.java:121)
2026-12-22T21:02:38.5220104Z 	at org.powermock.modules.junit4.common.internal.impl.AbstractCommonPowerMockRunner.run(AbstractCommonPowerMockRunner.java:53)
2026-12-22T21:02:38.5220322Z 	at org.powermock.modules.junit4.PowerMockRunner.run(PowerMockRunner.java:59)
2026-12-22T21:02:38.5220525Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.5220732Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.5220944Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.5221152Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.5221363Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.5221583Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.5221793Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.5221986Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.5222079Z 
2026-12-22T21:02:38.5298559Z [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.624 s - in br.gov.caixa.bsb.siavl.test.SirmcTest
2026-12-22T21:02:38.5318122Z [INFO] Running br.gov.caixa.bsb.siavl.test.SigmsTest
2026-12-22T21:02:38.7212296Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7213176Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7213651Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7214191Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7214580Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7215003Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7215332Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7215668Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7216143Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7217308Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7218145Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7219084Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7219391Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7219638Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7219897Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7220133Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7220377Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7220624Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7220959Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7221203Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7221437Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7221785Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7222029Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7222258Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7222492Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7222699Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7222912Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7223132Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7223332Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7223530Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7223717Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7223898Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7224080Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7224260Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7224445Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7224623Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7224830Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7225031Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7225224Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7225428Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7225640Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7225845Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7226088Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7226301Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7226621Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7226877Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7226970Z 
2026-12-22T21:02:38.7227125Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7227511Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7227806Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7228028Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7228267Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7228506Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7228685Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7228878Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7229093Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7229288Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7229502Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7229731Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7229942Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7230175Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7230430Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7230668Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7230910Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7231142Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7231374Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7231608Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7231836Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7232141Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7232374Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7232601Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7232833Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7233036Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7233239Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7233450Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7233701Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7233899Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7234119Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7234296Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7234478Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7234662Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7234839Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7235013Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7235204Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7235402Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7235596Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7235800Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7236007Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7236210Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7236420Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7236632Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7236828Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7237016Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7237106Z 
2026-12-22T21:02:38.7241737Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7242244Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7243053Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7243427Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7243723Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7243924Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7244196Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7244390Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7244612Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7244829Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7245051Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7245284Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7245499Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7245741Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7246100Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7246345Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7246811Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7247102Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7247507Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7247757Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7247990Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7248237Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7248467Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7248703Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7248939Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7249149Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7249398Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7249658Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7249861Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7250058Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7250242Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7250419Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7250601Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7250783Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7250960Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7251211Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7251412Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7251614Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7251810Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7252017Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7252231Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7252436Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7252651Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7252865Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7253065Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7253254Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7253336Z 
2026-12-22T21:02:38.7306762Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7307470Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7308032Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7308657Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7308950Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7309277Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7309664Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7309911Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7310184Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7310977Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7311288Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7311561Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7311813Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7312084Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7312369Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7312665Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7312933Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7313240Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7313640Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7313933Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7314315Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7314581Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7314833Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7315085Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7315335Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7315563Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7315798Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7316035Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7316257Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7316478Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7316800Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7317009Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7317373Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7317627Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7317830Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7318025Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7318481Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7318760Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7319101Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7319437Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7319670Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7319901Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7320147Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7320379Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7320674Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7320921Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7321013Z 
2026-12-22T21:02:38.7326581Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7339958Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7340661Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7341046Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7341671Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7341941Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7342146Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7342352Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7342583Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7342849Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7343141Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7343401Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7343655Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7343954Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7344219Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7344456Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7344699Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7344936Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7345181Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7345419Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7345650Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7346181Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7346477Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7346755Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7347054Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7347411Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7347681Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7347916Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7348167Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7348377Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7348575Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7348760Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7348947Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7349148Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7349329Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7349502Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7349700Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7349931Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7350131Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7350337Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7350548Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7350749Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7350955Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7351205Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7351475Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7351664Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7351746Z 
2026-12-22T21:02:38.7351900Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7352215Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7352494Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7352718Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7352944Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7353139Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7353312Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7353498Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7353712Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7353908Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7354195Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7354472Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7354685Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7354920Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7355174Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7355409Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7355647Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7355886Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7356123Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7356349Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7356577Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7356805Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7357031Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7357376Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7357633Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7357844Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7358054Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7358275Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7358483Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7358748Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7358975Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7359152Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7359330Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7359510Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7359691Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7359863Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7360052Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7360251Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7360445Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7360695Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7360959Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7361160Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7361530Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7361787Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7361984Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7362177Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7362258Z 
2026-12-22T21:02:38.7362437Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.7362700Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7363061Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.7363333Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.7363685Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:38.7363991Z 	at br.gov.caixa.bsb.siavl.service.SigmsEJB.<init>(SigmsEJB.java:206)
2026-12-22T21:02:38.7364251Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:38.7364536Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:38.7364868Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:38.7365161Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.7365488Z 	at org.mockito.internal.util.reflection.FieldInitializer$NoArgConstructorInstantiator.instantiate(FieldInitializer.java:182)
2026-12-22T21:02:38.7365837Z 	at org.mockito.internal.util.reflection.FieldInitializer.acquireFieldInstance(FieldInitializer.java:124)
2026-12-22T21:02:38.7366199Z 	at org.mockito.internal.util.reflection.FieldInitializer.initialize(FieldInitializer.java:86)
2026-12-22T21:02:38.7366608Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.initializeInjectMocksField(PropertyAndSetterInjection.java:89)
2026-12-22T21:02:38.7367620Z 	at org.mockito.internal.configuration.injection.PropertyAndSetterInjection.processInjection(PropertyAndSetterInjection.java:73)
2026-12-22T21:02:38.7368099Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:68)
2026-12-22T21:02:38.7368517Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7368943Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7369364Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.relayProcessToNextStrategy(MockInjectionStrategy.java:89)
2026-12-22T21:02:38.7369801Z 	at org.mockito.internal.configuration.injection.MockInjectionStrategy.process(MockInjectionStrategy.java:71)
2026-12-22T21:02:38.7370208Z 	at org.mockito.internal.configuration.injection.MockInjection$OngoingMockInjection.apply(MockInjection.java:92)
2026-12-22T21:02:38.7370616Z 	at org.mockito.internal.configuration.DefaultInjectionEngine.injectMocksOnFields(DefaultInjectionEngine.java:20)
2026-12-22T21:02:38.7371025Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.injectMocks(InjectingAnnotationEngine.java:100)
2026-12-22T21:02:38.7371436Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processInjectMocks(InjectingAnnotationEngine.java:62)
2026-12-22T21:02:38.7371845Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:56)
2026-12-22T21:02:38.7372185Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.7372546Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.7373108Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.7373526Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.7373867Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.7374190Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.7374488Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.7374797Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.7375106Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.7375413Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.7375711Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.7376050Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.7376397Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.7376713Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.7377053Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.7377501Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.7377774Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.7377983Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.7378195Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.7378398Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.7378592Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.7378674Z 
2026-12-22T21:02:38.7484021Z [INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.221 s - in br.gov.caixa.bsb.siavl.test.SigmsTest
2026-12-22T21:02:38.7530212Z [INFO] Running br.gov.caixa.bsb.siavl.test.OptinDTOTest
2026-12-22T21:02:38.7530607Z [INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in br.gov.caixa.bsb.siavl.test.OptinDTOTest
2026-12-22T21:02:38.7531906Z [INFO] Running br.gov.caixa.bsb.siavl.test.SiavlTest
2026-12-22T21:02:38.8526047Z [INFO] Tests run: 28, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.101 s - in br.gov.caixa.bsb.siavl.test.SiavlTest
2026-12-22T21:02:38.8602464Z [INFO] Running br.gov.caixa.bsb.siavl.test.SistemaRetaguardaEJBTest
2026-12-22T21:02:38.8982613Z [INFO] Tests run: 44, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.043 s - in br.gov.caixa.bsb.siavl.test.SistemaRetaguardaEJBTest
2026-12-22T21:02:38.8999772Z [INFO] Running br.gov.caixa.bsb.siavl.test.GrupoMensagemEJBTest
2026-12-22T21:02:38.9084077Z [INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 s - in br.gov.caixa.bsb.siavl.test.GrupoMensagemEJBTest
2026-12-22T21:02:38.9084666Z [INFO] Running br.gov.caixa.bsb.siavl.test.AuditoriaEJBTest
2026-12-22T21:02:38.9935713Z java.sql.SQLException
2026-12-22T21:02:38.9955232Z 	at br.gov.caixa.bsb.siavl.service.AuditoriaEJB.transformaAuditoria(AuditoriaEJB.java:256)
2026-12-22T21:02:38.9957406Z 	at br.gov.caixa.bsb.siavl.test.AuditoriaEJBTest.deve_setar_objeto_auditoria_vazio_quando_clob_lancar_excecao(AuditoriaEJBTest.java:259)
2026-12-22T21:02:38.9957820Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:38.9958275Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:38.9958610Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:38.9959179Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:38.9959455Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:38.9959868Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:38.9960260Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:38.9960569Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:38.9960826Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:38.9961117Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:38.9961364Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.9961621Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.9961880Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.9962121Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.9962359Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.9962604Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.9962865Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.9963096Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.9963362Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.9963633Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.9963883Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.9964148Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.9964437Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.9964733Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.9965526Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.9965843Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.9966102Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.9966347Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.9966908Z [INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.084 s - in br.gov.caixa.bsb.siavl.test.AuditoriaEJBTest
2026-12-22T21:02:38.9967146Z [INFO] Running br.gov.caixa.bsb.siavl.test.SiranTest
2026-12-22T21:02:38.9977784Z dez 22, 2026 6:02:38 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:38.9978311Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.9978751Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:38.9979084Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:38.9979385Z 	at br.gov.caixa.bsb.siavl.service.ran.token_transacao.TokenTransacao_Service.<clinit>(TokenTransacao_Service.java:33)
2026-12-22T21:02:38.9979657Z 	at sun.reflect.GeneratedSerializationConstructorAccessor91.newInstance(Unknown Source)
2026-12-22T21:02:38.9979969Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:38.9980246Z 	at org.objenesis.instantiator.sun.SunReflectionFactoryInstantiator.newInstance(SunReflectionFactoryInstantiator.java:45)
2026-12-22T21:02:38.9980514Z 	at org.objenesis.ObjenesisBase.newInstance(ObjenesisBase.java:73)
2026-12-22T21:02:38.9980966Z 	at org.mockito.internal.creation.instance.ObjenesisInstantiator.newInstance(ObjenesisInstantiator.java:14)
2026-12-22T21:02:38.9981305Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.createProxy(ClassImposterizer.java:144)
2026-12-22T21:02:38.9981616Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:59)
2026-12-22T21:02:38.9981910Z 	at org.powermock.api.mockito.repackaged.ClassImposterizer.imposterise(ClassImposterizer.java:50)
2026-12-22T21:02:38.9982179Z 	at org.powermock.api.mockito.repackaged.CglibMockMaker.createMock(CglibMockMaker.java:25)
2026-12-22T21:02:38.9982490Z 	at org.powermock.api.mockito.internal.mockmaker.PowerMockMaker.createMock(PowerMockMaker.java:47)
2026-12-22T21:02:38.9982740Z 	at org.mockito.internal.util.MockUtil.createMock(MockUtil.java:33)
2026-12-22T21:02:38.9982970Z 	at org.mockito.internal.MockitoCore.mock(MockitoCore.java:59)
2026-12-22T21:02:38.9983200Z 	at org.mockito.Mockito.mock(Mockito.java:1285)
2026-12-22T21:02:38.9983460Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:33)
2026-12-22T21:02:38.9983729Z 	at org.mockito.internal.configuration.MockAnnotationProcessor.process(MockAnnotationProcessor.java:16)
2026-12-22T21:02:38.9984011Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.createMockFor(DefaultAnnotationEngine.java:43)
2026-12-22T21:02:38.9984305Z 	at org.mockito.internal.configuration.DefaultAnnotationEngine.process(DefaultAnnotationEngine.java:66)
2026-12-22T21:02:38.9984645Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.processIndependentAnnotations(InjectingAnnotationEngine.java:71)
2026-12-22T21:02:38.9984940Z 	at org.mockito.internal.configuration.InjectingAnnotationEngine.process(InjectingAnnotationEngine.java:55)
2026-12-22T21:02:38.9985201Z 	at org.mockito.MockitoAnnotations.initMocks(MockitoAnnotations.java:108)
2026-12-22T21:02:38.9985463Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl$1.withBefores(JUnit45AndHigherRunnerImpl.java:27)
2026-12-22T21:02:38.9985746Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:254)
2026-12-22T21:02:38.9986094Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:38.9986605Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:38.9986856Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:38.9987093Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:38.9987425Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:38.9987682Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:38.9987916Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:38.9988182Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:38.9988556Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:38.9988970Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:38.9989244Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:38.9989528Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:38.9989859Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:38.9990170Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:38.9990451Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:38.9990729Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:38.9990990Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:38.9991334Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:38.9991468Z 
2026-12-22T21:02:39.0171061Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0172073Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0172733Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0174377Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0174824Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0175124Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB.configHeader(SiranEJB.java:234)
2026-12-22T21:02:39.0175438Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB.gerarToken(SiranEJB.java:75)
2026-12-22T21:02:39.0175875Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2.CGLIB$gerarToken$0(<generated>)
2026-12-22T21:02:39.0177331Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2$$FastClassByMockitoWithCGLIB$$ddb9b35f.invoke(<generated>)
2026-12-22T21:02:39.0177699Z 	at org.mockito.cglib.proxy.MethodProxy.invokeSuper(MethodProxy.java:216)
2026-12-22T21:02:39.0178323Z 	at org.powermock.api.mockito.repackaged.DelegatingMockitoMethodProxy.invokeSuper(DelegatingMockitoMethodProxy.java:20)
2026-12-22T21:02:39.0178724Z 	at org.mockito.internal.invocation.realmethod.DefaultRealMethod.invoke(DefaultRealMethod.java:21)
2026-12-22T21:02:39.0179154Z 	at org.mockito.internal.invocation.realmethod.CleanTraceRealMethod.invoke(CleanTraceRealMethod.java:30)
2026-12-22T21:02:39.0179550Z 	at org.mockito.internal.invocation.InvocationImpl.callRealMethod(InvocationImpl.java:112)
2026-12-22T21:02:39.0179908Z 	at org.mockito.internal.stubbing.answers.CallsRealMethods.answer(CallsRealMethods.java:41)
2026-12-22T21:02:39.0180281Z 	at org.mockito.internal.handler.MockHandlerImpl.handle(MockHandlerImpl.java:93)
2026-12-22T21:02:39.0180608Z 	at org.mockito.internal.handler.NullResultGuardian.handle(NullResultGuardian.java:29)
2026-12-22T21:02:39.0180932Z 	at org.mockito.internal.handler.InvocationNotifierHandler.handle(InvocationNotifierHandler.java:38)
2026-12-22T21:02:39.0181267Z 	at org.powermock.api.mockito.repackaged.MethodInterceptorFilter.intercept(MethodInterceptorFilter.java:60)
2026-12-22T21:02:39.0181645Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2.gerarToken(<generated>)
2026-12-22T21:02:39.0182028Z 	at br.gov.caixa.bsb.siavl.test.SiranTest.deve_dar_erro_quando_o_servico_nao_retornar_a_tag_dados_ao_tentar_gerar_token_siran(SiranTest.java:91)
2026-12-22T21:02:39.0182382Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0182835Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0183361Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0183833Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0184222Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0184650Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0185068Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0185441Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0185793Z 	at org.junit.internal.runners.statements.ExpectException.evaluate(ExpectException.java:19)
2026-12-22T21:02:39.0186106Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0186401Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0187123Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0187490Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0187887Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0188170Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0188554Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0188923Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0189286Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0189612Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0191025Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0192488Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0192837Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0193139Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0193451Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0193917Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0194905Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0195327Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0195785Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0196252Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0216553Z 
2026-12-22T21:02:39.0217619Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0219423Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0220064Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0220532Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0220977Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0221416Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB.configHeader(SiranEJB.java:234)
2026-12-22T21:02:39.0221773Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB.gerarToken(SiranEJB.java:75)
2026-12-22T21:02:39.0222106Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2.CGLIB$gerarToken$0(<generated>)
2026-12-22T21:02:39.0222448Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2$$FastClassByMockitoWithCGLIB$$ddb9b35f.invoke(<generated>)
2026-12-22T21:02:39.0222814Z 	at org.mockito.cglib.proxy.MethodProxy.invokeSuper(MethodProxy.java:216)
2026-12-22T21:02:39.0223224Z 	at org.powermock.api.mockito.repackaged.DelegatingMockitoMethodProxy.invokeSuper(DelegatingMockitoMethodProxy.java:20)
2026-12-22T21:02:39.0224640Z 	at org.mockito.internal.invocation.realmethod.DefaultRealMethod.invoke(DefaultRealMethod.java:21)
2026-12-22T21:02:39.0225080Z 	at org.mockito.internal.invocation.realmethod.CleanTraceRealMethod.invoke(CleanTraceRealMethod.java:30)
2026-12-22T21:02:39.0225598Z 	at org.mockito.internal.invocation.InvocationImpl.callRealMethod(InvocationImpl.java:112)
2026-12-22T21:02:39.0226295Z 	at org.mockito.internal.stubbing.answers.CallsRealMethods.answer(CallsRealMethods.java:41)
2026-12-22T21:02:39.0226878Z 	at org.mockito.internal.handler.MockHandlerImpl.handle(MockHandlerImpl.java:93)
2026-12-22T21:02:39.0227574Z 	at org.mockito.internal.handler.NullResultGuardian.handle(NullResultGuardian.java:29)
2026-12-22T21:02:39.0228743Z 	at org.mockito.internal.handler.InvocationNotifierHandler.handle(InvocationNotifierHandler.java:38)
2026-12-22T21:02:39.0229274Z 	at org.powermock.api.mockito.repackaged.MethodInterceptorFilter.intercept(MethodInterceptorFilter.java:60)
2026-12-22T21:02:39.0229778Z 	at br.gov.caixa.bsb.siavl.service.SiranEJB$$EnhancerByMockitoWithCGLIB$$5e7083b2.gerarToken(<generated>)
2026-12-22T21:02:39.0230225Z 	at br.gov.caixa.bsb.siavl.test.SiranTest.deve_dar_erro_quando_o_servico_retornar_mensagem_de_exception_quando_tentar_gerar_token_siran(SiranTest.java:99)
2026-12-22T21:02:39.0230675Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0231038Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0231384Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0231690Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0232018Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0232408Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0232864Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0233372Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0233947Z 	at org.junit.internal.runners.statements.ExpectException.evaluate(ExpectException.java:19)
2026-12-22T21:02:39.0234890Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0235847Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0236808Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0238709Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0239453Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0240003Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0240521Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0241043Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0241509Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0241958Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0242436Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0242890Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0243308Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0243758Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0244167Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0244679Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0245353Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0245823Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0246231Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0246660Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0247007Z 
2026-12-22T21:02:39.0268092Z [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s - in br.gov.caixa.bsb.siavl.test.SiranTest
2026-12-22T21:02:39.0268547Z [INFO] Running br.gov.caixa.bsb.siavl.test.SICLITest
2026-12-22T21:02:39.0269366Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0269882Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0270628Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0270968Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0271311Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0271525Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.configurarConsulta(SicliEJB.java:250)
2026-12-22T21:02:39.0271722Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.pesquisarCliente(SicliEJB.java:131)
2026-12-22T21:02:39.0272090Z 	at br.gov.caixa.bsb.siavl.test.SICLITest.MetodoTeste(SICLITest.java:89)
2026-12-22T21:02:39.0272273Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0272537Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0272814Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0273001Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0273196Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0273406Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0273614Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0273817Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0274016Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0274202Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0274398Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0274596Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0274783Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0274960Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0275140Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0275319Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0275496Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0275666Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0275859Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0276113Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0276365Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0276582Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0276793Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0277000Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0277355Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0277590Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0277832Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0278074Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0278157Z 
2026-12-22T21:02:39.0278548Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0278829Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0279235Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0279572Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0279809Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0280074Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.configurarConsulta(SicliEJB.java:252)
2026-12-22T21:02:39.0280263Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.pesquisarCliente(SicliEJB.java:131)
2026-12-22T21:02:39.0280448Z 	at br.gov.caixa.bsb.siavl.test.SICLITest.MetodoTeste(SICLITest.java:89)
2026-12-22T21:02:39.0280616Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0280793Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0280997Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0281234Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0281417Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0281620Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0281904Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0282112Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0282305Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0282487Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0282719Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0282915Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0283102Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0283277Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0283455Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0283634Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0283810Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0284056Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0284287Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0284488Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0284693Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0284898Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0285109Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0285311Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0285518Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0285733Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0285931Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0286120Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0286202Z 
2026-12-22T21:02:39.0357158Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0358175Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0358715Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0359125Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0359537Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0359904Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.configurarConsulta(SicliEJB.java:250)
2026-12-22T21:02:39.0360233Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.pesquisarCliente(SicliEJB.java:131)
2026-12-22T21:02:39.0360627Z 	at br.gov.caixa.bsb.siavl.test.SICLITest.deve_retornar_um_correlation_id_referente_a_pesquisa_do_sicli_por_cpf_realizada(SICLITest.java:96)
2026-12-22T21:02:39.0361012Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0361349Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0361691Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0362123Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0362610Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0364000Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0364274Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0364523Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0364775Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0365015Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0365275Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0365529Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0365755Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0365985Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0366238Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0366486Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0366826Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0368165Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0368527Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0368840Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0369139Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0369378Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0369615Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0369842Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0370080Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0370328Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0370551Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0370761Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0370850Z 
2026-12-22T21:02:39.0371269Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.0371763Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0372196Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.0372444Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.0372690Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.0372937Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.configurarConsulta(SicliEJB.java:252)
2026-12-22T21:02:39.0373170Z 	at br.gov.caixa.bsb.siavl.service.SicliEJB.pesquisarCliente(SicliEJB.java:131)
2026-12-22T21:02:39.0373421Z 	at br.gov.caixa.bsb.siavl.test.SICLITest.deve_retornar_um_correlation_id_referente_a_pesquisa_do_sicli_por_cpf_realizada(SICLITest.java:96)
2026-12-22T21:02:39.0373677Z 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-22T21:02:39.0373877Z 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
2026-12-22T21:02:39.0374131Z 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-22T21:02:39.0374339Z 	at java.lang.reflect.Method.invoke(Method.java:498)
2026-12-22T21:02:39.0374576Z 	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
2026-12-22T21:02:39.0374798Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.0375019Z 	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
2026-12-22T21:02:39.0375237Z 	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
2026-12-22T21:02:39.0375453Z 	at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
2026-12-22T21:02:39.0375658Z 	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
2026-12-22T21:02:39.0375865Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.0376082Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.0376290Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.0376484Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.0376682Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.0376878Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.0377074Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.0377398Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.0377620Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.0377844Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.0378059Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.0378284Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.0378525Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.0378765Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.0379071Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.0379307Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.0379526Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.0379807Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.0379992Z 
2026-12-22T21:02:39.0557891Z [INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s - in br.gov.caixa.bsb.siavl.test.SICLITest
2026-12-22T21:02:39.0559028Z [INFO] Running br.gov.caixa.bsb.siavl.test.MensagensAutorizadasHSMEJBTest
2026-12-22T21:02:39.0805005Z [INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s - in br.gov.caixa.bsb.siavl.test.MensagensAutorizadasHSMEJBTest
2026-12-22T21:02:39.0805631Z [INFO] Running br.gov.caixa.bsb.siavl.test.SigmsTTest
2026-12-22T21:02:39.0981802Z simulado
2026-12-22T21:02:39.1068537Z simulado
2026-12-22T21:02:39.1263381Z [INFO] Tests run: 77, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.04 s - in br.gov.caixa.bsb.siavl.test.SigmsTTest
2026-12-22T21:02:39.1264147Z [INFO] Running br.gov.caixa.bsb.siavl.test.StatusOptinTest
2026-12-22T21:02:39.1269379Z [INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in br.gov.caixa.bsb.siavl.test.StatusOptinTest
2026-12-22T21:02:39.1274216Z [INFO] Running br.gov.caixa.bsb.siavl.test.SiecmTest
2026-12-22T21:02:39.1606692Z [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s - in br.gov.caixa.bsb.siavl.test.SiecmTest
2026-12-22T21:02:39.1607203Z [INFO] Running br.gov.caixa.bsb.siavl.test.EmailEJBTest
2026-12-22T21:02:39.1925078Z [INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.03 s - in br.gov.caixa.bsb.siavl.test.EmailEJBTest
2026-12-22T21:02:39.1925586Z [INFO] Running br.gov.caixa.bsb.siavl.test.EquipeTest
2026-12-22T21:02:39.1945636Z [INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in br.gov.caixa.bsb.siavl.test.EquipeTest
2026-12-22T21:02:39.1946107Z [INFO] Running br.gov.caixa.bsb.siavl.test.MobileTest
2026-12-22T21:02:39.2331413Z [INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 s - in br.gov.caixa.bsb.siavl.test.MobileTest
2026-12-22T21:02:39.2332024Z [INFO] Running br.gov.caixa.bsb.siavl.test.GaleriaArquivoEJBTest
2026-12-22T21:02:39.2332608Z dez 22, 2026 6:02:39 PM br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils getStaticSystemProperty
2026-12-22T21:02:39.2333016Z GRAVE: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.2333440Z br.gov.caixa.bsb.siavl.handlers.SiavlException: Propriedade não Cadastrado. Entre em contato com o administrador do sistema.
2026-12-22T21:02:39.2333882Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getStaticSystemProperty(JBossPropertiesUtils.java:108)
2026-12-22T21:02:39.2334751Z 	at br.gov.caixa.bsb.siavl.util.JBossPropertiesUtils.getSystemProperty(JBossPropertiesUtils.java:87)
2026-12-22T21:02:39.2335080Z 	at br.gov.caixa.bsb.siavl.test.GaleriaArquivoEJBTest.<clinit>(GaleriaArquivoEJBTest.java:64)
2026-12-22T21:02:39.2335406Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
2026-12-22T21:02:39.2335759Z 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
2026-12-22T21:02:39.2337027Z 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
2026-12-22T21:02:39.2337530Z 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
2026-12-22T21:02:39.2337869Z 	at org.junit.runners.BlockJUnit4ClassRunner.createTest(BlockJUnit4ClassRunner.java:195)
2026-12-22T21:02:39.2338177Z 	at org.junit.runners.BlockJUnit4ClassRunner$1.runReflectiveCall(BlockJUnit4ClassRunner.java:244)
2026-12-22T21:02:39.2338547Z 	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
2026-12-22T21:02:39.2340034Z 	at org.junit.runners.BlockJUnit4ClassRunner.methodBlock(BlockJUnit4ClassRunner.java:241)
2026-12-22T21:02:39.2340359Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
2026-12-22T21:02:39.2340663Z 	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
2026-12-22T21:02:39.2341009Z 	at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
2026-12-22T21:02:39.2341570Z 	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
2026-12-22T21:02:39.2341902Z 	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
2026-12-22T21:02:39.2342269Z 	at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
2026-12-22T21:02:39.2342584Z 	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
2026-12-22T21:02:39.2342885Z 	at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
2026-12-22T21:02:39.2343257Z 	at org.mockito.internal.runners.JUnit45AndHigherRunnerImpl.run(JUnit45AndHigherRunnerImpl.java:37)
2026-12-22T21:02:39.2343563Z 	at org.mockito.runners.MockitoJUnitRunner.run(MockitoJUnitRunner.java:62)
2026-12-22T21:02:39.2343871Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:365)
2026-12-22T21:02:39.2344248Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)
2026-12-22T21:02:39.2344605Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
2026-12-22T21:02:39.2345033Z 	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)
2026-12-22T21:02:39.2345424Z 	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)
2026-12-22T21:02:39.2345839Z 	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)
2026-12-22T21:02:39.2346216Z 	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)
2026-12-22T21:02:39.2346580Z 	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)
2026-12-22T21:02:39.2346808Z 
2026-12-22T21:02:39.2473764Z [INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s - in br.gov.caixa.bsb.siavl.test.GaleriaArquivoEJBTest
2026-12-22T21:02:39.6447013Z [INFO] 
2026-12-22T21:02:39.6447522Z [INFO] Results:
2026-12-22T21:02:39.6447978Z [INFO] 
2026-12-22T21:02:39.6449540Z [INFO] Tests run: 438, Failures: 0, Errors: 0, Skipped: 0
2026-12-22T21:02:39.6449856Z [INFO] 
2026-12-22T21:02:39.6500731Z [INFO] 
2026-12-22T21:02:39.6501435Z [INFO] --- jacoco-maven-plugin:0.8.8:report (post-unit-test) @ siavl-ejb ---
2026-12-22T21:02:39.6548778Z [INFO] Loading execution data file /opt/ads-agent/_work/13754/s/siavl/ejb/target/jacoco.exec
2026-12-22T21:02:39.9577647Z [INFO] Analyzed bundle 'siavl-ejb' with 734 classes
2026-12-22T21:02:39.9578227Z [WARNING] Classes in bundle 'siavl-ejb' do not match with execution data. For report generation the same class files must be used as at runtime.
2026-12-22T21:02:39.9578607Z [WARNING] Execution data for class br/gov/caixa/bsb/siavl/util/HttpUtility does not match.
2026-12-22T21:02:40.8289503Z [INFO] 
2026-12-22T21:02:40.8290248Z [INFO] --- jacoco-maven-plugin:0.8.8:report (jacoco-site) @ siavl-ejb ---
2026-12-22T21:02:40.8290729Z [INFO] Loading execution data file /opt/ads-agent/_work/13754/s/siavl/ejb/target/jacoco.exec
2026-12-22T21:02:40.9494478Z [INFO] Analyzed bundle 'siavl-ejb' with 734 classes
2026-12-22T21:02:40.9495142Z [WARNING] Classes in bundle 'siavl-ejb' do not match with execution data. For report generation the same class files must be used as at runtime.
2026-12-22T21:02:40.9495574Z [WARNING] Execution data for class br/gov/caixa/bsb/siavl/util/HttpUtility does not match.
2026-12-22T21:02:41.5481614Z [INFO] 
2026-12-22T21:02:41.5482090Z [INFO] --- jacoco-maven-plugin:0.8.8:report (jacoco-check) @ siavl-ejb ---
2026-12-22T21:02:41.5492436Z [INFO] Loading execution data file /opt/ads-agent/_work/13754/s/siavl/ejb/target/jacoco.exec
2026-12-22T21:02:41.6585094Z [INFO] Analyzed bundle 'siavl-ejb' with 734 classes
2026-12-22T21:02:41.6585807Z [WARNING] Classes in bundle 'siavl-ejb' do not match with execution data. For report generation the same class files must be used as at runtime.
2026-12-22T21:02:41.6586235Z [WARNING] Execution data for class br/gov/caixa/bsb/siavl/util/HttpUtility does not match.
2026-12-22T21:02:42.3794880Z [INFO] 
2026-12-22T21:02:42.3795321Z [INFO] --- maven-ejb-plugin:2.3:ejb (default-ejb) @ siavl-ejb ---
2026-12-22T21:02:42.4458241Z [INFO] Building EJB siavl-ejb with EJB version 3.1
2026-12-22T21:02:42.6539180Z [INFO] Building jar: /opt/ads-agent/_work/13754/s/siavl/ejb/target/siavl-ejb.jar
2026-12-22T21:02:42.8544397Z [INFO] 
2026-12-22T21:02:42.8558274Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl-ejb ---
2026-12-22T21:02:42.8588288Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/ejb/target/siavl-ejb.jar to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-ejb/0.1.0.2/siavl-ejb-0.1.0.2.jar
2026-12-22T21:02:42.8718068Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/ejb/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-ejb/0.1.0.2/siavl-ejb-0.1.0.2.pom
2026-12-22T21:02:42.8760138Z [INFO] 
2026-12-22T21:02:42.8760527Z [INFO] ------------------< br.gov.caixa.bsb.siavl:siavl-web >------------------
2026-12-22T21:02:42.8760808Z [INFO] Building siavl-web 0.1.0.2                                         [3/6]
2026-12-22T21:02:42.8761375Z [INFO] --------------------------------[ war ]---------------------------------
2026-12-22T21:02:42.9858324Z [INFO] 
2026-12-22T21:02:42.9859125Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl-web ---
2026-12-22T21:02:42.9864158Z [INFO] Deleting /opt/ads-agent/_work/13754/s/siavl/web/target
2026-12-22T21:02:42.9980533Z [INFO] 
2026-12-22T21:02:42.9981034Z [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ siavl-web ---
2026-12-22T21:02:43.0000608Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:43.0000763Z [INFO] Copying 1 resource
2026-12-22T21:02:43.0000881Z [INFO] 
2026-12-22T21:02:43.0001195Z [INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ siavl-web ---
2026-12-22T21:02:43.0039493Z [INFO] Compiling 60 source files to /opt/ads-agent/_work/13754/s/siavl/web/target/classes
2026-12-22T21:02:44.0725052Z [INFO] 
2026-12-22T21:02:44.0725966Z [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ siavl-web ---
2026-12-22T21:02:44.0729068Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:44.0729528Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/web/src/test/resources
2026-12-22T21:02:44.0729877Z [INFO] 
2026-12-22T21:02:44.0730342Z [INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ siavl-web ---
2026-12-22T21:02:44.0750070Z [INFO] No sources to compile
2026-12-22T21:02:44.0750353Z [INFO] 
2026-12-22T21:02:44.0750885Z [INFO] --- maven-surefire-plugin:2.20:test (default-test) @ siavl-web ---
2026-12-22T21:02:44.1424856Z [INFO] No tests to run.
2026-12-22T21:02:44.1446126Z [INFO] 
2026-12-22T21:02:44.1446713Z [INFO] --- maven-war-plugin:2.1.1:war (default-war) @ siavl-web ---
2026-12-22T21:02:44.2491269Z [INFO] Packaging webapp
2026-12-22T21:02:44.2492014Z [INFO] Assembling webapp [siavl-web] in [/opt/ads-agent/_work/13754/s/siavl/web/target/siavl-web]
2026-12-22T21:02:44.2571473Z [INFO] Processing war project
2026-12-22T21:02:44.2572422Z [INFO] Copying webapp webResources [/opt/ads-agent/_work/13754/s/siavl/web/src/main/resources] to [/opt/ads-agent/_work/13754/s/siavl/web/target/siavl-web]
2026-12-22T21:02:44.2629638Z [INFO] Copying webapp resources [/opt/ads-agent/_work/13754/s/siavl/web/src/main/webapp]
2026-12-22T21:02:44.4556520Z [INFO] Webapp assembled in [206 msecs]
2026-12-22T21:02:44.5640080Z [INFO] Building war: /opt/ads-agent/_work/13754/s/siavl/web/target/siavl-web.war
2026-12-22T21:02:45.3770997Z [INFO] WEB-INF/web.xml already added, skipping
2026-12-22T21:02:45.4863544Z [INFO] 
2026-12-22T21:02:45.4864301Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl-web ---
2026-12-22T21:02:45.4872919Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/web/target/siavl-web.war to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-web/0.1.0.2/siavl-web-0.1.0.2.war
2026-12-22T21:02:45.6236881Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/web/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-web/0.1.0.2/siavl-web-0.1.0.2.pom
2026-12-22T21:02:45.6257741Z [INFO] 
2026-12-22T21:02:45.6258373Z [INFO] ------------------< br.gov.caixa.bsb.siavl:siavl-api >------------------
2026-12-22T21:02:45.6259077Z [INFO] Building siavl-api 0.1.0.2                                         [4/6]
2026-12-22T21:02:45.6260426Z [INFO] --------------------------------[ war ]---------------------------------
2026-12-22T21:02:45.6363767Z [INFO] 
2026-12-22T21:02:45.6364558Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl-api ---
2026-12-22T21:02:45.6365071Z [INFO] Deleting /opt/ads-agent/_work/13754/s/siavl/api/target
2026-12-22T21:02:45.6432816Z [INFO] 
2026-12-22T21:02:45.6458373Z [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ siavl-api ---
2026-12-22T21:02:45.6458977Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:45.6459718Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/api/src/main/resources
2026-12-22T21:02:45.6460027Z [INFO] 
2026-12-22T21:02:45.6460470Z [INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ siavl-api ---
2026-12-22T21:02:45.6464451Z [INFO] Compiling 17 source files to /opt/ads-agent/_work/13754/s/siavl/api/target/classes
2026-12-22T21:02:46.1593814Z [INFO] 
2026-12-22T21:02:46.1594525Z [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ siavl-api ---
2026-12-22T21:02:46.1595018Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:46.1595524Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/api/src/test/resources
2026-12-22T21:02:46.1595800Z [INFO] 
2026-12-22T21:02:46.1596119Z [INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ siavl-api ---
2026-12-22T21:02:46.1606668Z [INFO] No sources to compile
2026-12-22T21:02:46.1607080Z [INFO] 
2026-12-22T21:02:46.1607783Z [INFO] --- maven-surefire-plugin:2.20:test (default-test) @ siavl-api ---
2026-12-22T21:02:46.1625139Z [INFO] No tests to run.
2026-12-22T21:02:46.1625442Z [INFO] 
2026-12-22T21:02:46.1625927Z [INFO] --- maven-war-plugin:2.1.1:war (default-war) @ siavl-api ---
2026-12-22T21:02:46.1632929Z [INFO] Packaging webapp
2026-12-22T21:02:46.1633421Z [INFO] Assembling webapp [siavl-api] in [/opt/ads-agent/_work/13754/s/siavl/api/target/siavl-api]
2026-12-22T21:02:46.1634573Z [INFO] Processing war project
2026-12-22T21:02:46.1638380Z [INFO] Copying webapp resources [/opt/ads-agent/_work/13754/s/siavl/api/src/main/webapp]
2026-12-22T21:02:46.2240576Z [INFO] Webapp assembled in [61 msecs]
2026-12-22T21:02:46.3342642Z [INFO] Building war: /opt/ads-agent/_work/13754/s/siavl/api/target/siavl-api.war
2026-12-22T21:02:46.6232359Z [INFO] WEB-INF/web.xml already added, skipping
2026-12-22T21:02:46.6583421Z [INFO] 
2026-12-22T21:02:46.6584193Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl-api ---
2026-12-22T21:02:46.6588974Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/api/target/siavl-api.war to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-api/0.1.0.2/siavl-api-0.1.0.2.war
2026-12-22T21:02:46.7045366Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/api/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-api/0.1.0.2/siavl-api-0.1.0.2.pom
2026-12-22T21:02:46.7062773Z [INFO] 
2026-12-22T21:02:46.7063180Z [INFO] -------------< br.gov.caixa.bsb.siavl:siavl-api-internet >--------------
2026-12-22T21:02:46.7063457Z [INFO] Building siavl-api-internet 0.1.0.2                                [5/6]
2026-12-22T21:02:46.7063716Z [INFO] --------------------------------[ war ]---------------------------------
2026-12-22T21:02:46.7140436Z [INFO] 
2026-12-22T21:02:46.7141001Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl-api-internet ---
2026-12-22T21:02:46.7141297Z [INFO] Deleting /opt/ads-agent/_work/13754/s/siavl/api-internet/target
2026-12-22T21:02:46.7210948Z [INFO] 
2026-12-22T21:02:46.7211375Z [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ siavl-api-internet ---
2026-12-22T21:02:46.7211923Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:46.7212221Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/api-internet/src/main/resources
2026-12-22T21:02:46.7212487Z [INFO] 
2026-12-22T21:02:46.7212746Z [INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ siavl-api-internet ---
2026-12-22T21:02:46.7226342Z [INFO] Compiling 10 source files to /opt/ads-agent/_work/13754/s/siavl/api-internet/target/classes
2026-12-22T21:02:46.8158417Z [INFO] 
2026-12-22T21:02:46.8170476Z [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ siavl-api-internet ---
2026-12-22T21:02:46.8171150Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:46.8172556Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/api-internet/src/test/resources
2026-12-22T21:02:46.8172841Z [INFO] 
2026-12-22T21:02:46.8173620Z [INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ siavl-api-internet ---
2026-12-22T21:02:46.8173935Z [INFO] No sources to compile
2026-12-22T21:02:46.8174266Z [INFO] 
2026-12-22T21:02:46.8174552Z [INFO] --- maven-surefire-plugin:2.20:test (default-test) @ siavl-api-internet ---
2026-12-22T21:02:46.8176687Z [INFO] No tests to run.
2026-12-22T21:02:46.8180426Z [INFO] 
2026-12-22T21:02:46.8181857Z [INFO] --- maven-war-plugin:2.1.1:war (default-war) @ siavl-api-internet ---
2026-12-22T21:02:46.8185216Z [INFO] Packaging webapp
2026-12-22T21:02:46.8187987Z [INFO] Assembling webapp [siavl-api-internet] in [/opt/ads-agent/_work/13754/s/siavl/api-internet/target/siavl-api-internet]
2026-12-22T21:02:46.8188318Z [INFO] Processing war project
2026-12-22T21:02:46.8191061Z [INFO] Copying webapp resources [/opt/ads-agent/_work/13754/s/siavl/api-internet/src/main/webapp]
2026-12-22T21:02:46.8789865Z [INFO] Webapp assembled in [56 msecs]
2026-12-22T21:02:46.9720631Z [INFO] Building war: /opt/ads-agent/_work/13754/s/siavl/api-internet/target/siavl-api-internet.war
2026-12-22T21:02:47.2562463Z [INFO] WEB-INF/web.xml already added, skipping
2026-12-22T21:02:47.2908708Z [INFO] 
2026-12-22T21:02:47.2910008Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl-api-internet ---
2026-12-22T21:02:47.2915452Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/api-internet/target/siavl-api-internet.war to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-api-internet/0.1.0.2/siavl-api-internet-0.1.0.2.war
2026-12-22T21:02:47.3349837Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/api-internet/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-api-internet/0.1.0.2/siavl-api-internet-0.1.0.2.pom
2026-12-22T21:02:47.3390227Z [INFO] 
2026-12-22T21:02:47.3390622Z [INFO] ------------------< br.gov.caixa.bsb.siavl:siavl-ear >------------------
2026-12-22T21:02:47.3390889Z [INFO] Building siavl-ear 0.1.0.2                                         [6/6]
2026-12-22T21:02:47.3391178Z [INFO] --------------------------------[ ear ]---------------------------------
2026-12-22T21:02:47.3749557Z [INFO] 
2026-12-22T21:02:47.3750855Z [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ siavl-ear ---
2026-12-22T21:02:47.3759873Z [INFO] Deleting /opt/ads-agent/_work/13754/s/siavl/ear/target
2026-12-22T21:02:47.3892324Z [INFO] 
2026-12-22T21:02:47.3893142Z [INFO] --- maven-ear-plugin:2.6:generate-application-xml (default-generate-application-xml) @ siavl-ear ---
2026-12-22T21:02:47.4374696Z [INFO] Generating application.xml
2026-12-22T21:02:47.4447482Z [INFO] 
2026-12-22T21:02:47.4448257Z [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ siavl-ear ---
2026-12-22T21:02:47.4469715Z [INFO] Using 'UTF-8' encoding to copy filtered resources.
2026-12-22T21:02:47.4539279Z [INFO] skip non existing resourceDirectory /opt/ads-agent/_work/13754/s/siavl/ear/src/main/resources
2026-12-22T21:02:47.4539819Z [INFO] 
2026-12-22T21:02:47.4540380Z [INFO] --- maven-ear-plugin:2.6:ear (default-ear) @ siavl-ear ---
2026-12-22T21:02:47.4541320Z [INFO] Copying artifact[war:br.gov.caixa.bsb.siavl:siavl-api:0.1.0.2] to[siavl-api.war]
2026-12-22T21:02:47.4926308Z [INFO] Copying artifact[war:br.gov.caixa.bsb.siavl:siavl-api-internet:0.1.0.2] to[siavl-api-internet.war]
2026-12-22T21:02:47.5324529Z [INFO] Copying artifact[war:br.gov.caixa.bsb.siavl:siavl-web:0.1.0.2] to[siavl-web.war]
2026-12-22T21:02:47.6574647Z [INFO] Copying artifact[ejb:br.gov.caixa.bsb.siavl:siavl-ejb:0.1.0.2] to[siavl-ejb.jar]
2026-12-22T21:02:47.6654188Z [INFO] Copying artifact[jar:com.fasterxml.jackson.core:jackson-databind:2.9.0] to[lib/jackson-databind.jar]
2026-12-22T21:02:47.6727821Z [INFO] Copying artifact[jar:com.fasterxml.jackson.core:jackson-annotations:2.9.0] to[lib/jackson-annotations.jar]
2026-12-22T21:02:47.6733342Z [INFO] Copying artifact[jar:com.fasterxml.jackson.core:jackson-core:2.9.0] to[lib/jackson-core.jar]
2026-12-22T21:02:47.6749894Z [INFO] Copying artifact[jar:commons-io:commons-io:1.3.2] to[lib/commons-io.jar]
2026-12-22T21:02:47.6787880Z [INFO] Copying artifact[jar:oracle:xdb:1.0] to[lib/xdb.jar]
2026-12-22T21:02:47.6830460Z [INFO] Copying artifact[jar:org.apache.httpcomponents:httpclient:4.5.2] to[lib/httpclient.jar]
2026-12-22T21:02:47.6869667Z [INFO] Copying artifact[jar:org.apache.httpcomponents:httpcore:4.4.4] to[lib/httpcore.jar]
2026-12-22T21:02:47.6889200Z [INFO] Copying artifact[jar:commons-logging:commons-logging:1.2] to[lib/commons-logging.jar]
2026-12-22T21:02:47.6893239Z [INFO] Copying artifact[jar:commons-codec:commons-codec:1.9] to[lib/commons-codec.jar]
2026-12-22T21:02:47.6908224Z [INFO] Copying artifact[jar:org.apache.httpcomponents:fluent-hc:4.3.5] to[lib/fluent-hc.jar]
2026-12-22T21:02:47.6910700Z [INFO] Copying artifact[jar:org.apache.commons:commons-lang3:3.5] to[lib/commons-lang3.jar]
2026-12-22T21:02:47.6938174Z [INFO] Copying artifact[jar:org.apache.poi:poi:3.10-FINAL] to[lib/poi.jar]
2026-12-22T21:02:47.7307111Z [INFO] Copying artifact[jar:org.jsoup:jsoup:1.9.2] to[lib/jsoup.jar]
2026-12-22T21:02:47.7325888Z [INFO] Copying artifact[jar:com.google.code.gson:gson:2.8.5] to[lib/gson.jar]
2026-12-22T21:02:47.7374212Z [INFO] Copying artifact[jar:org.slf4j:slf4j-simple:1.7.22] to[lib/slf4j-simple.jar]
2026-12-22T21:02:47.7385350Z [INFO] Copying artifact[jar:org.slf4j:slf4j-api:1.7.22] to[lib/slf4j-api.jar]
2026-12-22T21:02:47.7388724Z [INFO] Copying artifact[jar:org.apache.velocity:velocity:1.7] to[lib/velocity.jar]
2026-12-22T21:02:47.7519993Z [INFO] Copying artifact[jar:commons-collections:commons-collections:3.2.1] to[lib/commons-collections.jar]
2026-12-22T21:02:47.7549674Z [INFO] Copying artifact[jar:commons-lang:commons-lang:2.4] to[lib/commons-lang.jar]
2026-12-22T21:02:47.7564206Z [INFO] Copying artifact[jar:com.openhtmltopdf:openhtmltopdf-core:1.0.2] to[lib/openhtmltopdf-core.jar]
2026-12-22T21:02:47.7702176Z [INFO] Copying artifact[jar:com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.2] to[lib/openhtmltopdf-pdfbox.jar]
2026-12-22T21:02:47.7769604Z [INFO] Copying artifact[jar:org.apache.pdfbox:pdfbox:2.0.19] to[lib/pdfbox.jar]
2026-12-22T21:02:47.8098627Z [INFO] Copying artifact[jar:org.apache.pdfbox:fontbox:2.0.19] to[lib/fontbox.jar]
2026-12-22T21:02:47.8284697Z [INFO] Copying artifact[jar:org.apache.pdfbox:xmpbox:2.0.19] to[lib/xmpbox.jar]
2026-12-22T21:02:47.8334167Z [INFO] Copying artifact[jar:de.rototor.pdfbox:graphics2d:0.25] to[lib/graphics2d.jar]
2026-12-22T21:02:47.8376828Z [INFO] Copying artifact[jar:net.sf.jtidy:jtidy:r938] to[lib/jtidy.jar]
2026-12-22T21:02:47.8446049Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRy-BaseIO:2.0.3.0] to[lib/BRy-BaseIO.jar]
2026-12-22T21:02:47.8448582Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRyBCReduzidaFW:1.2.5.0] to[lib/BRyBCReduzidaFW.jar]
2026-12-22T21:02:47.8509161Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRyCache:1.0.0.2] to[lib/BRyCache.jar]
2026-12-22T21:02:47.8520006Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRyNET:1.0.7.0] to[lib/BRyNET.jar]
2026-12-22T21:02:47.8535390Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRySE-BaseClienteWS:1.5.0] to[lib/BRySE-BaseClienteWS.jar]
2026-12-22T21:02:47.8553040Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRySE-BaseWSUteis:1.5.0] to[lib/BRySE-BaseWSUteis.jar]
2026-12-22T21:02:47.8554245Z [INFO] Copying artifact[jar:br.com.bry.siavl:bry-status:1.2.4] to[lib/bry-status.jar]
2026-12-22T21:02:47.8576733Z [INFO] Copying artifact[jar:br.com.bry.siavl:BRyX509:1.5.3.3] to[lib/BRyX509.jar]
2026-12-22T21:02:47.8621738Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-base-comuns:2.2.4] to[lib/cliente-base-comuns.jar]
2026-12-22T21:02:47.8632122Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-servico-base-impl:2.2.4] to[lib/cliente-servico-base-impl.jar]
2026-12-22T21:02:47.8637566Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-verificador-avancado-impl:2.2.4] to[lib/cliente-verificador-avancado-impl.jar]
2026-12-22T21:02:47.8648710Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-verificador-base-comuns:2.2.4] to[lib/cliente-verificador-base-comuns.jar]
2026-12-22T21:02:47.8671332Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-verificador-base-impl:2.2.4] to[lib/cliente-verificador-base-impl.jar]
2026-12-22T21:02:47.8682995Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-verificador-cades-base-comuns:2.2.4] to[lib/cliente-verificador-cades-base-comuns.jar]
2026-12-22T21:02:47.8685685Z [INFO] Copying artifact[jar:br.com.bry.siavl:cliente-verificador-cades-soap:2.2.4] to[lib/cliente-verificador-cades-soap.jar]
2026-12-22T21:02:47.8719976Z [INFO] Copying artifact[jar:br.com.bry.siavl:fw-verificador-base-cliente:1.1.0] to[lib/fw-verificador-base-cliente.jar]
2026-12-22T21:02:47.8733863Z [INFO] Copying artifact[jar:br.com.bry.siavl:fw-verificador-cades-clienteWS:1.1.0] to[lib/fw-verificador-cades-clienteWS.jar]
2026-12-22T21:02:47.8770590Z [INFO] Copying artifact[jar:br.com.bry.siavl:comuns-excecoes-bundle:2.2.4] to[lib/comuns-excecoes-bundle.jar]
2026-12-22T21:02:47.8779453Z [INFO] Copying artifact[jar:net.sf.ehcache:ehcache:2.8.3] to[lib/ehcache.jar]
2026-12-22T21:02:47.9228631Z [INFO] Copying artifact[jar:org.bouncycastle:bcprov-jdk16:1.46] to[lib/bcprov-jdk16.jar]
2026-12-22T21:02:47.9510060Z [INFO] Copying artifact[jar:org.bouncycastle:bctsp-jdk16:1.46] to[lib/bctsp-jdk16.jar]
2026-12-22T21:02:47.9539989Z [INFO] Copying artifact[jar:org.bouncycastle:bcmail-jdk16:1.46] to[lib/bcmail-jdk16.jar]
2026-12-22T21:02:47.9623724Z [INFO] Copying artifact[jar:org.json:json:20210307] to[lib/json.jar]
2026-12-22T21:02:47.9629428Z [INFO] Copying artifact[jar:com.auth0:java-jwt:3.2.0] to[lib/java-jwt.jar]
2026-12-22T21:02:47.9651337Z [INFO] Copying artifact[jar:org.bouncycastle:bcprov-jdk15on:1.55] to[lib/bcprov-jdk15on.jar]
2026-12-22T21:02:47.9923910Z [INFO] Copying artifact[jar:net.sf.jasperreports:jasperreports:6.19.1] to[lib/jasperreports.jar]
2026-12-22T21:02:48.0221544Z [INFO] Copying artifact[jar:commons-beanutils:commons-beanutils:1.9.4] to[lib/commons-beanutils.jar]
2026-12-22T21:02:48.0235198Z [INFO] Copying artifact[jar:commons-digester:commons-digester:2.1] to[lib/commons-digester.jar]
2026-12-22T21:02:48.0247806Z [INFO] Copying artifact[jar:org.apache.commons:commons-collections4:4.2] to[lib/commons-collections4.jar]
2026-12-22T21:02:48.0290700Z [INFO] Copying artifact[jar:org.jfree:jcommon:1.0.23] to[lib/jcommon.jar]
2026-12-22T21:02:48.0310318Z [INFO] Copying artifact[jar:org.jfree:jfreechart:1.0.19] to[lib/jfreechart.jar]
2026-12-22T21:02:48.0394030Z [INFO] Copying artifact[jar:org.eclipse.jdt:ecj:3.21.0] to[lib/ecj.jar]
2026-12-22T21:02:48.0553447Z [INFO] Copying artifact[jar:com.fasterxml.jackson.dataformat:jackson-dataformat-xml:2.13.1] to[lib/jackson-dataformat-xml.jar]
2026-12-22T21:02:48.0562165Z [INFO] Copying artifact[jar:org.codehaus.woodstox:stax2-api:4.2.1] to[lib/stax2-api.jar]
2026-12-22T21:02:48.0574427Z [INFO] Copying artifact[jar:com.fasterxml.woodstox:woodstox-core:6.2.7] to[lib/woodstox-core.jar]
2026-12-22T21:02:48.0660880Z [INFO] Copying artifact[jar:com.lowagie:itext:2.1.7] to[lib/itext.jar]
2026-12-22T21:02:48.0732653Z [INFO] Could not find manifest file: /opt/ads-agent/_work/13754/s/siavl/ear/target/siavl-ear/META-INF/MANIFEST.MF - Generating one
2026-12-22T21:02:48.1721083Z [INFO] Building jar: /opt/ads-agent/_work/13754/s/siavl/ear/target/siavl-ear.ear
2026-12-22T21:02:50.4452219Z [INFO] 
2026-12-22T21:02:50.4453128Z [INFO] --- maven-install-plugin:2.4:install (default-install) @ siavl-ear ---
2026-12-22T21:02:50.4465100Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/ear/target/siavl-ear.ear to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-ear/0.1.0.2/siavl-ear-0.1.0.2.ear
2026-12-22T21:02:50.5219766Z [INFO] Installing /opt/ads-agent/_work/13754/s/siavl/ear/pom.xml to /opt/ads-agent/.m2/repository/br/gov/caixa/bsb/siavl/siavl-ear/0.1.0.2/siavl-ear-0.1.0.2.pom
2026-12-22T21:02:50.5254909Z [INFO] ------------------------------------------------------------------------
2026-12-22T21:02:50.5255316Z [INFO] Reactor Summary for siavl 0.1.0.2:
2026-12-22T21:02:50.5255467Z [INFO] 
2026-12-22T21:02:50.5255643Z [INFO] siavl .............................................. SUCCESS [  0.153 s]
2026-12-22T21:02:50.5256705Z [INFO] siavl-ejb .......................................... SUCCESS [ 18.259 s]
2026-12-22T21:02:50.5257846Z [INFO] siavl-web .......................................... SUCCESS [  2.750 s]
2026-12-22T21:02:50.5258263Z [INFO] siavl-api .......................................... SUCCESS [  1.081 s]
2026-12-22T21:02:50.5258647Z [INFO] siavl-api-internet ................................. SUCCESS [  0.632 s]
2026-12-22T21:02:50.5258949Z [INFO] siavl-ear .......................................... SUCCESS [  3.187 s]
2026-12-22T21:02:50.5259230Z [INFO] ------------------------------------------------------------------------
2026-12-22T21:02:50.5259417Z [INFO] BUILD SUCCESS
2026-12-22T21:02:50.5259666Z [INFO] ------------------------------------------------------------------------
2026-12-22T21:02:50.5259871Z [INFO] Total time:  26.150 s
2026-12-22T21:02:50.5260131Z [INFO] Finished at: 2026-12-22T18:02:50-03:00
2026-12-22T21:02:50.5260409Z [INFO] ------------------------------------------------------------------------
2026-12-22T21:02:50.6524121Z ##[section]Finishing: Maven
