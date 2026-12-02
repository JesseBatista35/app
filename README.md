1. Remova o pod de debug esquecido. É o -71-bpc8x-debug, de 38 minutos atrás, aberto por alguém em outra sessão:

bash
oc delete pod sipcs-auditoria-produz-des-71-bpc8x-debug-758fb -n sipcs-des

2. Me manda o log da task que falhou. Não dá para dizer a causa sem ele. No Azure DevOps, abra a release, clique na task em vermelho e copie as últimas 40 a 50 linhas, até o ##[error].

3. Se precisar devolver o módulo ao ar agora, o DC antigo pode ser restaurado com segurança, porque não há nada da release nova que gere conflito:

bash
oc apply -f ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml

Esse DC já tem as variáveis certas, então deve subir no mesmo estado de antes de apagar. Mesmo restaurando, ainda preciso do log, para entender por que a esteira não consegue criar o módulo do zero.






2026-12-02T19:55:11.3188240Z ##[section]Starting: Criando nova APP
2026-12-02T19:55:11.3191718Z ==============================================================================
2026-12-02T19:55:11.3191799Z Task         : Bash
2026-12-02T19:55:11.3191876Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T19:55:11.3191938Z Version      : 3.227.0
2026-12-02T19:55:11.3191981Z Author       : Microsoft Corporation
2026-12-02T19:55:11.3192069Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T19:55:11.3192141Z ==============================================================================
2026-12-02T19:55:11.4760190Z Generating script.
2026-12-02T19:55:11.4771383Z ========================== Starting Command Output ===========================
2026-12-02T19:55:11.4783749Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/941499ff-3a84-4a5a-bbdd-b46fbe9d31db.sh
2026-12-02T19:55:11.4981117Z OKD4 NPRD - des, tqs ou hmp
2026-12-02T19:55:11.5645647Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-02T19:55:11.5646231Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-02T19:55:11.5647203Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-02T19:55:11.6944675Z Essa aplicação já está criada.
2026-12-02T19:55:11.7729865Z Error from server (NotFound): deploymentconfigs.apps.openshift.io "sipcs-auditoria-produz-des" not found
2026-12-02T19:55:11.7780849Z ##[error]Bash exited with code '1'.
2026-12-02T19:55:11.7814533Z ##[section]Finishing: Criando nova APP




-sh-4.2$ oc get dc,rc,pods,secret -n sipcs-des | grep auditoria-produz


pod/sipcs-auditoria-produz-des-71-bpc8x-debug-758fb        1/1       Running            0                 38m

secret/bt-client-secret-sipcs-auditoria-produz-des                  Opaque                                2         20h
secret/sipcs-auditoria-produz-des                                   Opaque                                1         15m
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc delete pod sipcs-auditoria-produz-des-71-bpc8x-debug-758fb -n sipcs-des
pod "sipcs-auditoria-produz-des-71-bpc8x-debug-758fb" deleted
-sh-4.2$
-sh-4.2$
-sh-4.2$



ano teria que apgar essa secret tbm
