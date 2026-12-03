Tem um indício forte: o APK de hoje tem exatamente o mesmo tamanho do APK de 01/12 (11.352.498 bytes). É bem provável que o código seja o mesmo, sem a mudança para o SDK 36.

Passo 1 — Confirmar no agente (cadsvaprlx015)

/opt/ferramentas/android-sdk/build-tools/36.0.0/aapt dump badging /opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk | grep -i targetSdk

Se aparecer 35, está confirmado. A correção continua sendo do dev: compileSdk 36 e targetSdk 36 no app/build.gradle, na branch que ele for usar para gerar a release.

Passo 2 — Desligar o system.debug agora
O log de hoje mostrou de novo a chave privada da conta de serviço do Google Play. Então o debug continua ligado na release SIECO-Android-ORIGINAL. Mude system.debug para false na aba Variables e salve. Cada execução com o debug ligado grava a chave em mais um log.

Situação da demanda:

Target SDK (HMP): a correção é do dev, que precisa colocar 36 na branch que vai para HMP.
Gradle 8.5 (DES, branch upgrade_gradle): continua pendente. Faltam o nome do agente onde falhou e o ls /opt/ferramentas/gradle/ dos agentes, para saber se é algo que você instala.

Me mande o resultado do passo 1 e os dados do agente do Gradle.




-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ /opt/ferramentas/android-sdk/build-tools/36.0.0/aapt dump badging /opt/temp/Ecobranca/app-1.4.8.564861/Ecobranca-1.4.8-Hmp.564861.apk | grep -i targetSdk
targetSdkVersion:'35'
-sh-4.2$
-sh-4.2$
-sh-4.2$



Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIECO-Android-ORIGINAL
Search








All pipelines

SIECO

SIECO-Android-ORIGINAL
Predefined variables
ANDROID_VARIABLES-Caixakeystore-RELEASE (3)
Variáveis disponíveis para assinatura Caixakeystore projetos ANDROID
Scopes: Release
ANDROID_VARIABLES-RELEASE (16)
Variáveis genéricas disponíveis para todos os projetos ANDROID
Scopes: Release
Usuario-Azure-DevOps (12)

Scopes: Release
AZPAT
********
AZUSER
s736639
BT_API_URL
https://sicsn.caixa/BeyondTrust/api/public/v3
BT_SECRETS_PATH
********
FORTIFY_API
https://novocodigoseguro.caixa/ssc/api/v1
FORTIFY_APITOKEN
********
FORTIFY_PASS
********
FORTIFY_USER
admin
OKD_KAFKA
api.kafka-nprd.caixa:6443
OKD_TOKEN_KAFKA
********
TOKEN_CRQ
********
URL_CRQ
https://infradevops-novoportal-backend-prd.apps.produtos4.caixa/api.php?acao=devopsCaixacriarMudancaPadrao
SIECO-DES (3)
Variáveis disponíveis para o projeto ECOBRANÇA ANDROID - Etapa DES.
Scopes: DES,DES - Firebase
FIREBASE_GROUPS
teste-de-qualidade
N
0
typeApp
Dev
BUILD_VARIABLES (60)
Variáveis disponíveis para todas as builds.
Scopes: DES,TQS
ANSIBLE_INVENTORY
$(HOME_ADS_AGENT)/$(DIR_ANSIBLE)/hosts
ANSIBLE_VAULT
********
AZPAT
********
AZUSER
s736639
DIR_ANSIBLE
esteira-qa
DOTNET_TESTARGS
--configuration Release --collect "code coverage"
FORTIFY_API
https://novocodigoseguro.caixa/ssc/api/v1
FORTIFY_APITOKEN
********
FORTIFY_BUILD_FILE
.
FORTIFY_CI_TOKEN
********
FORTIFY_CLIENT_AUTH_TOKEN
********
FORTIFY_PASS
********
FORTIFY_POOL_COMPLEX_NOVO
55e6b358-710a-4c3d-ad15-4a3ec96c3dca
FORTIFY_POOL_DIAMOND_NOVO
9fa96d5a-3b13-4ecb-8639-e2ec97d1b4e9
FORTIFY_POOL_GOLD_NOVO
1a3e11fe-719a-475a-905b-e61b743e550d
FORTIFY_POOL_MONOLITO_NOVO
7c2e05fb-2f1d-4045-ac12-69c806df50be
FORTIFY_POOL_SILVER_NOVO
794601f7-da27-467b-a734-06f92c4d63aa
FORTIFY_REGEX
'(?:\*\/)?(\d{1,3}\.\d{1,3}\.\d{1,3})'
FORTIFY_REGISTRY_PASSWORD
********
FORTIFY_REGISTRY_USERNAME
ads-sa
FORTIFY_SENSOR_VERSION
24.4
FORTIFY_TOKEN
********
FORTIFY_UPTOKEN
********
FORTIFY_URL
https://sast.caixa/ssc
FORTIFY_URL_CONTROLLER
http://sast.caixa/scancentral-ctrl
FORTIFY_USER
admin
GITHUB_PAT
********
HOME_ADS_AGENT
/opt/ads-agent
KEYSTORE_PWD
********
KEYSTORE_SECUREFILEPATH
/etc/pki/ca-trust/source/anchors/keystore-ssc24.jks
NEXUS_REPOSITORY_ID
NEXUS_INTERNO
NEXUS_URL_ANGULAR_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases/angular
NEXUS_URL_ANGULAR_SNAPSHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots/angular
NEXUS_URL_ASP_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases/asp
NEXUS_URL_ASP_SNAPHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots/asp
NEXUS_URL_CAIXA_GROUP
http://binario.caixa:8081/repository/caixa-group-br/
NEXUS_URL_DOTNET_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases/dotnet
NEXUS_URL_DOTNET_SNAPSHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots/dotnet
NEXUS_URL_MAVEN_RELEASE
http://binario.caixa:8081/repository/releases
NEXUS_URL_MAVEN_SNAPSHOT
http://binario.caixa:8081/repository/snapshots
NEXUS_URL_NODE_INTERNAL_RELEASE
http://binario.caixa:8081/repository/npm-internal
NEXUS_URL_NODE_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases/node
NEXUS_URL_NODE_SNAPSHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots/node
NEXUS_URL_NPM_RELEASE
http://binario.caixa:8081/repository/caixa-npm-releases/
NEXUS_URL_NPM_SNAPSHOT
http://binario.caixa:8081/repository/caixa-npm-snapshots/
NEXUS_URL_PHP_RELEASE
http://binario.caixa:8081/repository/caixa-php-releases
NEXUS_URL_PHP_SNAPSHOT
http://binario.caixa:8081/repository/caixa-php-snapshots
NEXUS_URL_RAW_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases
NEXUS_URL_RAW_SNAPSHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots
NEXUS_URL_ZCONBT_RELEASE
http://binario.caixa:8081/repository/caixa-raw-releases/zconbt
NEXUS_URL_ZCONBT_SNAPSHOT
http://binario.caixa:8081/repository/caixa-raw-snapshots/zconbt
NODE_EXTRA_CA_CERTS
/etc/pki/ca-trust/source/anchors/AC-V4.cer
SCANCENTRAL_URL
http://scancentral.apps.produtos4.caixa/scancentral-ctrl
SSC_URL
https://novocodigoseguro.caixa/ssc
ScanCentral.ClientToken
********
ScanCentral.SscCiToken
********
fortify_disable
false
nexus_interno_pass
********
nexus_interno_user
pipeline-agil
sonar_disable
false
SIECO-TQS (3)
Variáveis disponíveis para o projeto ECOBRANÇA ANDROID - Etapa TQS.
Scopes: TQS
FIREBASE_GROUPS
teste-de-qualidade
N
1
typeApp
Tqs
SIECO-HMP (3)
Variáveis disponíveis para o projeto ECOBRANÇA ANDROID - Etapa HMP.
Scopes: HMP,HMP - Build, Firebase ...,HMP - Google Play,HMP - Firebase
FIREBASE_GROUPS
teste-de-negocio
N
2
typeApp
Hmp
SIECO-PRD (2)
Variáveis disponíveis para o projeto ECOBRANÇA ANDROID - Etapa PRODUÇÃO.
Scopes: PRD,PRD - Build e Google Play,PRD - Google Play
N
3
typeApp
Producao
|Manage variable groups
Row 2

Row 2

Showing filters 1 through 2

Cannot edit in read-only editor











Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIECO-Android-ORIGINAL
Search








All pipelines

SIECO

SIECO-Android-ORIGINAL
Predefined variables
Filter by keywords
Scope


AdapterGroupId
$(PackageId)
AlgSigner
SHA-256

build.tools
29.0.3
BuildGradle
gradle clean assemble$(typeApp) -PversionApp=$(versionApp) -PversionCode=${CodeNew}
dirApp
apk
extApp
$(dirApp)
FIREBASE_ID_APP
1:312090002901:android:7f86585e9c7483a3dc695c
FIREBASE_NOTE
branch, commit, descrição

FIREBASE_NOTES
$(typeApp), $(versionApp) ($(versionCode)): $(FIREBASE_NOTE)
FIREBASE_TOKEN
********
FORTIFY_BUILD
assemble$(typeApp)
fortify_disable
gecmi
fortify_disable
gecmi
FORTIFY_POOL_COMPLEX_NOVO
9862214b-a39a-4a89-817d-f8e6453822f3
FORTIFY_POOL_DIAMOND_NOVO
ae11e101-1b52-4c19-a601-9ae015f5c300
FORTIFY_POOL_GOLD_NOVO
25b9ff35-8b38-4a58-a54b-40b46436b3a1
FORTIFY_POOL_GOLD_NOVO
25b9ff35-8b38-4a58-a54b-40b46436b3a1
FORTIFY_POOL_MONOLITO_NOVO
0d203b9b-af1d-471a-bbac-62f8d8e52837
FORTIFY_POOL_SILVER_NOVO
9bfad624-b591-422e-af9f-91bce905e7d5
JavaVersion
17.0.7
nameApp
Ecobranca
nameAppNexus
ecobrancamobile
OldVersionApp
1.1.0
Patch
$[counter(variables['versionApp'],1)]
system.debug
true
versionApp
1.0.0

versionBuild
$(RELEASE.RELEASEID)
versionCode
$(( 271$(RELEASE.RELEASEID) + $(N) ))
Row 2

Row 2

Showing filters 1 through 2

Expanded

Collapsed

Showing filters 1 through 2

Cannot edit in read-only editor
