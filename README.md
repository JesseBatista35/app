POD=$(oc get pods -n sipcs-des -l name=sipcs-auditoria-produz-des -o name | head -1)
oc get $POD -n sipcs-des -o jsonpath='{.spec.initContainers[*].name}{"\n"}'
oc logs $POD -n sipcs-des -c <nome-do-init-beyondtrust> | grep -E 'secret path|File saved|ERROR|errors'
oc debug dc/sipcs-auditoria-produz-des -n sipcs-des -c sipcs-auditoria-produz-des -- ls -la /usr/src/app/secrets_files/SIPCS_DES/
