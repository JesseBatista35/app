Skip to content
GitHub Enterprise
Users managed by Caixa Economica Federal
caixagithub
sibko-pos-venda-mfe-pnc
Repository navigation
Code
Issues
Pull requests
5
 (5)
Actions
Projects
Wiki
Security and quality
24
 (24)
Insights
Settings
Quality Assurance Projects Workflow
caixagithub/sibko-pos-venda-mfe-pnc_235/merge_45999232281.466 #466
All jobs
Run details
Annotations
2 errors and 2 warnings
QA / Quality Assurance
failed 2 hours ago in 6m 5s
Search logs
10s
1s
16s
1s
0s
0s
0s
0s
0s
5m 28s
  20:16:24.429 WARN: Property 'sonar.verbose' with value 'true' is overridden with value 'false'
  20:16:24.434 INFO: Scanner configuration file: /home/runner/.sonar/sonar-scanner-4.6.2.2472-linux/conf/sonar-scanner.properties
  20:16:24.434 INFO: Project root configuration file: NONE
  20:16:24.458 INFO: SonarScanner 4.6.2.2472
  20:16:24.458 INFO: Java 11.0.11 AdoptOpenJDK (64-bit)
  20:16:24.458 INFO: Linux 6.8.0-1073-azure amd64
  20:16:24.567 DEBUG: keyStore is : 
  20:16:24.567 DEBUG: keyStore type is : pkcs12
  20:16:24.567 DEBUG: keyStore provider is : 
  20:16:24.567 DEBUG: init keystore
  20:16:24.568 DEBUG: init keymanager of type SunX509
  20:16:24.661 DEBUG: Create: /home/runner/.sonar/cache
  20:16:24.662 INFO: User cache: /home/runner/.sonar/cache
  20:16:24.662 DEBUG: Create: /home/runner/.sonar/cache/_tmp
  20:16:24.664 DEBUG: Extract sonar-scanner-api-batch in temp...
  20:16:24.667 DEBUG: Get bootstrap index...
  20:16:24.667 DEBUG: Download: http://sonar-github.apps.produtos4.caixa/batch/index
  20:16:24.771 DEBUG: Get bootstrap completed
  20:16:24.775 DEBUG: Download http://sonar-github.apps.produtos4.caixa/batch/file?name=sonar-scanner-engine-community-12.30.0.3186.jar to /home/runner/.sonar/cache/_tmp/fileCache9470549805683107812.tmp
  20:16:25.926 DEBUG: Create isolated classloader...
  20:16:25.934 DEBUG: Start temp cleaning...
  20:16:25.937 DEBUG: Temp cleaning done
  20:16:25.937 INFO: Scanner configuration file: /home/runner/.sonar/sonar-scanner-4.6.2.2472-linux/conf/sonar-scanner.properties
  20:16:25.937 INFO: Project root configuration file: NONE
  20:16:25.938 DEBUG: Execution getVersion
  20:16:25.959 INFO: Analyzing on SonarQube server 12.30.0.3186
  20:16:25.959 INFO: Default locale: "en_US", source code encoding: "UTF-8"
  20:16:25.960 DEBUG: Work directory: /home/runner/_work/sibko-pos-venda-mfe-pnc/sibko-pos-venda-mfe-pnc/.scannerwork
  20:16:25.961 DEBUG: Execution execute
  20:16:25.964 INFO: ------------------------------------------------------------------------
  20:16:25.965 INFO: EXECUTION FAILURE
  20:16:25.965 INFO: ------------------------------------------------------------------------
  20:16:25.965 INFO: Total time: 1.532s
  20:16:25.976 INFO: Final Memory: 3M/40M
  20:16:25.976 INFO: ------------------------------------------------------------------------
  20:16:25.976 ERROR: Error during SonarScanner execution
  java.lang.UnsupportedClassVersionError: org/sonar/batch/bootstrapper/EnvironmentInformation has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
  	at java.base/java.lang.ClassLoader.defineClass1(Native Method)
  	at java.base/java.lang.ClassLoader.defineClass(Unknown Source)
  	at java.base/java.security.SecureClassLoader.defineClass(Unknown Source)
  	at java.base/java.net.URLClassLoader.defineClass(Unknown Source)
  	at java.base/java.net.URLClassLoader$1.run(Unknown Source)
  	at java.base/java.net.URLClassLoader$1.run(Unknown Source)
  	at java.base/java.security.AccessController.doPrivileged(Native Method)
  	at java.base/java.net.URLClassLoader.findClass(Unknown Source)
  	at org.sonarsource.scanner.api.internal.IsolatedClassloader.loadClass(IsolatedClassloader.java:82)
  	at java.base/java.lang.ClassLoader.loadClass(Unknown Source)
  	at org.sonarsource.scanner.api.internal.batch.DefaultBatchFactory.createBatch(DefaultBatchFactory.java:32)
  	at org.sonarsource.scanner.api.internal.batch.BatchIsolatedLauncher.execute(BatchIsolatedLauncher.java:46)
  	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
  	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
  	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
  	at java.base/java.lang.reflect.Method.invoke(Unknown Source)
  	at org.sonarsource.scanner.api.internal.IsolatedLauncherProxy.invoke(IsolatedLauncherProxy.java:60)
  	at com.sun.proxy.$Proxy0.execute(Unknown Source)
  	at org.sonarsource.scanner.api.EmbeddedScanner.doExecute(EmbeddedScanner.java:189)
  	at org.sonarsource.scanner.api.EmbeddedScanner.execute(EmbeddedScanner.java:138)
  	at org.sonarsource.scanner.cli.Main.execute(Main.java:112)
  	at org.sonarsource.scanner.cli.Main.execute(Main.java:75)
  	at org.sonarsource.scanner.cli.Main.main(Main.java:61)
  Error: Process completed with exit code 1.
Run SonarQube Scanner
1m 27s
0s
0s
0s
0s
1s
0s


me ajuda a resovler esse problema
