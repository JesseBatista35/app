Prezados(as),

Analisamos a reabertura da demanda e as falhas mais recentes da release SIECO-Android-ORIGINAL. Encontramos dois problemas distintos, que se resolvem com ajustes no projeto:

1. Erro "Target SDK of artifact is too low" (stage HMP)
A release 564861 (branch release/1.4.8-rc1), executada hoje, passou no DES e falhou no HMP com o mesmo erro da release 563820. Analisamos o APK gerado (Ecobranca-1.4.8-Hmp.564861.apk) e confirmamos que ele está com targetSdkVersion 35. A Google Play exige o nível 36 da API (Android 16) para atualizações de apps desde 31/10/2026.

O stage DES conclui com sucesso porque distribui o app apenas pelo Firebase, que não faz essa validação. A validação acontece somente no envio à Google Play, nos stages HMP e PRD.

Os agentes de build já têm a plataforma Android 36 e o build-tools 36.0.0 instalados, ou seja, a esteira não impede o uso do SDK 36.

2. Erro de Gradle na branch features/upgrade_gradle_12_2026_MERGED (stage DES)
A esteira não usa uma versão fixa do Gradle. A versão é lida do arquivo gradle/wrapper/gradle-wrapper.properties do projeto (campo distributionUrl), e a partir dela é montado o caminho /opt/ferramentas/gradle/gradle-<versão>. O caminho gradle-8.5 indica que o wrapper dessa branch declara a versão 8.5.

Verificamos o agente agent-mobile-linux-2024 (máquina cadsvaprlx015) e confirmamos que a versão 8.5 não está instalada. Estão disponíveis as versões 8.6, 8.11.1 e 8.13. Como a compilação com o SDK 36 exige Android Gradle Plugin 8.10 ou superior, que por sua vez exige Gradle 8.11.1 ou superior, a versão 8.5 não atenderia ao upgrade.

Ajustes necessários no projeto:

gradle/wrapper/gradle-wrapper.properties: alterar o distributionUrl para gradle-8.11.1-bin.zip ou gradle-8.13-bin.zip, versões já disponíveis no agente.
Android Gradle Plugin compatível com a versão escolhida: 8.10 a 8.11 com Gradle 8.11.1, ou 8.12 a 8.13 com Gradle 8.13.
app/build.gradle: compileSdk 36 e targetSdk 36.

Com esses ajustes, o build no DES e o envio à Google Play no HMP e no PRD devem funcionar.

3. Segurança
Os logs da release expunham a chave privada da conta de serviço usada para publicar na Google Play, porque a variável system.debug estava habilitada. O debug já foi desativado. Recomendamos que os responsáveis pela conta na Google Play Console gerem uma nova chave e revoguem a atual, e nos encaminhem o novo arquivo para atualização na esteira.

Ficamos à disposição para acompanhar a nova execução após os ajustes.

Atenciosamente,
Jessé Batista – CESTI
