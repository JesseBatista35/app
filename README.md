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
