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
