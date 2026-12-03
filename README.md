2026-12-03T14:42:55.8997016Z ##[section]Starting: Initialize job
2026-12-03T14:42:55.8998070Z Agent name: 'AgentMobile-Proxy-3'
2026-12-03T14:42:55.8998324Z Agent machine name: 'cadsvaprlx015'
2026-12-03T14:42:55.8998503Z Current agent version: '2.182.1'
2026-12-03T14:42:55.9016991Z Agent running as: 'sadscp01'
2026-12-03T14:42:55.9025452Z Prepare release directory.
2026-12-03T14:42:55.9031355Z ReleaseId=564861, TeamProjectId=98fe0311-ffd2-418a-9d0d-507043380abd, ReleaseDefinitionName=SIECO-Android-ORIGINAL
2026-12-03T14:42:55.9082070Z Release folder: /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a
2026-12-03T14:42:55.9172500Z Environment variables available are below.  Note that these environment variables can be referred to in the task (in the ReleaseDefinition) by replacing "_" with "." e.g. AGENT_NAME environment variable can be referenced using Agent.Name in the ReleaseDefinition: 
				[ADAPTERGROUPID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[AGENT_ACCEPTTEEEULA] --> [True]
				[AGENT_DISABLELOGPLUGIN_TESTFILEPUBLISHERPLUGIN] --> [true]
				[AGENT_DISABLELOGPLUGIN_TESTRESULTLOGPLUGIN] --> [true]
				[AGENT_HOMEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo]
				[AGENT_ID] --> [543]
				[AGENT_JOBNAME] --> [Agent job]
				[AGENT_MACHINENAME] --> [cadsvaprlx015]
				[AGENT_NAME] --> [AgentMobile-Proxy-3]
				[AGENT_OS] --> [Linux]
				[AGENT_OSARCHITECTURE] --> [X64]
				[AGENT_READONLYVARIABLES] --> [true]
				[AGENT_RELEASEDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[AGENT_RETAINDEFAULTENCODING] --> [false]
				[AGENT_ROOTDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[AGENT_SKIPCERTVALIDATION] --> [True]
				[AGENT_TASKRESTRICTIONSENFORCEMENTMODE] --> [Enabled]
				[AGENT_TEMPDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_temp]
				[AGENT_TOOLSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tool]
				[AGENT_USEWORKSPACEID] --> [true]
				[AGENT_VERSION] --> [2.182.1]
				[AGENT_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[ALGSIGNER] --> [SHA-256]
				[ALIAS_KEYSTORE] --> ["caixa keystore"]
				[AZURE_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__564861_2626390_1]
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
				[BUILDGRADLE] --> [gradle clean assembleHmp -PversionApp=1.4.8 -PversionCode=${CodeNew}]
				[DIRAPP] --> [apk]
				[EXTAPP] --> [apk]
				[FIREBASE_GROUPS] --> [teste-de-negocio]
				[FIREBASE_ID_APP] --> [1:312090002901:android:7f86585e9c7483a3dc695c]
				[FIREBASE_NOTE] --> [branch, commit, descrição]
				[FIREBASE_NOTES] --> [Hmp, 1.4.8 ($(( 271564861 + 2 ))): branch, commit, descrição]
				[FORTIFY_API] --> [https://novocodigoseguro.caixa/ssc/api/v1]
				[FORTIFY_BUILD] --> [assembleHmp]
				[FORTIFY_POOL_COMPLEX_NOVO] --> [9862214b-a39a-4a89-817d-f8e6453822f3]
				[FORTIFY_POOL_DIAMOND_NOVO] --> [ae11e101-1b52-4c19-a601-9ae015f5c300]
				[FORTIFY_POOL_MONOLITO_NOVO] --> [0d203b9b-af1d-471a-bbac-62f8d8e52837]
				[FORTIFY_POOL_SILVER_NOVO] --> [9bfad624-b591-422e-af9f-91bce905e7d5]
				[FORTIFY_USER] --> [admin]
				[GITNAME] --> [devops.caixa/projetos/Caixa/_git/SIECO-Android]
				[GITURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_apis/git/repositories/ce181b11-13b7-4851-a0db-b3247860e4ca]
				[GITUSER] --> [s736639]
				[GIT_TERMINAL_PROMPT] --> [0]
				[GRADLEVERSION] --> [$(awk '/distributionUrl/ {print $0}' $(System.DefaultWorkingDirectory)/SIECO-Android/gradle/wrapper/gradle-wrapper.properties | sed 's/.*gradle-\(.*\)-.*/\1/g')]
				[GRADLE_PATH] --> [build.gradle]
				[JAVAVERSION] --> [17.0.7]
				[JAVA_HOME] --> [/opt/ferramentas/jdk/jdk17.0.7]
				[KEYSTORE] --> [Caixakeystore]
				[MOBILEFIRST] --> [SIECO-Android-ORIGINAL-HMP - Build, Firebase e Google Play]
				[MSDEPLOY_HTTP_USER_AGENT] --> [TFS_7b4c9d5c-b041-4798-8dcb-fb11786a173b_Release__564861_2626390_1]
				[N] --> [2]
				[NAMEAPP] --> [Ecobranca]
				[NAMEAPPNEXUS] --> [ecobrancamobile]
				[NEXUSURL] --> [http://binario.caixa:8081/repository/caixa-adapters-zip/]
				[OKD_KAFKA] --> [api.kafka-nprd.caixa:6443]
				[OLDVERSIONAPP] --> [1.1.0]
				[PACKAGEID] --> [$(awk '/applicationId/ {print $2}' $(System.DefaultWorkingDirectory)/SIECO-Android/app/build.gradle | sed 's/"//g')]
				[PATCH] --> [126]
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
				[RELEASE_DEFINITIONENVIRONMENTID] --> [29672]
				[RELEASE_DEFINITIONID] --> [486]
				[RELEASE_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[RELEASE_DEPLOYMENT_REQUESTEDFOR] --> [Felipe Arakaki Barreto]
				[RELEASE_DEPLOYMENT_REQUESTEDFOREMAIL] --> [felipe.a.barreto@caixa.gov.br]
				[RELEASE_DEPLOYMENT_REQUESTEDFORID] --> [1247d5e3-d5d4-4a50-a3b0-b041d3e3c3dd]
				[RELEASE_DEPLOYMENT_STARTTIME] --> [2026-12-03 14:42:49Z]
				[RELEASE_DEPLOYMENTID] --> [885083]
				[RELEASE_DEPLOYPHASEID] --> [871036]
				[RELEASE_ENVIRONMENTID] --> [2626390]
				[RELEASE_ENVIRONMENTNAME] --> [HMP - Build, Firebase e Google Play]
				[RELEASE_ENVIRONMENTS_DES_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_DES_STATUS] --> [Succeeded]
				[RELEASE_ENVIRONMENTS_HMP_-_BUILD,_FIREBASE_E_GOOGLE_PLAY_STATUS] --> [InProgress]
				[RELEASE_ENVIRONMENTS_HMP_-_FIREBASE_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_HMP_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_BUILD_E_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_-_GOOGLE_PLAY_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_PRD_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTS_TQS_STATUS] --> [NotStarted]
				[RELEASE_ENVIRONMENTURI] --> [vstfs:///ReleaseManagement/Environment/2626390]
				[RELEASE_PRIMARYARTIFACTSOURCEALIAS] --> [SIECO-Android]
				[RELEASE_REASON] --> [Manual]
				[RELEASE_RELEASEDESCRIPTION] --> [Versão candidata a release.]
				[RELEASE_RELEASEID] --> [564861]
				[RELEASE_RELEASENAME] --> [SIECO-Android-ORIGINAL 1.4.8 | ID 564861 | Code 271564861]
				[RELEASE_RELEASEURI] --> [vstfs:///ReleaseManagement/Release/564861]
				[RELEASE_RELEASEWEBURL] --> [https://devops.caixa/projetos/98fe0311-ffd2-418a-9d0d-507043380abd/_release?releaseId=564861&_a=release-summary]
				[RELEASE_REQUESTEDFOR] --> [Jacqueline de Moura Oliveira Negreiros]
				[RELEASE_REQUESTEDFOREMAIL] --> [f915141@corp.caixa.gov.br]
				[RELEASE_REQUESTEDFORID] --> [69c2db1b-a5ad-4da0-99b7-d2b3ef9affbf]
				[RELEASE_SKIPARTIFACTSDOWNLOAD] --> [False]
				[RELEASE_TRIGGERINGARTIFACT_ALIAS] --> []
				[REQUESTEDFORID] --> [69c2db1b-a5ad-4da0-99b7-d2b3ef9affbf]
				[SONARPROJECTKEY] --> [SIECO-Android-ORIGINAL]
				[SONARPROJECTNAME] --> [SIECO-Android-ORIGINAL]
				[SYSTEM] --> [release]
				[SYSTEM_ACCESSTOKEN] --> [***]
				[SYSTEM_ARTIFACTSDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[SYSTEM_COLLECTIONID] --> [7b4c9d5c-b041-4798-8dcb-fb11786a173b]
				[SYSTEM_COLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_CULTURE] --> [en-US]
				[SYSTEM_DEBUG] --> [true]
				[SYSTEM_DEFAULTWORKINGDIRECTORY] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a]
				[SYSTEM_DEFINITIONID] --> [486]
				[SYSTEM_DEFINITIONNAME] --> [SIECO-Android-ORIGINAL]
				[SYSTEM_ENABLEACCESSTOKEN] --> [True]
				[SYSTEM_HOSTTYPE] --> [release]
				[SYSTEM_ISSCHEDULED] --> [False]
				[SYSTEM_JOBATTEMPT] --> [1]
				[SYSTEM_JOBDISPLAYNAME] --> [Agent job]
				[SYSTEM_JOBID] --> [f6747b18-2688-5887-6651-315062b5f5f5]
				[SYSTEM_JOBIDENTIFIER] --> [Stage_98fe0311ffd2418a9d0d507043380abd_29672_1.Phase_1.__default]
				[SYSTEM_JOBNAME] --> [__default]
				[SYSTEM_JOBPARALLELISMTAG] --> [Private]
				[SYSTEM_JOBPOSITIONINPHASE] --> [1]
				[SYSTEM_JOBTIMEOUT] --> [0]
				[SYSTEM_PHASEATTEMPT] --> [1]
				[SYSTEM_PHASEDISPLAYNAME] --> [Agent job]
				[SYSTEM_PHASEID] --> [fd8c31ab-038a-5684-877b-f7d8c7467249]
				[SYSTEM_PHASENAME] --> [Phase_1]
				[SYSTEM_PIPELINESTARTTIME] --> [2026-12-03 11:42:53-03:00]
				[SYSTEM_PLANID] --> [f9d3f812-1452-47eb-9120-ca3b146e2986]
				[SYSTEM_SERVERTYPE] --> [OnPremises]
				[SYSTEM_STAGEATTEMPT] --> [1]
				[SYSTEM_STAGEDISPLAYNAME] --> [HMP - Build, Firebase e Google Play]
				[SYSTEM_STAGEID] --> [c3b6853e-798c-5773-524e-672192c1aba1]
				[SYSTEM_STAGENAME] --> [Stage_98fe0311ffd2418a9d0d507043380abd_29672_1]
				[SYSTEM_TASKDEFINITIONSURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONCOLLECTIONURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMFOUNDATIONSERVERURI] --> [https://devops.caixa/projetos/]
				[SYSTEM_TEAMPROJECT] --> [Caixa]
				[SYSTEM_TEAMPROJECTID] --> [98fe0311-ffd2-418a-9d0d-507043380abd]
				[SYSTEM_TIMELINEID] --> [f9d3f812-1452-47eb-9120-ca3b146e2986]
				[SYSTEM_TOTALJOBSINPHASE] --> [1]
				[SYSTEM_WORKFOLDER] --> [/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads]
				[TYPEAPP] --> [Hmp]
				[URL_CRQ] --> [https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao]
				[VERSIONAPP] --> [1.4.8]
				[VERSIONBUILD] --> [564861]
				[VERSIONCODE] --> [$(( 271564861 + 2 ))]
2026-12-03T14:42:56.0622921Z Download all required tasks.
2026-12-03T14:42:56.0708947Z ##[debug]Task 'Bash' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/Bash_6c731c3c-3c68-459a-a5c9-bde6e6595b5b/3.227.0'.
2026-12-03T14:42:56.0711178Z ##[debug]Task 'GooglePlayRelease' already downloaded at '/opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/_tasks/GooglePlayRelease_8cf7cac0-620b-11e5-b4cf-8565e60f4d27/4.226.0'.
2026-12-03T14:42:56.0714267Z ##[debug]Task 'Validação de Integridade' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0749308Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0777827Z ##[debug]succeeded
2026-12-03T14:42:56.0780574Z ##[debug](
2026-12-03T14:42:56.0783505Z ##[debug])
2026-12-03T14:42:56.0794461Z ##[debug]Task 'Log - Branch expirada' has following condition: 'failed()'.
2026-12-03T14:42:56.0795466Z ##[debug]Parsing expression: <failed()>
2026-12-03T14:42:56.0795696Z ##[debug]failed
2026-12-03T14:42:56.0795832Z ##[debug](
2026-12-03T14:42:56.0796481Z ##[debug])
2026-12-03T14:42:56.0797213Z ##[debug]Task 'Verifica Versão do Pacote no Binario' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0797697Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0797908Z ##[debug]succeeded
2026-12-03T14:42:56.0798110Z ##[debug](
2026-12-03T14:42:56.0798473Z ##[debug])
2026-12-03T14:42:56.0799301Z ##[debug]Task 'Verifica Versão da Tag no Repositório' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0799811Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0800019Z ##[debug]succeeded
2026-12-03T14:42:56.0800165Z ##[debug](
2026-12-03T14:42:56.0800550Z ##[debug])
2026-12-03T14:42:56.0801136Z ##[debug]Task 'Build Gradle' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0801612Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0801981Z ##[debug]succeeded
2026-12-03T14:42:56.0802160Z ##[debug](
2026-12-03T14:42:56.0802348Z ##[debug])
2026-12-03T14:42:56.0802950Z ##[debug]Task 'Assinatura do Aplicativo - Android' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0803734Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0803990Z ##[debug]succeeded
2026-12-03T14:42:56.0804136Z ##[debug](
2026-12-03T14:42:56.0804278Z ##[debug])
2026-12-03T14:42:56.0804843Z ##[debug]Task 'Nexus Upload - APP' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0805305Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0805511Z ##[debug]succeeded
2026-12-03T14:42:56.0805651Z ##[debug](
2026-12-03T14:42:56.0805794Z ##[debug])
2026-12-03T14:42:56.0806363Z ##[debug]Task 'Criação de Tag - Version-typeApp-Build' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0806802Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0807006Z ##[debug]succeeded
2026-12-03T14:42:56.0807148Z ##[debug](
2026-12-03T14:42:56.0807286Z ##[debug])
2026-12-03T14:42:56.0807864Z ##[debug]Task 'Atualiza nome da Release - Android Default' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0808304Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0808510Z ##[debug]succeeded
2026-12-03T14:42:56.0808652Z ##[debug](
2026-12-03T14:42:56.0808782Z ##[debug])
2026-12-03T14:42:56.0809329Z ##[debug]Task 'Download App - Nexus' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0809821Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0810020Z ##[debug]succeeded
2026-12-03T14:42:56.0810201Z ##[debug](
2026-12-03T14:42:56.0810410Z ##[debug])
2026-12-03T14:42:56.0811180Z ##[debug]Task 'Android - Firebase Distribution App' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0811811Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0812044Z ##[debug]succeeded
2026-12-03T14:42:56.0812199Z ##[debug](
2026-12-03T14:42:56.0812334Z ##[debug])
2026-12-03T14:42:56.0813155Z ##[debug]Task 'Download App - Nexus' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0813752Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0814034Z ##[debug]succeeded
2026-12-03T14:42:56.0814217Z ##[debug](
2026-12-03T14:42:56.0814416Z ##[debug])
2026-12-03T14:42:56.0815208Z ##[debug]Task 'Upload de App - Faixa Teste Fechado' has following condition: 'succeeded()'.
2026-12-03T14:42:56.0815809Z ##[debug]Parsing expression: <succeeded()>
2026-12-03T14:42:56.0816074Z ##[debug]succeeded
2026-12-03T14:42:56.0816269Z ##[debug](
2026-12-03T14:42:56.0816462Z ##[debug])
2026-12-03T14:42:56.0817156Z Checking job knob settings.
2026-12-03T14:42:56.0824616Z Finished checking job knob settings.
2026-12-03T14:42:56.1177358Z ##[debug]Log plugin 'TestResultLogPlugin' is disabled.
2026-12-03T14:42:56.1177721Z ##[debug]Log plugin 'TestFilePublisherPlugin' is disabled.
2026-12-03T14:42:56.1178081Z Start tracking orphan processes.
2026-12-03T14:42:56.1579276Z ##[section]Finishing: Initialize job



é omoeom agente memso né
