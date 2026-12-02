1. Backup:

bash
oc get dc sipcs-auditoria-produz-des -n sipcs-des -o yaml > ~/bkp-dc-sipcs-auditoria-produz-des-$(date +%Y%m%d%H%M).yaml
ls -l ~/bkp-dc-sipcs-auditoria-produz-des-*

2. Excluir o DC. Os RCs e os pods dele (-62, -72 etc.) saem juntos:

bash
oc delete dc/sipcs-auditoria-produz-des -n sipcs-des
oc get rc,pods -n sipcs-des | grep auditoria-produz   # deve voltar vazio

3. Rode a release de DES com a Library atual ('${SIPCS_KEYSTORE_ESTEIRA_MQ:static-init}') e a build da branch Cesti.

4. Validação:

bash
oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des
POD=$(oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des --sort-by=.metadata.creationTimestamp -o name | tail -1)
oc logs $POD -n sipcs-des -c sipcs-auditoria-produz-des | grep -E 'SSLContext|started in|SRCFG|Caused by'

Está tudo certo se aparecerem SSLContext exclusivo criado com sucesso e started in, e o pod ficar em 1/1 Running.

Se a recriação do zero falhar, use o backup para voltar ao estado anterior:

bash
oc apply -f ~/bkp-dc-sipcs-auditoria-produz-des-*.yaml



2026-12-02T19:52:13.0017429Z ##[section]Starting: Criando nova APP
2026-12-02T19:52:13.0021808Z ==============================================================================
2026-12-02T19:52:13.0021896Z Task         : Bash
2026-12-02T19:52:13.0021943Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T19:52:13.0022080Z Version      : 3.227.0
2026-12-02T19:52:13.0022132Z Author       : Microsoft Corporation
2026-12-02T19:52:13.0022184Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T19:52:13.0022271Z ==============================================================================
2026-12-02T19:52:13.1441597Z Generating script.
2026-12-02T19:52:13.1452956Z ========================== Starting Command Output ===========================
2026-12-02T19:52:13.1460218Z [command]/usr/bin/bash /opt/ads-agent/_work/_temp/03203220-308c-4756-bf63-74fca5db08b0.sh
2026-12-02T19:52:13.1644393Z OKD4 NPRD - des, tqs ou hmp
2026-12-02T19:52:13.2272439Z Client Version: v4.2.0-alpha.0-1394-g45460a5
2026-12-02T19:52:13.2272876Z Server Version: 4.12.0-0.okd-2023-04-16-041331
2026-12-02T19:52:13.2273078Z Kubernetes Version: v1.25.0-2824+27e744f55d2e99-dirty
2026-12-02T19:52:13.3556277Z Essa aplicação já está criada.
2026-12-02T19:52:13.4300375Z Error from server (NotFound): deploymentconfigs.apps.openshift.io "sipcs-auditoria-produz-des" not found
2026-12-02T19:52:13.4363201Z ##[error]Bash exited with code '1'.
2026-12-02T19:52:13.4405592Z ##[section]Finishing: Criando nova APP
