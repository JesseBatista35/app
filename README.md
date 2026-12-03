2026-12-03T14:39:17.4220837Z ##[section]Starting: Initialize job
2026-12-03T14:39:17.4222646Z Agent name: 'AgentMobile-015'
2026-12-03T14:39:17.4222885Z Agent machine name: 'cadsvaprlx015'
2026-12-03T14:39:17.4223133Z Current agent version: '3.225.2'
2026-12-03T14:39:17.4236603Z Agent running as: 'sadscp01'
2026-12-03T14:39:17.4244638Z Prepare release directory.
2026-12-03T14:39:17.4249977Z ReleaseId=564861, TeamProjectId=98fe0311-ffd2-418a-9d0d-507043380abd, ReleaseDefinitionName=SIECO-Android-ORIGINAL
2026-12-03T14:39:17.4304545Z Release folder: /opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/r14/a
2026-12-03T14:39:17.4395942Z Environment variables available are below.  Note that these environment variables can be referred to in the task (in the ReleaseDefinition) by replacing "_" with "." e.g. AGENT_NAME environment variable can be referenced using Agent.Name in the ReleaseDefinition: 
				[ADAPTERGROUPID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[AGENT_ACCEPTTEEEULA] --> [True]
				[AGENT_CLOUDID] --> []
				[AGENT_DISABLELOGPLUGIN_TESTFILEPUBLISHERPLUGIN] --> [true]
				[AGENT_DISABLELOGPLUGIN_TESTRESULTLOGPLUGIN] --> [true]
				[AGENT_HOMEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024]
				[AGENT_ID] --> [1551]
				[AGENT_ISSELFHOSTED] --> [1]
				[AGENT_JOBNAME] --> [Agent job]
				[AGENT_MACHINENAME] --> [cadsvaprlx015]
				[AGENT_NAME] --> [AgentMobile-015]
				[AGENT_OS] --> [Linux]
				[AGENT_OSARCHITECTURE] --> [X64]
				[AGENT_READONLYVARIABLES] --> [true]
				[AGENT_RELEASEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/r14/a]
				[AGENT_RETAINDEFAULTENCODING] --> [false]
				[AGENT_ROOTDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads]
				[AGENT_SKIPCERTVALIDATION] --> [True]
				[AGENT_TASKRESTRICTIONSENFORCEMENTMODE] --> [Enabled]
				[AGENT_TEMPDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/_temp]
				[AGENT_TOOLSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/_tool]
				[AGENT_USEWORKSPACEID] --> [true]
				[AGENT_VERSION] --> [3.225.2]
				[AGENT_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads]
				[ALGSIGNER] --> [SHA-256]
				[ALIAS_KEYSTORE] --> ["caixa keystore"]
				[ANSIBLE_INVENTORY] --> [/opt/ads-agent/esteira-qa/hosts]
				[AZURE_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__564861_2626387_1]
				[AZUSER] --> [s736639]
				[BT_API_URL] --> [https://sicsn.caixa/BeyondTrust/api/public/v3]
				[BUILD_ARTIFACTSTAGINGDIRECTORY] --> [$(SYSTEM.ARTIFACTSDIRECTORY)]
				[BUILD_BUILDID] --> [ee19c95833aaed6ad098b1bf4d5498e536d2e14a]
				[BUILD_BUILDNUMBER] --> [ee19c958]
				[BUILD_DEFINITIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_DEFINITIONNAME] --> [SIECO-Android]
				[BUILD_DEFINTIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_PROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[BUILD_PROJECTNAME] --> [Caixa]
				[BUILD_REPOSITORY_ID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[BUILD_REPOSITORY_NAME] --> [SIECO-Android]
				[BUILD_REPOSITORY_PROVIDER] --> [Git]
				[BUILD_REPOSITORY_URI] --> [https://devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[BUILD_SOURCEBRANCH] --> [release/1.4.8-rc1]
				[BUILD_SOURCEVERSION] --> [ee19c95833aaed6ad098b1bf4d5498e536d2e14a]
				[BUILD_TOOLS] --> [29.0.3]
				[BUILD_TYPE] --> [Git]
				[BUILDGRADLE] --> [gradle clean assembleDev -PversionApp=1.4.8 -PversionCode=${CodeNew}]
				[DIRAPP] --> [apk]
				[DIR_ANSIBLE] --> [esteira-qa]
				[DOTNET_TESTARGS] --> [--configuration Release --collect "code coverage"]
				[EXTAPP] --> [apk]
				[FIREBASE_GROUPS] --> [teste-de-qualidade]
				[FIREBASE_ID_APP] --> [1:312090002901:android:7f86585e9c7483a3dc695c]
				[FIREBASE_NOTE] --> [branch, commit, descrição]
				[FIREBASE_NOTES] --> [Dev, 1.4.8 ($(( 271564861 + 0 ))): branch, commit, descrição]
				[FORTIFY_API] --> [https://novocodigoseguro.caixa/ssc/api/v1]
				[FORTIFY_BUILD] --> [assembleDev]
				[FORTIFY_BUILD_FILE] --> [.]
				[FORTIFY_DISABLE] --> [gecmi]
				[FORTIFY_POOL_COMPLEX_NOVO] --> [55e6b358-710a-4c3d-ad15-4a3ec96c3dca]
				[FORTIFY_POOL_DIAMOND_NOVO] --> [9fa96d5a-3b13-4ecb-8639-e2ec97d1b4e9]
				[FORTIFY_POOL_GOLD_NOVO] --> [25b9ff35-8b38-4a58-a54b-40b46436b3a1]
				[FORTIFY_POOL_MONOLITO_NOVO] --> [7c2e05fb-2f1d-4045-ac12-69c806df50be]
				[FORTIFY_POOL_SILVER_NOVO] --> [794601f7-da27-467b-a734-06f92c4d63aa]
				[FORTIFY_REGEX] --> ['(?:\*\/)?(\d{1,3}\.\d{1,3}\.\d{1,3})']
				[FORTIFY_REGISTRY_USERNAME] --> [ads-sa]
				[FORTIFY_SENSOR_VERSION] --> [24.4]
				[FORTIFY_URL] --> [https://sast.caixa/ssc]
				[FORTIFY_URL_CONTROLLER] --> [http://sast.caixa/scancentral-ctrl]
				[FORTIFY_USER] --> [admin]
				[GITNAME] --> [devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[GITURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/git/repositories/ce181b11-13b7-4851-a0db-b3247860e4ca]
				[GITUSER] --> [s736639]
				[GIT_TERMINAL_PROMPT] --> [0]
				[GRADLEVERSION] --> [$(awk '/distributionUrl/ {print $0}' $(System.DefaultWorkingDirectory)/SIECO-Android/gradle/wrapper/gradle-wrapper.properties | sed 's/.*gradle-\(.*\)-.*/\1/g')]
				[GRADLE_PATH] --> [build.gradle]
				[HOME_ADS_AGENT] --> [/opt/ads-agent]
				[JAVAVERSION] --> [17.0.7]
				[JAVA_HOME] --> [/opt/ferramentas/jdk/jdk17.0.7]
				[KEYSTORE] --> [Caixakeystore]
				[KEYSTORE_SECUREFILEPATH] --> [/etc/pki/ca-trust/source/anchors/keystore-ssc24.jks]
				[MOBILEFIRST] --> [SIECO-Android-ORIGINAL-DES]
				[MSDEPLOY_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__564861_2626387_1]
				[N] --> [0]
				[NAMEAPP] --> [Ecobranca]
				[NAMEAPPNEXUS] --> [ecobrancamobile]
				[NEXUSURL] --> [http://binario.caixa:8081/repository/caixa-adapters-zip/]
				[NEXUS_INTERNO_USER] --> [pipeline-agil]
				[NEXUS_REPOSITORY_ID] --> [NEXUS_INTERNO]
				[NEXUS_URL_ANGULAR_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases/angular]
				[NEXUS_URL_ANGULAR_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots/angular]
				[NEXUS_URL_ASP_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases/asp]
				[NEXUS_URL_ASP_SNAPHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots/asp]
				[NEXUS_URL_CAIXA_GROUP] --> [http://binario.caixa:8081/repository/caixa-group-br/]
				[NEXUS_URL_DOTNET_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases/dotnet]
				[NEXUS_URL_DOTNET_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots/dotnet]
				[NEXUS_URL_MAVEN_RELEASE] --> [http://binario.caixa:8081/repository/releases]
				[NEXUS_URL_MAVEN_SNAPSHOT] --> [http://binario.caixa:8081/repository/snapshots]
				[NEXUS_URL_NODE_INTERNAL_RELEASE] --> [http://binario.caixa:8081/repository/npm-internal]
				[NEXUS_URL_NODE_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases/node]
				[NEXUS_URL_NODE_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots/node]
				[NEXUS_URL_NPM_RELEASE] --> [http://binario.caixa:8081/repository/caixa-npm-releases/]
				[NEXUS_URL_NPM_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-npm-snapshots/]
				[NEXUS_URL_PHP_RELEASE] --> [http://binario.caixa:8081/repository/caixa-php-releases]
				[NEXUS_URL_PHP_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-php-snapshots]
				[NEXUS_URL_RAW_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases]
				[NEXUS_URL_RAW_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots]
				[NEXUS_URL_ZCONBT_RELEASE] --> [http://binario.caixa:8081/repository/caixa-raw-releases/zconbt]
				[NEXUS_URL_ZCONBT_SNAPSHOT] --> [http://binario.caixa:8081/repository/caixa-raw-snapshots/zconbt]
				[NODE_EXTRA_CA_CERTS] --> [/etc/pki/ca-trust/source/anchors/AC-V4.cer]
				[OKD_KAFKA] --> [api.kafka-nprd.caixa:6443]
				[OLDVERSIONAPP] --> [1.1.0]
				[PACKAGEID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[PATCH] --> [125]
				[PLATFORM] --> [android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_BUILDID] --> [ee19c95833aaed6ad098b1bf4d5498e536d2e14a]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_BUILDNUMBER] --> [ee19c958]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINITIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINITIONNAME] --> [SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_DEFINTIONID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_PROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_PROJECTNAME] --> [Caixa]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_ID] --> [ce181b11-13b7-4851-a0db-b3247860e4ca]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_NAME] --> [SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_PROVIDER] --> [Git]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_REPOSITORY_URI] --> [https://devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_SOURCEBRANCH] --> [release/1.4.8-rc1]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_SOURCEVERSION] --> [ee19c95833aaed6ad098b1bf4d5498e536d2e14a]
				[RELEASE_ARTIFACTS_SIECO-ANDROID_TYPE] --> [Git]
				[RELEASE_ATTEMPTNUMBER] --> [1]
				[RELEASE_DEFINITIONENVIRONMENTID] --> [1924]
				[RELEASE_DEFINITIONID] --> [486]
				[RELEASE_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[RELEASE_DEPLOYMENT_REQUESTEDFOR] --> [Jacqueline de Moura Oliveira Negreiros]
				[RELEASE_DEPLOYMENT_REQUESTEDFOREMAIL] --> [f915141@corp.caixa.gov.br]
				[RELEASE_DEPLOYMENT_REQUESTEDFORID] --> [69c2db1b-a5ad-4da0-99b7-d2b3ef9affbf]
				[RELEASE_DEPLOYMENT_STARTTIME] --> [2026-12-03 14:39:12Z]
				[RELEASE_DEPLOYMENTID] --> [885078]
				[RELEASE_DEPLOYPHASEID] --> [871031]
				[RELEASE_ENVIRONMENTID] --> [2626387]
				[RELEASE_ENVIRONMENTNAME] --> [DES]
				[RELEASE_ENVIRONMENTS_DES_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_DES_STATUS] --> [InProgress]
				[RELEASE_ENVIRONMENTS_HMP_-_BUILD,_FIREBASE_E_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_BUILD_E_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_TQS_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTURI] --> [vstfs:///ReleaseManagement/Environment/2626387]
				[RELEASE_PRIMARYARTIFACTSOURCEALIAS] --> [SIECO-Android]
				[RELEASE_REASON] --> [Manual]
				[RELEASE_RELEASEDESCRIPTION] --> [Versão candidata a release.]
				[RELEASE_RELEASEID] --> [564861]
				[RELEASE_RELEASENAME] --> [1.4.8 - ($(( 271564861 + 0 ))) - 564861]
				[RELEASE_RELEASEURI] --> [vstfs:///ReleaseManagement/Release/564861]
				[RELEASE_RELEASEWEBURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?releaseId=564861&_a=release-summary]
				[RELEASE_REQUESTEDFOR] --> [Jacqueline de Moura Oliveira Negreiros]
				[RELEASE_REQUESTEDFOREMAIL] --> [f915141@corp.caixa.gov.br]
				[RELEASE_REQUESTEDFORID] --> [69c2db1b-a5ad-4da0-99b7-d2b3ef9affbf]
				[RELEASE_SKIPARTIFACTSDOWNLOAD] --> [False]
				[RELEASE_TRIGGERINGARTIFACT_ALIAS] --> []
				[REQUESTEDFORID] --> [69c2db1b-a5ad-4da0-99b7-d2b3ef9affbf]
				[SCANCENTRAL_URL] --> [http://scancentral.apps.produtos4.caixa/scancentral-ctrl]
				[SONARPROJECTKEY] --> [SIECO-Android-ORIGINAL]
				[SONARPROJECTNAME] --> [SIECO-Android-ORIGINAL]
				[SONAR_DISABLE] --> [false]
				[SSC_URL] --> [https://novocodigoseguro.caixa/ssc]
				[SYSTEM] --> [release]
				[SYSTEM_ACCESSTOKEN] --> [***]
				[SYSTEM_ARTIFACTSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/r14/a]
				[SYSTEM_COLLECTIONID] --> [7b4c9d5c-b041-4798-8dcb-fb11786a173b]
				[SYSTEM_COLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_CULTURE] --> [en-US]
				[SYSTEM_DEBUG] --> [true]
				[SYSTEM_DEFAULTWORKINGDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/r14/a]
				[SYSTEM_DEFINITIONID] --> [486]
				[SYSTEM_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[SYSTEM_ENABLEACCESSTOKEN] --> [True]
				[SYSTEM_HOSTTYPE] --> [release]
				[SYSTEM_ISDOCKERCONTAINER] --> [0]
				[SYSTEM_ISSCHEDULED] --> [False]
				[SYSTEM_JOBATTEMPT] --> [1]
				[SYSTEM_JOBDISPLAYNAME] --> [Agent job]
				[SYSTEM_JOBID] --> [c6a6d361-e819-5844-74f7-8ac74e5a5be4]
				[SYSTEM_JOBIDENTIFIER] --> [Stage_98fe0311ffd2418a9d0d507043380abd_1924_1.Phase_1.__default]
				[SYSTEM_JOBNAME] --> [__default]
				[SYSTEM_JOBPARALLELISMTAG] --> [Private]
				[SYSTEM_JOBPOSITIONINPHASE] --> [1]
				[SYSTEM_JOBTIMEOUT] --> [0]
				[SYSTEM_PHASEATTEMPT] --> [1]
				[SYSTEM_PHASEDISPLAYNAME] --> [Agent job]
				[SYSTEM_PHASEID] --> [4c9c0659-6b19-5179-2b3d-9c265ea4b2d3]
				[SYSTEM_PHASENAME] --> [Phase_1]
				[SYSTEM_PIPELINESTARTTIME] --> [2026-12-03 11:39:14-03:00]
				[SYSTEM_PLANID] --> [4ff9b788-c015-474e-8fd7-12422479debf]
				[SYSTEM_SERVERTYPE] --> [OnPremises]
				[SYSTEM_STAGEATTEMPT] --> [1]
				[SYSTEM_STAGEDISPLAYNAME] --> [DES]
				[SYSTEM_STAGEID] --> [c28c4869-7bb1-50d6-8afd-033985789993]
				[SYSTEM_STAGENAME] --> [Stage_98fe0311ffd2418a9d0d507043380abd_1924_1]
				[SYSTEM_TASKDEFINITIONSURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONCOLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONSERVERURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMPROJECT] --> [Caixa]
				[SYSTEM_TEAMPROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[SYSTEM_TIMELINEID] --> [4ff9b788-c015-474e-8fd7-12422479debf]
				[SYSTEM_TOTALJOBSINPHASE] --> [1]
				[SYSTEM_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads]
				[TYPEAPP] --> [Dev]
				[URL_CRQ] --> [https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao]
				[VERSIONAPP] --> [1.4.8]
				[VERSIONBUILD] --> [564861]
				[VERSIONCODE] --> [$(( 271564861 + 0 ))]
2026-12-03T14:39:17.5684207Z Download all required tasks.
2026-12-03T14:39:17.5799242Z ##[debug]Task 'Bash' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0'.
2026-12-03T14:39:17.5801004Z ##[debug]Task 'script-retryer' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-2024/work_ads/_tasks/script-retryer_e35ddd89-43d7-45d7-9245-0250dd1eec52/0.1.6'.
2026-12-03T14:39:17.5803156Z ##[debug]Task 'Validação de Integridade' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5834127Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5863417Z ##[debug]succeeded
2026-12-03T14:39:17.5866144Z ##[debug](
2026-12-03T14:39:17.5869849Z ##[debug])
2026-12-03T14:39:17.5890928Z ##[debug]Task 'Log - Branch expirada' has following condition: 'failed()'.
2026-12-03T14:39:17.5892048Z ##[debug]Parsing expression: <failed()>
2026-12-03T14:39:17.5892249Z ##[debug]failed
2026-12-03T14:39:17.5892383Z ##[debug](
2026-12-03T14:39:17.5893201Z ##[debug])
2026-12-03T14:39:17.5905326Z ##[debug]Task 'Verifica Versão do Pacote no Binario' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5905746Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5905907Z ##[debug]succeeded
2026-12-03T14:39:17.5906008Z ##[debug](
2026-12-03T14:39:17.5906154Z ##[debug])
2026-12-03T14:39:17.5918229Z ##[debug]Task 'Verifica Versão da Tag no Repositório' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5918605Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5918752Z ##[debug]succeeded
2026-12-03T14:39:17.5919010Z ##[debug](
2026-12-03T14:39:17.5919118Z ##[debug])
2026-12-03T14:39:17.5931458Z ##[debug]Task 'Build Gradle' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5932027Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5932181Z ##[debug]succeeded
2026-12-03T14:39:17.5932279Z ##[debug](
2026-12-03T14:39:17.5932382Z ##[debug])
2026-12-03T14:39:17.5944480Z ##[debug]Task 'Assinatura do Aplicativo - Android' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5944832Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5944979Z ##[debug]succeeded
2026-12-03T14:39:17.5945079Z ##[debug](
2026-12-03T14:39:17.5945178Z ##[debug])
2026-12-03T14:39:17.5957410Z ##[debug]Task 'Nexus Upload - APP' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5957766Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5957910Z ##[debug]succeeded
2026-12-03T14:39:17.5958006Z ##[debug](
2026-12-03T14:39:17.5958107Z ##[debug])
2026-12-03T14:39:17.5970048Z ##[debug]Task 'Criação de Tag - Version-typeApp-Build' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5970408Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5970550Z ##[debug]succeeded
2026-12-03T14:39:17.5970648Z ##[debug](
2026-12-03T14:39:17.5970746Z ##[debug])
2026-12-03T14:39:17.5982660Z ##[debug]Task 'Atualiza nome da Release - Android Default' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5983104Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5983253Z ##[debug]succeeded
2026-12-03T14:39:17.5983354Z ##[debug](
2026-12-03T14:39:17.5983452Z ##[debug])
2026-12-03T14:39:17.5995408Z ##[debug]Task 'Atualiza nome da Release - Android Default' has following condition: 'succeeded()'.
2026-12-03T14:39:17.5995774Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.5995916Z ##[debug]succeeded
2026-12-03T14:39:17.5996013Z ##[debug](
2026-12-03T14:39:17.5996112Z ##[debug])
2026-12-03T14:39:17.6008032Z ##[debug]Task 'Definindo Version no Fortify' has following condition: 'succeeded()'.
2026-12-03T14:39:17.6008425Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.6008578Z ##[debug]succeeded
2026-12-03T14:39:17.6008675Z ##[debug](
2026-12-03T14:39:17.6008778Z ##[debug])
2026-12-03T14:39:17.6020806Z ##[debug]Task 'Checagem de bypass' has following condition: 'and(succeeded(), ne(variables['p_language'], 'dotnet'))'.
2026-12-03T14:39:17.6021264Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['p_language'], 'dotnet'))>
2026-12-03T14:39:17.6021428Z ##[debug]and
2026-12-03T14:39:17.6021522Z ##[debug](
2026-12-03T14:39:17.6023057Z ##[debug]..succeeded
2026-12-03T14:39:17.6023186Z ##[debug](
2026-12-03T14:39:17.6024178Z ##[debug]..)
2026-12-03T14:39:17.6024296Z ##[debug]..,
2026-12-03T14:39:17.6025834Z ##[debug]..ne
2026-12-03T14:39:17.6025940Z ##[debug](
2026-12-03T14:39:17.6026331Z ##[debug]....variables
2026-12-03T14:39:17.6029769Z ##[debug]....[
2026-12-03T14:39:17.6041896Z ##[debug]......'p_language'
2026-12-03T14:39:17.6051340Z ##[debug]....]
2026-12-03T14:39:17.6052540Z ##[debug]....,
2026-12-03T14:39:17.6052748Z ##[debug]....'dotnet'
2026-12-03T14:39:17.6052890Z ##[debug]..)
2026-12-03T14:39:17.6053180Z ##[debug])
2026-12-03T14:39:17.6065363Z ##[debug]Task 'Definindo variáveis Fortify' has following condition: 'and(succeeded(), ne(variables['fortify_disable'], 'gecmi'))'.
2026-12-03T14:39:17.6066192Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['fortify_disable'], 'gecmi'))>
2026-12-03T14:39:17.6066391Z ##[debug]and
2026-12-03T14:39:17.6066491Z ##[debug](
2026-12-03T14:39:17.6066639Z ##[debug]..succeeded
2026-12-03T14:39:17.6066744Z ##[debug](
2026-12-03T14:39:17.6066863Z ##[debug]..)
2026-12-03T14:39:17.6066974Z ##[debug]..,
2026-12-03T14:39:17.6067080Z ##[debug]..ne
2026-12-03T14:39:17.6067256Z ##[debug](
2026-12-03T14:39:17.6067384Z ##[debug]....variables
2026-12-03T14:39:17.6067546Z ##[debug]....[
2026-12-03T14:39:17.6067692Z ##[debug]......'fortify_disable'
2026-12-03T14:39:17.6067821Z ##[debug]....]
2026-12-03T14:39:17.6067924Z ##[debug]....,
2026-12-03T14:39:17.6068043Z ##[debug]....'gecmi'
2026-12-03T14:39:17.6068321Z ##[debug]..)
2026-12-03T14:39:17.6068424Z ##[debug])
2026-12-03T14:39:17.6080621Z ##[debug]Task 'Criando Application no Fortify' has following condition: 'and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))'.
2026-12-03T14:39:17.6081275Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))>
2026-12-03T14:39:17.6081469Z ##[debug]and
2026-12-03T14:39:17.6081565Z ##[debug](
2026-12-03T14:39:17.6081684Z ##[debug]..succeeded
2026-12-03T14:39:17.6081785Z ##[debug](
2026-12-03T14:39:17.6081886Z ##[debug]..)
2026-12-03T14:39:17.6081989Z ##[debug]..,
2026-12-03T14:39:17.6082090Z ##[debug]..ne
2026-12-03T14:39:17.6082186Z ##[debug](
2026-12-03T14:39:17.6082302Z ##[debug]....variables
2026-12-03T14:39:17.6082403Z ##[debug]....[
2026-12-03T14:39:17.6082552Z ##[debug]......'fortify_disable'
2026-12-03T14:39:17.6082661Z ##[debug]....]
2026-12-03T14:39:17.6082760Z ##[debug]....,
2026-12-03T14:39:17.6082880Z ##[debug]....'gecmi'
2026-12-03T14:39:17.6083045Z ##[debug]..)
2026-12-03T14:39:17.6083158Z ##[debug]..,
2026-12-03T14:39:17.6083261Z ##[debug]..ne
2026-12-03T14:39:17.6083356Z ##[debug](
2026-12-03T14:39:17.6083469Z ##[debug]....variables
2026-12-03T14:39:17.6083575Z ##[debug]....[
2026-12-03T14:39:17.6083707Z ##[debug]......'p_language'
2026-12-03T14:39:17.6083819Z ##[debug]....]
2026-12-03T14:39:17.6083915Z ##[debug]....,
2026-12-03T14:39:17.6084027Z ##[debug]....'dotnet'
2026-12-03T14:39:17.6084133Z ##[debug]..)
2026-12-03T14:39:17.6084226Z ##[debug])
2026-12-03T14:39:17.6096069Z ##[debug]Task 'Criando Version no Fortify' has following condition: 'and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))'.
2026-12-03T14:39:17.6096601Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))>
2026-12-03T14:39:17.6096798Z ##[debug]and
2026-12-03T14:39:17.6096898Z ##[debug](
2026-12-03T14:39:17.6097303Z ##[debug]..succeeded
2026-12-03T14:39:17.6097533Z ##[debug](
2026-12-03T14:39:17.6097712Z ##[debug]..)
2026-12-03T14:39:17.6097883Z ##[debug]..,
2026-12-03T14:39:17.6098001Z ##[debug]..ne
2026-12-03T14:39:17.6098097Z ##[debug](
2026-12-03T14:39:17.6098212Z ##[debug]....variables
2026-12-03T14:39:17.6098332Z ##[debug]....[
2026-12-03T14:39:17.6098475Z ##[debug]......'fortify_disable'
2026-12-03T14:39:17.6098594Z ##[debug]....]
2026-12-03T14:39:17.6098696Z ##[debug]....,
2026-12-03T14:39:17.6098810Z ##[debug]....'gecmi'
2026-12-03T14:39:17.6098915Z ##[debug]..)
2026-12-03T14:39:17.6099015Z ##[debug]..,
2026-12-03T14:39:17.6099113Z ##[debug]..ne
2026-12-03T14:39:17.6099194Z ##[debug](
2026-12-03T14:39:17.6099307Z ##[debug]....variables
2026-12-03T14:39:17.6099418Z ##[debug]....[
2026-12-03T14:39:17.6099540Z ##[debug]......'p_language'
2026-12-03T14:39:17.6099654Z ##[debug]....]
2026-12-03T14:39:17.6099754Z ##[debug]....,
2026-12-03T14:39:17.6099868Z ##[debug]....'dotnet'
2026-12-03T14:39:17.6099976Z ##[debug]..)
2026-12-03T14:39:17.6100070Z ##[debug])
2026-12-03T14:39:17.6115824Z ##[debug]Task 'Herdando Atributos' has following condition: 'and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))'.
2026-12-03T14:39:17.6116590Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))>
2026-12-03T14:39:17.6116830Z ##[debug]and
2026-12-03T14:39:17.6116975Z ##[debug](
2026-12-03T14:39:17.6117232Z ##[debug]..succeeded
2026-12-03T14:39:17.6117376Z ##[debug](
2026-12-03T14:39:17.6117528Z ##[debug]..)
2026-12-03T14:39:17.6117683Z ##[debug]..,
2026-12-03T14:39:17.6117835Z ##[debug]..ne
2026-12-03T14:39:17.6117977Z ##[debug](
2026-12-03T14:39:17.6118147Z ##[debug]....variables
2026-12-03T14:39:17.6118318Z ##[debug]....[
2026-12-03T14:39:17.6118536Z ##[debug]......'fortify_disable'
2026-12-03T14:39:17.6118674Z ##[debug]....]
2026-12-03T14:39:17.6118830Z ##[debug]....,
2026-12-03T14:39:17.6118999Z ##[debug]....'gecmi'
2026-12-03T14:39:17.6119246Z ##[debug]..)
2026-12-03T14:39:17.6119401Z ##[debug]..,
2026-12-03T14:39:17.6119566Z ##[debug]..ne
2026-12-03T14:39:17.6119709Z ##[debug](
2026-12-03T14:39:17.6119923Z ##[debug]....variables
2026-12-03T14:39:17.6120114Z ##[debug]....[
2026-12-03T14:39:17.6120373Z ##[debug]......'p_language'
2026-12-03T14:39:17.6120537Z ##[debug]....]
2026-12-03T14:39:17.6120688Z ##[debug]....,
2026-12-03T14:39:17.6120863Z ##[debug]....'dotnet'
2026-12-03T14:39:17.6121020Z ##[debug]..)
2026-12-03T14:39:17.6121167Z ##[debug])
2026-12-03T14:39:17.6214770Z ##[debug]Task 'Iniciando Análise no Fortify' has following condition: 'and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))'.
2026-12-03T14:39:17.6215886Z ##[debug]Parsing expression: <and(succeeded(), ne(variables['fortify_disable'], 'gecmi'), ne(variables['p_language'], 'dotnet'))>
2026-12-03T14:39:17.6216110Z ##[debug]and
2026-12-03T14:39:17.6216212Z ##[debug](
2026-12-03T14:39:17.6216534Z ##[debug]..succeeded
2026-12-03T14:39:17.6216632Z ##[debug](
2026-12-03T14:39:17.6216770Z ##[debug]..)
2026-12-03T14:39:17.6216888Z ##[debug]..,
2026-12-03T14:39:17.6216995Z ##[debug]..ne
2026-12-03T14:39:17.6217088Z ##[debug](
2026-12-03T14:39:17.6217223Z ##[debug]....variables
2026-12-03T14:39:17.6217353Z ##[debug]....[
2026-12-03T14:39:17.6217504Z ##[debug]......'fortify_disable'
2026-12-03T14:39:17.6217835Z ##[debug]....]
2026-12-03T14:39:17.6217939Z ##[debug]....,
2026-12-03T14:39:17.6218055Z ##[debug]....'gecmi'
2026-12-03T14:39:17.6218160Z ##[debug]..)
2026-12-03T14:39:17.6218261Z ##[debug]..,
2026-12-03T14:39:17.6218360Z ##[debug]..ne
2026-12-03T14:39:17.6218451Z ##[debug](
2026-12-03T14:39:17.6218566Z ##[debug]....variables
2026-12-03T14:39:17.6218674Z ##[debug]....[
2026-12-03T14:39:17.6218802Z ##[debug]......'p_language'
2026-12-03T14:39:17.6218913Z ##[debug]....]
2026-12-03T14:39:17.6219014Z ##[debug]....,
2026-12-03T14:39:17.6219126Z ##[debug]....'dotnet'
2026-12-03T14:39:17.6219233Z ##[debug]..)
2026-12-03T14:39:17.6219327Z ##[debug])
2026-12-03T14:39:17.6233942Z ##[debug]Task 'Revogando Token' has following condition: 'always()'.
2026-12-03T14:39:17.6234667Z ##[debug]Parsing expression: <always()>
2026-12-03T14:39:17.6234893Z ##[debug]always
2026-12-03T14:39:17.6235045Z ##[debug](
2026-12-03T14:39:17.6237122Z ##[debug])
2026-12-03T14:39:17.6251267Z ##[debug]Task 'Download App - Nexus' has following condition: 'succeeded()'.
2026-12-03T14:39:17.6251915Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.6252096Z ##[debug]succeeded
2026-12-03T14:39:17.6252199Z ##[debug](
2026-12-03T14:39:17.6252313Z ##[debug])
2026-12-03T14:39:17.6265014Z ##[debug]Task 'Android - Firebase Distribution App' has following condition: 'succeeded()'.
2026-12-03T14:39:17.6265604Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:39:17.6265883Z ##[debug]succeeded
2026-12-03T14:39:17.6266062Z ##[debug](
2026-12-03T14:39:17.6266241Z ##[debug])
2026-12-03T14:39:17.6283089Z Checking job knob settings.
2026-12-03T14:39:17.6297225Z Finished checking job knob settings.
2026-12-03T14:39:17.6564815Z ##[debug]Log plugin 'TestResultLogPlugin' is disabled.
2026-12-03T14:39:17.6565148Z ##[debug]Log plugin 'TestFilePublisherPlugin' is disabled.
2026-12-03T14:39:17.6565501Z Start tracking orphan processes.
2026-12-03T14:39:17.6941713Z ##[section]Finishing: Initialize job




é porque que des passa ne o meosm ocodigo?
